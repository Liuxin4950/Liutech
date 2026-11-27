# 文章生命周期架构

> 文章发布、软删除、恢复、永久删除及关联交互的可见性与一致性边界。

## 目录

交互接口见代码中的 Controller；浏览上报见[浏览历史](../浏览历史/README.md)，推荐见[文章推荐](../文章推荐/README.md)，后台撤销与批量结果见[后台管理](../../前端/后台管理/README.md)，资源上传与补偿清理见[资源管理](../资源管理/README.md)。

## 模块职责

文章状态由 `posts.status` 与 `posts.deleted_at` 决定。公开读取只呈现已发布且未删除的文章；管理端使用独立查询查看草稿和回收站。标签、点赞、收藏、评论及附件是文章的关联数据，软删除保留这些数据，永久删除才清理。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [PostsService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/PostsService.java) | Web 文章读写、发布、软删除及列表缓存 |
| [PostsAdminService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/PostsAdminService.java) | 管理端软删、恢复和永久清理 |
| [PostInteractionService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/PostInteractionService.java) | 单篇文章行锁下的点赞/收藏变更、计数回填与缓存失效 |
| [PostsMapper.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/PostsMapper.java) | 文章交互当前读锁 |
| [PostsMapper.xml](../../../../LiuTech/src/main/resources/mapper/PostsMapper.xml) | 公开和管理端独立查询、软删与恢复 |
| [TagsMapper.xml](../../../../LiuTech/src/main/resources/mapper/TagsMapper.xml)、[PostFavoritesMapper.xml](../../../../LiuTech/src/main/resources/mapper/PostFavoritesMapper.xml) | 标签和个人收藏计数按公开文章可见性过滤 |
| [CommentsService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/CommentsService.java)、[CommentsMapper.xml](../../../../LiuTech/src/main/resources/mapper/CommentsMapper.xml) | 公开评论统一检查关联文章可见性；管理查询与清理不受公开过滤限制 |
| [CommentsAdminService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/CommentsAdminService.java)、[CommentsAdminController.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/admin/CommentsAdminController.java) | 管理端完整评论关系分页、显式物理删除评论树，最深子孙先删 |
| [CommentThreadResp.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/CommentThreadResp.java)、[CommentParentResp.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/CommentParentResp.java) | 同文章关系快照与父评论摘要 |
| [PostVisibilityMapperTest.java](../../../../LiuTech/src/test/java/chat/liuxin/liutech/mapper/PostVisibilityMapperTest.java) | 公开关联查询和交互锁的实际 SQL 回归 |

## 数据流概览

```text
软删除文章
  → 只设置 posts.deleted_at
  → 公开文章、标签、评论、收藏查询过滤该文章
  → 保留标签关系与交互状态

恢复文章
  → 清除 posts.deleted_at
  → 原有关系重新可见

永久删除文章
  → 找到全部根评论（含软删除）
  → 复用 CommentsAdminService 按深度删除评论树
  → 清除标签、点赞、收藏、附件等关系
  → 物理删除文章，调整图片引用数

点赞 / 收藏
  → 事务内锁文章行
  → 读取交互状态 → 写交互记录 → 统计真实条数 → 更新文章计数
  → 清除 postList / hotPosts / latestPosts
```

## 一致性规则

- 公开文章列表、详情、热门、最新、推荐、收藏与浏览历史中的 `commentCount` 使用公开评论树的同一可见节点定义：评论自身及所有祖先均未删除，所属文章已发布且未删除。软删父评论会隐藏其全部后代并同步减少公开计数；恢复父评论后仍按每个节点自身的删除状态恢复可见性。后台统计保留独立查询口径。
- 公开文章热门、最新、个性化推荐和最新评论的 `limit` 在 Service 层复用 `PageQuery` 校验，范围为 1～500；非法值返回参数错误。Controller 的既有默认数量保持不变。
- 软删除与永久删除分开。软删除不能物理删除 `post_tags`，也不能覆写点赞/收藏的独立删除状态，否则无法撤销。
- 所有关联公开查询同时检查文章和关联记录。按评论 ID 读取也走专用公开入口，后台继续使用管理查询。
- 公开标签统计、收藏列表和个人收藏数量使用已发布、未删除文章的同一口径。文章写操作清除 `allTags` 与 `hotTags`，避免计数缓存漂移。
- 点赞与收藏共享文章行锁；锁持续至单次数据库事务结束，状态读取与计数更新在锁之后。列表缓存中含交互状态，写成功后必须失效。
- 评论 `parent_id` 是无级联自引用外键。永久删除按最大深度倒序去重，逐条删除子孙后删除根；不要依赖一次 `DELETE IN` 的行处理顺序。

## 管理端评论关系

`GET /admin/comments/{id}/thread` 由类级 `hasRole('ADMIN')` 保护。参数 `page` 默认 1、`size` 默认 500 且最大 500，可选 `snapshotMaxId`。响应为 `CommentThreadResp`：`commentId/postId/postTitle/snapshotMaxId/comments`，其中 `comments` 是现有 `PageResp<Comments>`。

首次查询取同文章最大评论 ID，后续页沿用这个 `snapshotMaxId`，按 `id ASC` 返回边界以内的全部节点和总量。查询包括其它根评论、父节点、兄弟和后代，包含软删除评论、隐藏文章及历史作者身份；不复用公开树的可见性裁剪，也不复用社区审查的最近 200 条线程截取。快照固定节点 ID 边界，新增评论在下次刷新读取；它不是冻结正文和删除状态的长期事务快照。

管理端列表和详情通过一次 JOIN 补充 `parent={id,postId,content,authorName,authorType,deletedAt}`，保留软删除父评论，真人与 AI 作者分别来自用户和角色记录；父节点不存在时为空。完整关系前端取尽所有页，核对总量、页数、节点数量、快照边界、文章归属、重复 ID 和目标评论；物理删除等变化导致不完整时明确要求刷新，不将残缺结果称为完整树。前端关系索引和遍历使用迭代算法，循环/孤儿/跨文章连接安全展开并标注，详见[后台管理](../../前端/后台管理/README.md#评论与资源详情)。

## 陷阱与约束

- 修复前已物理删除的标签关系没有保存副本，代码不能自动恢复；旧点赞/收藏删除标记也不能无差别清除。
- `@Transactional` 只定义事务边界，不自动串行化读改写。业务计数需要行锁或原子 SQL。
- `@TableLogic` 的通用 `deleteById` 是软删除，永久删除必须走显式物理 SQL。
- 已有计数漂移不在写操作中全库重算；需要修复旧数据时应另做有范围的对账。
