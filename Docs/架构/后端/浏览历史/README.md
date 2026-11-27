# 浏览历史架构

> 记录登录用户浏览过的文章：打开文章详情自动记录，个人中心可查看最近浏览列表并一键清空。读完能定位数据表、接口与前端上报链路。

## 目录

暂无（单文档未超 500 行）。

## 模块职责

用户浏览行为的记录与查询。核心设计是**「用户 + 文章」唯一键去重**：同一用户反复浏览同一篇文章只刷新浏览时间（列表置顶），不无限堆积。所有接口需登录，仅本人可见；清空为物理删除（历史是瞬态痕迹，无恢复价值）。

前端在 `Web/`（详情页上报 + 浏览历史页展示），数据层与接口在 `LiuTech/`。

## 文件地图

### 后端

| 文件 | 职责 |
| --- | --- |
| [\`Docs/SQL/sql.sql\`](../../../SQL/sql.sql) | `user_view_history` 建表语句（`uk_user_post` 唯一键 + `idx_user_viewed` 索引） |
| [\`LiuTech/.../model/UserViewHistory.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/model/UserViewHistory.java) | 实体：userId / postId / viewedAt |
| [\`LiuTech/.../mapper/UserViewHistoryMapper.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/UserViewHistoryMapper.java) | upsert / 分页查询 / 按用户清空 三个方法 |
| [\`LiuTech/.../mapper/UserViewHistoryMapper.xml\`](../../../../LiuTech/src/main/resources/mapper/UserViewHistoryMapper.xml) | SQL 实现，查询复用 `PostsMapper.PostListRespMap` |
| [\`LiuTech/.../service/ViewHistoryService.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ViewHistoryService.java) | 记录（校验文章存在）、分页查询、清空 |
| [\`LiuTech/.../controller/web/PostsController.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/PostsController.java) | 三个接口（240-270 行），需登录 |
| [\`LiuTech/.../resp/PostListResp.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/PostListResp.java) | 加 `viewedAt` 字段（仅浏览历史接口填充） |
| [\`LiuTech/.../config/SecurityWhitelist.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/config/SecurityWhitelist.java) | `/posts/view-history` 列入 `AUTHENTICATED_PATHS`（94 行） |

### 前端

| 文件 | 职责 |
| --- | --- |
| [\`Web/src/views/ViewHistory.vue\`](../../../../Web/src/views/ViewHistory.vue) | 浏览历史页：ArticleList 列表 + 清空按钮（二次确认），标题由 banner 承载（hero） |
| [\`Web/src/services/post.ts\`](../../../../Web/src/services/post.ts) | `recordView` / `getViewHistory` / `clearViewHistory` 三个 API（521-570 行） |
| [\`Web/src/views/PostDetail.vue\`](../../../../Web/src/views/PostDetail.vue) | 详情加载成功后上报浏览（213 行，仅登录，失败静默） |
| [\`Web/src/components/ArticleList.vue\`](../../../../Web/src/components/ArticleList.vue) | `showViewedAt` 可选 prop：时间显示"浏览于 viewedAt" |
| [\`Web/src/router/index.ts\`](../../../../Web/src/router/index.ts) | `/view-history` 路由 + `requiresAuth`（255 行） |
| [\`Web/src/components/TheHeader.vue\`](../../../../Web/src/components/TheHeader.vue) | 用户菜单「浏览历史」入口（桌面 + 移动） |

## 数据流概览

```
打开文章详情（已登录）
  │
  ▼
PostDetail.loadPostDetail 成功后 → PostService.recordView(postId)   ← 失败静默，不影响阅读
  │  POST /posts/{id}/view（需登录，未登录 401 由 JWT 拦截）
  ▼
ViewHistoryService.recordView → 校验文章存在且 published（selectById，@TableLogic 过滤已删除）
  │  → upsertViewHistory：INSERT ... ON DUPLICATE KEY UPDATE viewed_at = NOW()
  ▼
user_view_history 表（uk_user_post 冲突即更新，列表置顶）

浏览历史页 /view-history
  │
  ├─ GET /posts/view-history?page=&size=   → JOIN posts 分页查询
  │    仅 p.status='published' AND p.deleted_at IS NULL（已删除/下线文章不显示）
  │    ORDER BY viewed_at DESC，复用 PostListRespMap 映射 + viewed_at 列
  │
  └─ DELETE /posts/view-history            → 物理删除该用户全部记录
        记 log.info 审计（PostsController.java:268：清除条数）
```

## 读者统计与成就

`countVisibleByUserId` 按现存历史关联公开文章统计不同文章数，供个人页 `viewCount` 与阅读成就使用。清空历史会降低未领取进度，已领取记录独立保留，详见[读者成长](../读者成长/README.md)。

## 清空与个人页联动

清空入口共享 PostService.clearViewHistory。仅删除成功后通过现有 [postInteraction.ts](../../../../Web/src/stores/postInteraction.ts) 的 historyRevision 通知 [UserActivities.vue](../../../../Web/src/components/UserActivities.vue) 和 [Profile.vue](../../../../Web/src/views/Profile.vue) 刷新。浏览历史页清空后递增请求代次，已发出的旧 GET 不能回填刚清空的列表。

最近动态汇总多种行为，清空后仅 view 项消失，其他行为保留；再次打开公开文章会产生新的浏览记录。当前单元测试见 [ViewHistoryServiceTest.java](../../../../LiuTech/src/test/java/chat/liuxin/liutech/service/ViewHistoryServiceTest.java)；旧报告引用的 `InfrastructureContextMysqlTest` 已移除，不能继续作为现有数据库回归证据。

## 陷阱与约束

- **认证白名单必须同步**：`/posts/view-history` 落在 GET 公开前缀 `/posts/` 下，曾因未列入 `AUTHENTICATED_PATHS` 导致被当作公开路径、拿不到当前用户返回 401。新增 `/posts/` 下的需登录 GET 接口时，必须同步加进 `SecurityWhitelist.AUTHENTICATED_PATHS`（[认证授权](../认证授权/README.md) 有完整机制说明）
- **重复浏览不堆积**：`(user_id, post_id)` 唯一键 + upsert 是容量控制的关键，不要改成每次浏览插一行
- **查询过滤已删除/下线文章**：文章被删或下线后历史记录不显示（JOIN 条件过滤），表内残留记录无害，清空时一并删除
- **结构升级**：遵循[数据库版本迁移](../../../SQL/migrations/README.md)，不能另外维护初始化或临时 DDL 入口。
- **PostListResp.viewedAt 仅浏览历史接口填充**：其他列表接口不 SELECT `viewed_at` 列，映射为 null，无影响
- **上报时机**：详情加载成功即记录（刷新页面会再次刷新浏览时间，属预期行为）；未登录不上报
