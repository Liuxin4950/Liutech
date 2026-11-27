# 读者成长架构

> 个人中心展示真实统计、收藏文章、已购资源和最近动态；读者奖励继续复用主后端积分和行为记录。

## 目录

浏览上报与清空见[浏览历史](../浏览历史/README.md)，统一编码和日志见[跨服务规范](../../跨服务规范.md)。

## 模块职责

`/user/achievements` 与 `/user/activities` 仅访问当前认证用户。前端呈现服务端资格和最终余额；客户端不提交用户 ID、奖励金额或达成进度。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [UserActivityController.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/UserActivityController.java) | 成就查询、领取与动态分页入口 |
| [UserAchievementService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/UserAchievementService.java) | 规则、实时资格、用户行锁与领取事务 |
| [UserAchievementMapper.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/UserAchievementMapper.java) | 用户行锁和领取记录读写 |
| [UserAchievementClaim.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/model/UserAchievementClaim.java) | 领取记录实体 |
| [PointsService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/PointsService.java) | 唯一积分变动入口；用户行锁、版本条件与流水同事务 |
| [UserActivityService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/UserActivityService.java)、[UserActivityMapper.xml](../../../../LiuTech/src/main/resources/mapper/UserActivityMapper.xml) | 现存行为 UNION ALL 后全局排序分页 |
| [UserProfileService.java](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/UserProfileService.java) | 当前用户实时余额、评论/收藏/浏览统计 |
| [userActivity.ts](../../../../Web/src/services/userActivity.ts) | 成就与动态接口类型 |
| [UserAchievements.vue](../../../../Web/src/components/UserAchievements.vue)、[UserActivities.vue](../../../../Web/src/components/UserActivities.vue) | 成就组件保留但不再挂载个人页；动态、错误重试和分页 |
| [Profile.vue](../../../../Web/src/views/Profile.vue) | 资料编辑、签到、实时统计、浏览清空和内容布局；不再显示积分等级与静态徽章 |
| [ProfileLibrary.vue](../../../../Web/src/components/ProfileLibrary.vue) | 收藏/已购分页面板，按需加载、旧请求失效、下架状态与重新下载 |
| [postInteraction.ts](../../../../Web/src/stores/postInteraction.ts) | 复用现有交互通知：historyRevision 联动动态和统计，收藏事件刷新相关面板 |
| [resource.ts](../../../../Web/src/services/resource.ts) | 认证用户购买列表的类型与 API，接口见[资源管理](../资源管理/README.md) |
| [初始化 SQL](../../../SQL/sql.sql) | `user_achievement_claims` 当前完整表结构；历史迁移已折叠，不保留重复脚本 |
| [真实集成测试](../../../../LiuTech/src/test/integration/reader_achievements.py) | 本地 API/MySQL 并发、事务回滚、行为隔离与清理 |

## 数据流概览

```text
GET /user/achievements
  → 评论 / 浏览历史实时计数 + 已领取记录
  → in_progress / claimable / claimed

POST /user/achievements/{code}/claim
  → 当前认证用户 → 用户行锁 → 校验规则和既有领取记录
  → 新领取记录 → PointsService.addPoints → 余额 + 积分流水
  → 同一事务提交 → 返回最终任务状态与余额

GET /user/activities?page=1&size=10
  → 当前用户各来源记录 UNION ALL
  → occurred_at DESC, type ASC, id DESC → 数据库分页
```

## 规则与接口

| code | 当前资格 | 奖励与次数 |
| --- | --- | --- |
| `comment_10` | 10 条未删除且关联公开文章的评论，回复计入 | 2 分，每用户一次 |
| `read_10` | 现存历史中的 10 篇不同公开文章 | 2 分，每用户一次 |

`user_achievement_claims` 的 `(user_id, achievement_code)` 唯一键是持久幂等约束。请求按用户行锁串行后检查既有领取，重复请求返回已领取结果。领取记录、积分变动及流水必须在一个事务中成功；流水影响行数异常也抛错回滚。流水 `transaction_type/source_type` 为 `achievement`，`source_id` 指向领取记录。

成就查询返回 `code/title/progress/target/rewardPoints/status/claimedAt`；领取返回 `achievement/points`。动态使用现有 `PageResp`，每页 1～20 条，事件返回 `id/type/occurredAt/title/targetType/targetId`，时间显式携带 Asia/Shanghai 偏移。

动态来源包括评论、当前收藏、最近浏览、签到、领取、注册，以及管理员自己的公开发文；文章关联记录只展示仍公开的目标。不新增永久活动账本。

## 个人页数据刷新

```text
ProfileLibrary → /posts/favorites 或 /resource/purchases → 当前用户分页
Profile 清空 / 浏览历史页清空 → PostService.clearViewHistory 成功
  → postInteraction.historyChanged → UserActivities 刷新 + Profile 重新读取统计
  → 清空本页历史并使旧列表请求失效
```

清空只物理删除当前用户的 user_view_history，动态的 view 项随数据源消失；收藏、评论、签到、奖励和购买记录保留。请求失败不发送变更通知，不把已有数据伪装成已清空。账号切换或组件卸载后忽略旧请求。

## 签到并发与积分统计

CheckinService 先以 selectActiveForUpdate 锁用户，再检查当日记录、插入签到并调用 PointsService。此顺序与余额写入一致，避免并发签到先持有外键共享锁、后升级用户写锁形成死锁。唯一键冲突仍转换为“今日已签到”，同一用户同日只发一次奖励。

管理端发放/消耗按 points_transactions.amount 正负聚合，包含成就和负向 admin_adjust；前端来源名称按 PointsService 的实际常量展示。

## 陷阱与约束

- 浏览仅表示打开详情，不表示读完；历史按用户/文章去重，清空影响未领取进度，已领取记录和奖励保留。
- 浏览上报拒绝草稿、已删除和不存在的文章；不能仅在查询列表时过滤草稿。
- 当前个人统计直接查询数据库，不经过旧 `userStats` TTL 缓存；失败走统一异常，不能用 0 假装成功。
- 个人页以重新阅读和获取资源为主要入口，签到日历放入可展开区且展开时才加载，不用积分余额推算等级，也不把注册用户标为“已认证”。成就接口及奖励记录保留，页面不再并排显示两套成就。
- 前端请求使用代次避免账号切换后旧数据回填；领取期间禁用连点只是交互优化，数据库才是防重依据。
- 迁移需在主库执行，回退代码仍保留领取表与积分流水；不能删除领取记录让用户再次领奖。
- 集成脚本仅连接本机，创建专属测试账号/文章；按测试生成的 ID 清理，失败注入触发器只影响该测试用户，不包含凭据。
