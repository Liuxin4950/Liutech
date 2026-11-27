# 关于页架构

> 关于页模块负责作者资料、个人介绍、技术栈、项目经历、荣誉与联系信息的统一存储、管理和前台展示。

## 目录

当前模块规模不需要拆分细分文档。

## 模块职责

关于页的业务内容不再写死在 Web 组件中。作者基础资料继续复用 `system_settings` 中的 `author.*`，其他页面内容作为 JSON 存入 `about.content`。Admin 通过强类型接口编辑，Web 通过公开接口读取；CSS 类名、间距、颜色、动画和图标 key 不进入数据库。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [`Web/src/views/About.vue:45`](../../../../Web/src/views/About.vue) | 关于页加载、失败重试、Banner/SEO 同步与响应式展示 |
| [`Web/src/services/about.ts:46`](../../../../Web/src/services/about.ts) | Web 端关于页数据类型与 `GET /about` 调用 |
| [`Admin/src/views/admin/AboutPageSettings.vue`](../../../../Admin/src/views/admin/AboutPageSettings.vue) | 作者资料、页面描述、介绍段落、技术栈、项目、荣誉和社交链接的分组编辑 |
| [`Admin/src/services/upload.ts`](../../../../Admin/src/services/upload.ts) | 复用图片上传接口，校验图片类型和 5MB 大小上限 |
| [`Admin/src/services/about.ts:50`](../../../../Admin/src/services/about.ts) | Admin 端 `GET/PUT /admin/about` 客户端 |
| [`LiuTech/.../controller/web/AboutPageController.java:23`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/AboutPageController.java) | 公开只读接口 |
| [`LiuTech/.../controller/admin/AboutPageAdminController.java:31`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/admin/AboutPageAdminController.java) | 管理端读取与发布接口，类级限制 Admin 权限 |
| [`LiuTech/.../service/AboutPageService.java:29`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/AboutPageService.java) | JSON 解析与完整性校验、类型映射、链接校验、读缓存与更新失效 |
| [`LiuTech/.../req/AboutPageReq.java`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/req/AboutPageReq.java) | 管理端更新请求及 Bean Validation 约束 |
| [`LiuTech/.../resp/AboutPageResp.java`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/AboutPageResp.java) | 公开与管理端的关于页响应结构 |
| [`Docs/SQL/sql.sql`](../../../SQL/sql.sql) | `about.content` 当前初始化内容；已有库升级遵循[版本迁移](../../../SQL/migrations/README.md) |

## 数据流概览

```text
Web /about
  -> GET /about
  -> AboutPageService.getAboutPage()
  -> author.* + about.content
  -> JSON 解析与必填结构完整性校验
  -> AboutPageResp
  -> Web 渲染页面并更新 Banner/SEO

Admin /关于页管理
  -> GET /admin/about
  -> 结构化表单编辑（技能与技术关键词均为自由文本）
  -> PUT /admin/about
  -> AboutPageReq 参数校验
  -> author.* 与 about.content 在一个事务内更新
  -> 清除 aboutPage 缓存

Web 技术栈 / 项目关键词
  -> skillGroups[].skills / projects[].technologies
  -> 统一渲染为 #关键词
  -> 不读取文章 tags / post_tags

Web 社交链接
  -> socialLinks[].href
  -> Web 根据 mailto / GitHub 域名 / 普通链接选择展示图标
```

## 管理端编辑

基础信息分为「作者资料」「页面描述」「个人介绍」：作者资料包含头像、姓名、头衔、首页简介和座右铭；页面描述单独维护 Banner 与 SEO 文案；介绍段落支持排序、增删。技术栈、项目经历、荣誉与联系信息分别在对应页签编辑，项目使用可折叠条目维护。

头像区域展示当前预览，提供更换头像按钮和可编辑的地址；`resolvePreviewUrl` 将默认 `/洛天依.png` 解析到构建内置资源。头像与荣誉图片复用 `ImageUploadService`，上传成功只更新本地表单地址，点击「保存并发布」后页面配置才生效。上传期间禁用保存，上传失败保留原地址。

默认头像资源为 [Admin/src/assets/image/author-avatar.png](../../../../Admin/src/assets/image/author-avatar.png)，构建不跨目录依赖 Web 的公开资源；预览解析不修改保存的原始 URL。头像预览与上传、地址输入在窄屏下分行，姓名与头衔由两列降为一列。上传使用统一服务的类型/大小校验，上传或保存期间禁止重复上传，上传期间禁止重新加载覆盖表单。

## 存储边界

| 配置 | 内容 |
| --- | --- |
| `author.name` | 作者名称，同时供首页和 AI 作者资料链路使用 |
| `author.title` | 作者头衔 |
| `author.avatar` | 作者头像 URL |
| `author.bio` | 首页作者简介 |
| `about.content` | 座右铭、介绍段落、社交链接、技术栈、项目、荣誉、联系文案、Banner 和 SEO 描述；关于页内容唯一事实源 |

`about.content` 是单例页面配置，不提供按项目查询、多语言版本或历史版本能力。

其中三个容易混淆的结构边界固定为：

- `skillGroups[].skills` 是有序字符串数组，Web 统一使用 `#` 前缀展示，不存每项图标。
- `projects[].technologies` 是项目技术关键词，只用于关于页展示；它不是博客标签，不含 `tagId`，不参与文章搜索、筛选或聚合。
- `socialLinks[]` 只保存 `label`、`value`、`href`；Web 从链接推导邮件、GitHub 或普通网站图标，避免重复类型字段与链接不一致。

## 缓存与异常状态

关于页与轮播共用 [ContentLinkValidator](../../../../LiuTech/src/main/java/chat/liuxin/liutech/common/ContentLinkValidator.java)：支持站内相对路径与 HTTP(S)，只有允许的社交链接额外接受 `mailto`；新内容链接校验复用该实现。

- `aboutPage` 是 `CacheConfig` 声明的 10 分钟 Caffeine 读缓存；Admin 发布时全量失效。
- `about.content` 缺失、无法解析或必填结构不完整时，后端记录错误并明确返回配置错误；不会用 Java 硬编码内容掩盖生产数据问题。
- Web 不再保留一份完整写死内容；请求期间显示加载态，失败时显示重试。
- 荣誉图片未配置时，Web 使用编译内置的默认插画。

## 陷阱与约束

- 不要把 CSS class、尺寸、颜色、动画、布局开关或 Web 图标 key 存入 `about.content`。
- Java 代码不保留关于页业务文案副本；新环境的真实初始化内容由 `Docs/SQL/sql.sql` 管理。
- Admin 只通过强类型 `/admin/about` 发布，不直接编辑 JSON。
- About 的技术关键词与博客 `tags` / `post_tags` 永久分离，不调用 `TagsService`。
- 技能与项目技术关键词统一渲染为 `#关键词`；社交图标只在 Web 根据链接推导。
- 头像、荣誉图片与项目链接仅支持站内路径或 HTTP(S)；社交链接额外支持 `mailto`。
- 当前契约不兼容旧 `icon` / `tags` JSON；部署前需直接把既有 `about.content` 迁移为无图标字段、`skills: string[]` / `technologies` 的结构。
- `/user/author/profile` 继续保持原有语义，首页与 LiuTech-AI 无需迁移到关于页接口。
- 部署到既有数据库前必须根据当前库结构生成并审核最小增量 SQL，不能把完整初始化脚本重放到生产库。跨服务与数据库硬约束见 [`AGENTS.md`](../../../../AGENTS.md) 和 [`Docs/架构/README.md`](../../README.md)。
