# 认证授权架构

> 前后端一体的登录与访问控制：后端 JWT + 统一授权白名单，前端登录弹窗体系与 401 统一拦截。读完能定位"谁在拦、怎么放行、未登录怎么办"的完整链路。

## 目录

暂无（单文档未超 500 行）。

## 模块职责

**后端**（`LiuTech/`）：JWT 无状态认证 + 路径白名单。`SecurityWhitelist.java` 定义公开访问范围，由 `SecurityConfig` 配置授权规则。`JwtAuthenticationFilter` 独立识别任意请求中携带的有效 token，使公开文章接口也能取得当前用户的点赞、收藏和购买状态；没有 token 的游客仍可访问公开接口。

**前端**（`Web/`）：登录入口统一为全局登录弹窗（不跳页），表单逻辑单点定义，HTTP 401 统一在 axios 拦截器处理。登录成功停留当前页，不打断阅读。

## 文件地图

### 后端

| 文件 | 职责 |
| --- | --- |
| [\`LiuTech/.../config/SecurityWhitelist.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/config/SecurityWhitelist.java) | 白名单单点定义：FULLY_PUBLIC / PUBLIC_GET_PREFIXES / PUBLIC_GET_EXACT / PUBLIC_POST_EXACT / AUTHENTICATED_PATHS |
| [\`LiuTech/.../config/SecurityConfig.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/config/SecurityConfig.java) | 授权规则（88-134 行）：遍历白名单配置 requestMatchers，`/admin/**` 需 ADMIN 角色，其余需认证 |
| [\`LiuTech/.../filter/JwtAuthenticationFilter.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/filter/JwtAuthenticationFilter.java) | 解析可选 token，并校验当前数据库用户状态后注入 SecurityContext |
| [\`LiuTech/.../utils/JwtUtil.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/utils/JwtUtil.java) | token 签发与解析（`JWT_SECRET` 环境变量） |
| [\`LiuTech/.../utils/UserUtils.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/utils/UserUtils.java) | controller 取当前用户：`getCurrentUserId()`，未认证返回 null |

### 前端

| 文件 | 职责 |
| --- | --- |
| [\`Web/src/stores/authModal.ts\`](../../../../Web/src/stores/authModal.ts) | 全局登录弹窗 store：visible / message / redirect（守卫拦截时记录目标路径，登录成功后跳回） |
| [\`Web/src/composables/useAuthForm.ts\`](../../../../Web/src/composables/useAuthForm.ts) | 登录/注册/邮箱登录表单逻辑单点定义（Login.vue 页面与 LoginModal 弹窗共用），成功行为由 `onLoginSuccess` 注入 |
| [\`Web/src/components/LoginModal.vue\`](../../../../Web/src/components/LoginModal.vue) | 登录注册弹窗：提示文案 + 登录/注册 tab + 密码/邮箱登录 + 忘记密码跳页；关闭时 `resetForm` 清理 timer 与表单残留 |
| [\`Web/src/views/Login.vue\`](../../../../Web/src/views/Login.vue) | 独立登录页（直接访问 /login 仍可用），表单逻辑同 useAuthForm，成功跳 redirect |
| [\`Web/src/services/api.ts\`](../../../../Web/src/services/api.ts) | axios 拦截器：业务错误 toast；HTTP 401 → 清 token + 弹登录弹窗（105 行，排除 `/user/` 接口） |
| [\`Web/src/router/index.ts\`](../../../../Web/src/router/index.ts) | 守卫（260 行）：`requiresAuth` 未登录/会话失效 → 弹窗 + `next(false)` 停留当前页 |
| [\`Web/src/utils/auth.ts\`](../../../../Web/src/utils/auth.ts) | `isLoggedIn` / `getToken` / `requireAuth` 工具 |

## 数据流概览

### 后端白名单判定（一次请求）

```
请求进入
  │
  ├─ JwtAuthenticationFilter: 提取 Authorization Bearer token
  │     ├─ 无 token → 不建立身份
  │     ├─ 有效 token + 当前用户可用 → 注入 SecurityContext
  │     └─ 无效 token / 用户禁用或删除 → 不建立身份
  │
  └─ SecurityConfig 授权：白名单 permitAll / /admin/** hasRole('ADMIN') / 其余 authenticated
```

**关键顺序**：`AUTHENTICATED_PATHS` 在 `SecurityConfig` 中先于 GET 公开前缀配置，保证公开前缀下的登录接口仍需认证。公开访问权限不影响有效 token 的解析；无效凭据在公开接口按游客处理，受保护接口返回 401。数据库等认证基础设施异常返回 503，不能混同无效凭据让前端删除有效 token。

### 前端登录链路

```
触发点（任选其一）
  ├─ TheHeader「登录/注册」按钮 → authModalStore.show()
  ├─ 路由守卫 requiresAuth 未登录  → show(提示, to.fullPath) + next(false)
  ├─ api.ts 拦截器 401（会话失效）→ 清 token + show('登录状态已失效')
  ├─ 点赞/收藏/购买/下载未登录     → show(具体提示)
  └─ BottomNavigation 发布文章/我的文章 → show(具体提示)
        │
        ▼
LoginModal（全局唯一实例，MainLayout 挂载）
  ├─ useAuthForm 提交：密码登录 / 邮箱验证码登录 / 注册
  │    └─ 失败：字段级红字（校验）/ toast（业务错误，弹窗保持可重试）
  └─ 成功 → 关弹窗 + 清 redirect
        ├─ 有 redirect（守卫拦截）→ router.push 跳回目标页
        └─ 无 redirect → 停留当前页；PostDetail watch isLoggedIn 自动刷新点赞收藏状态
```

## 资料与用户生命周期

[UserProfileService](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/UserProfileService.java) 更新资料时锁用户行，只写资料字段；`null` 表示不改，昵称、简介和头像的空串表示清空，不把旧查询实体中的余额、角色或密码写回。首页作者卡读取配置的作者，个人中心使用当前用户与统计接口。

注册的用户名/邮箱占用检查，以及更换邮箱的占用检查，包含回收站记录保留的唯一值，不能只按未删除用户判断可用。

[UserManagementService](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/UserManagementService.java) 永久删除用户时，与持久化 AI 清理任务同事务提交。存在业务外键关联时返回明确错误并回滚任务，不自动级联清空内容或资产；删除自身后的操作日志保留请求中的操作者。AI 永久清理与普通清空记忆的协议见[数据库版本迁移](../../../SQL/migrations/README.md#清理任务)。

## 陷阱与约束

- **授权白名单只决定访问权限**：公开接口仍识别有效 token，不能在 JWT 过滤器中按公开路径提前返回。
- **公开前缀下的需登录接口必须加 AUTHENTICATED_PATHS**：`/posts/` GET 前缀是公开的，新增 `/posts/` 下的登录接口（如 `/posts/my`、`/posts/favorites`、`/posts/view-history`）必须同步列入，否则游客也能被授权访问
- **拦截器内不能顶层实例化 store**：`router/index.ts` / `api.ts` 在模块加载期执行，pinia 尚未安装；`useAuthModalStore()` 必须在守卫回调 / 拦截器回调内调用
- **401 排除 `/user/` 接口**：登录/注册/验证码接口的 401 属于业务失败（防御性），走业务提示而非"会话失效"弹窗（`api.ts:105-112`）
- **守卫拦截用 `next(false)` + 弹窗**：不跳登录页，登录成功后经 redirect 跳回被拦截页；`next(false)` 取消导航，当前页不丢失
- **弹窗关闭必须清理**：`resetForm()` 统一清理验证码倒计时 timer（防泄漏）与表单残留（防下次打开带旧输入）；组件卸载同样调用 `cleanupTimers`
- **跨服务身份边界**：见 [跨服务规范](../../跨服务规范.md) 第 5 节；AI 通过主服务身份内省获取身份。
