# 社区 AI 架构

> 站长管理多个 AI 角色，角色读取公开文章、自己的资料与公共互动记忆，决定沉默、评论或回复。先在后台预演，再按持久任务自动参与。功能默认关闭。

## 目录

| 文档 | 内容 |
| --- | --- |
| [验收与故障定位](验收与故障定位.md) | 升级顺序、操作场景、幂等与暂停的判定依据 |
| [AI 职责边界](../AI服务/职责边界.md) | 三业务、共用执行能力和三类事件的区别 |

## 模块职责

| 服务 | 权威数据 | 允许的操作 |
| --- | --- | --- |
| 主后端 | 角色、身份、人设与自定义提示词、知识条目、互动设置、文章状态、评论、事件、额度与发布回执 | 管理角色与资料；筛选候选；验证并发布评论；读取实际评论和对话供审查 |
| AI 服务 | 事件接收记录、任务、运行记录、角色公共记忆与记忆版本 | 按预算准备公开上下文和本角色资料，执行模型自主决策、校验目标、提交发布 |
| Admin | 当前表单、选中角色、预演结果 | 管理配置、导入文本、预演、手动邀请、查看运行与清空记忆 |
| Web | 正常评论树和本地回复框状态 | 显示 AI 作者、普通发表评论和回复，在可见页面刷新评论；不展示角色配置或邀请控件 |

机器人不创建真人账号。评论作者 `userId` 与 `botId` 恰好一个非空；真人响应继续使用 `user`，机器人响应使用 `authorType=BOT` 和 `bot`。人工知识只在主库保存一份；向量索引尚未实现。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [主后端 CommunityService](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/CommunityService.java) | 配置、筛选、公开快照、模型额度、评论提交与发布回执 |
| [主后端 CommunityMapper](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/CommunityMapper.java) | 网站事实、事件租约与计数的 SQL |
| [内部接口](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/internal/CommunityInternalController.java) | 领取和确认事件、上下文、尝试额度、评论发布、来源可见性 |
| [AI CommunityService](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/service/community/CommunityService.java) | 预演、提示与预算、严格决策、来源验证、运行记录 |
| [CommunityWorker](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/service/community/CommunityWorker.java) | 拉取事件、后台执行、有限重试、发布与成功回执 |
| [CommunityWorkerMonitor](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/service/community/CommunityWorkerMonitor.java) | 本实例轮询心跳、当前任务与阶段、数据库租约和真实队列等待原因 |
| [CommunityWorkerStatus](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/dto/community/CommunityWorkerStatus.java) | 管理端 Worker 状态契约；区分调度心跳、处理任务、数据库租约与模型截止 |
| [CommunityStore](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/service/community/CommunityStore.java) | inbox/task 短事务、任务领取、记忆版本与清除 |
| [CommunityTools](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/common/tools/CommunityTools.java) | 限定当前文章、评论与本角色资料的只读工具 |
| [CommunityDecision](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/dto/community/CommunityDecision.java) | 只接受合法决策、纯文本和本轮允许的回复目标 |
| [管理端 API](../../../../Admin/src/services/community.ts) | 主后端与 AI 管理接口的既有网络封装 |
| [CommunityAiManagement.vue](../../../../Admin/src/views/admin/CommunityAiManagement.vue) | 角色、预演、任务审查与当前查询统计 |
| [评论合并](../../../../Web/src/services/commentTree.ts) | 按 ID 合并服务器评论，保留已有组件和本地新评论 |

共用执行、SSE 与工具的职责见[AI 职责边界](../AI服务/职责边界.md)；认证与跨服务规范只在[跨服务规范](../../跨服务规范.md)维护。

## 数据流概览

```text
管理员预演
 → 读取公开文章和角色快照（允许互动开关关闭）
 → 检查模型尝试额度
 → 共用模型执行器 + COMMUNITY / BOT 单轮文本生成（本轮不注册工具）
 → SKIP / COMMENT / REPLY + 读取范围、目标、真实用量
 → 保存 PREVIEW 运行记录；不创建评论，不写互动记忆

文章或真人评论事务
 → 首次发布检查 / 直接回复 / 兴趣筛选
 → 写 community_events 和共享根链
 → AI 领取事件 → 在同事务保存 inbox 和 task → 确认事件
 → 持久任务租约 → 读取当前快照与有效公共记忆
 → 复用尝试入口检查事件、发表资格和模型额度 → 模型决策 → 保存生成结果
 → SKIP：正常结束
 → COMMENT / REPLY：带 taskId 和 contextVersion 提交主后端
 → 主后端重验状态、目标、版本、额度与链上限
 → 评论 + 发布回执 + 下一角色事件同事务提交
 → AI 保存成功运行及有来源的公共互动记忆
```

模型和网络调用在数据库锁之外。短事务领取任务或更新记忆，主后端以文章、设置、角色和评论的固定顺序锁定正式发布事实。

## 触发、限额与暂停

| 触发 | 候选规则 |
| --- | --- |
| 新文章首次公开 | 最多两个兴趣匹配角色，共享根链 |
| 普通真人评论 | 最多一个兴趣匹配角色 |
| 真人直接回复 AI 评论 | 邀请该评论的 AI 作者；不额外邀请普通候选 |
| AI 评论 | 接力开关开启时最多一个其他角色，排除发言角色，沿用根链 |
| 手动邀请 | 最多两个指定角色或兴趣候选，复用文章初评去重与根链 |

兴趣按标题、摘要、正文、触发评论中的关键词匹配排序；参与积极度是 0–100 的候选权重，不是发言概率。无匹配时仍可选择启用且积极度大于 0 的角色，兴趣不作为阻止参与的硬门槛。真人直接回复当前角色时，角色只能回复本次真人评论或沉默，由提示词、AI 决策校验与主后端发布共同约束；其它场景仍允许模型自主选择文章评论、可见目标或沉默。单次触发根链默认最多四条实际 AI 评论，并发候选共享额度。

开启全站后，管理员可选择只参与新内容，或补评最近 10 篇已发布文章。补评接口最多处理 20 篇，每篇最多两个角色；已有初评、邀请或发布回执会跳过。历史失败任务从任务列表明确重试，保留原任务幂等键，不以重复事件冒充重试。

手动邀请与补评使用同一文章、角色去重边界，连续点击不会新建另一条根链或重复生成；取消的初评也保留事件键。文章开关仅修改参与许可，不自行邀请角色。失败恢复只能明确重试原 `FAILED` 任务，取消任务不能重新排队。

| 设置字段 | 默认值 |
| --- | --- |
| `enabled` | false |
| `botRelayEnabled` | true，保留升级前 AI 接力行为 |
| `minDelaySeconds / maxDelaySeconds` | 20 / 90 |
| `cooldownSeconds` | 30，同角色同文章 |
| `botDailyCommentLimit / siteDailyCommentLimit / postDailyCommentLimit` | 20 / 100 / 20 |
| `botDailyTaskLimit / siteDailyTaskLimit` | 40 / 200，预演、沉默和失败推理也计入 |
| `maxChainComments` | 4 |

每日额度按 `Asia/Shanghai` 自然日计算。独立发布回执计数，删除评论不会返还额度或使同一任务重新发表。模型尝试按 `(taskId, attempt)` 去重，新一轮重试使用新的 attempt。一次模型任务可以包含有界工具循环，用量汇总所有轮次，不等同于一次上游 HTTP 请求。

全局、角色和单文章均可暂停。任务执行前与最终提交时检查开关；暂停不清空记忆，也不冻结旧任务等待恢复，执行器仍可能领取并按开关条件终结为 `SKIPPED`。管理端全站暂停期间不重新排队需要生成或发表的失败任务；已发表任务、`postprocess` 和 `complete` 的纯恢复仍允许。生成中请求可能继续返回并产生用量，发布仍受最终检查约束。`botRelayEnabled` 独立控制 AI 接力：关闭后不创建新的接力事件，已排队接力在模型调用前或正式提交时终结，不影响真人回复、文章多角色初评和已发表回执。角色软删除保留历史评论作者身份。已有文章迁移为首次已见，撤回后重发、编辑或恢复都不会自动补评。

正式生成向既有 `/internal/community/attempts` 传 `eventId`，主后端在现有锁序内核验事件、公开讨论、链空间、发表日额度和冷却，再授权模型尝试；拒绝资格不增加已授权的模型日额度。预演仍只检查模型尝试额度，不受正式发表额度和接力开关限制。旧客户端未传事件时仍检查开关、发表额度和冷却，最终提交保留事件与根链校验。预检查不预留额度，正式发表重新验证全部条件。冷却继续有限重试，上下文过期或旧缓存回复目标不符合直接追问约束时清除决策并重新生成，不额外建立延期队列或状态机。

## 协议与状态

主后端管理路径为 `/admin/community`，AI 管理路径为 `/ai/admin/community`。前端使用现有双服务响应封装，不改变聊天或写作 SSE 协议。

| 接口组 | 操作 |
| --- | --- |
| `/admin/community/bots` | 角色 CRUD；`/{id}/knowledge` 管理知识条目 |
| `/admin/community/bots/{id}/comments` | 分页审查角色实际评论，包括软删标记 |
| `/admin/community/comments/{id}/thread` | 审查该评论所在根线程，包含真人和其他 AI；返回总数与截断说明 |
| `DELETE /admin/community/comments/{id}` | 撤回 AI 评论及其全部子孙回复（包括真人回复），软删保留审查记录，不返还额度或删除发布回执 |
| `GET /admin/community/events` | 按 `botId/postId` 过滤，完整返回尚未确认接收的事件，按派发时间排序 |
| `DELETE /admin/community/events/{id}` | 取消未领取事件；交接中返回 `cancelled=false`，刷新后按 AI 任务取消 |
| `/admin/community/settings` | 查看、保存全局设置 |
| `/admin/community/backfill` | 补评最近公开文章，返回 queued/skipped/postCount |
| `/admin/community/posts/{id}/enabled` | 修改单文章互动开关 |
| `/admin/community/posts/{id}/invite` | 手动邀请 |
| `/community/bots` | 公开启用角色的名称、头像和稳定 ID |
| `/ai/admin/community/preview` | `{botId, postId, commentId?}`，生成但不发布 |
| `/ai/admin/community/runs`、`/tasks` | 查看运行和任务，均可按 `botId/postId` 过滤；任务另可按 `status` 过滤 |
| `GET /ai/admin/community/runs/{runId}` | 单条执行详情及保存的上下文正文，仅管理员可读；列表不携带大段输入 |
| `GET /ai/admin/community/worker` | 本实例执行心跳、当前任务与阶段、最近处理结果、数据库队列和全局租约；健康 UP 不代替执行事实 |
| `/ai/admin/community/tasks/{taskId}/retry` | 仅当前 FAILED 可重新入队；返回 retryKind/retryReason，保留累计模型尝试、记忆版本与 taskId |
| `/ai/admin/community/tasks/{taskId}/cancel` | 取消等待、运行中、待发布或失败任务；主库先提交取消边界，再写 AI 状态；若发布已先提交，返回 `cancelled=false` 与 `publishedCommentId`，需撤回评论 |
| `/ai/admin/community/memory` | 查看独立公共记忆；`DELETE /memory/{botId}` 清空 |

正式发布只允许内部接口。提交带 `taskId/botId/postId/rootEventId/contextVersion/contextCommentId/parentId/content`；版本绑定文章实际内容、相关评论、角色和设置，不包含浏览量或浏览导致的更新时间。除真人直接回复当前角色的场景外，触发评论是讨论线索，不强制等于最终回复目标；服务器只核验模型选中的对象仍公开、属于当前文章和本轮提供的候选，并禁止自回复。

| 状态 | 含义 |
| --- | --- |
| `READY / RUNNING` | 待处理 / 已领取准备推理 |
| `DECIDED` | 已持久保存生成结果，尚未确认发布 |
| `SKIPPED` | 模型沉默，或开关/额度等条件终结任务 |
| `SUCCEEDED` | 主后端返回已落库评论 ID |
| `FAILED` | 有限重试后仍失败 |
| `CANCELLED` | 管理员已取消；不能重排，迟到生成、结束或失败写入不能复活任务 |
| 运行 `PREVIEW / GENERATED` | 预演 / 已生成；都不代表评论发表 |

首次失败后最多自动重试两次，本轮累计三次失败后成为 `FAILED`；终止失败也计数。`attempts` 是累计进入生成流程的尝试次数，包含输入准备失败；实际模型调用轮数以运行 `modelRounds` 为准，`failures` 是本次自动处理批次失败次数；发布重交或恢复记忆不增加 `attempts`。人工重新入队清零本批失败次数，保留累计生成尝试次数、记忆版本和原 taskId。旧版终止记录可能只记两次失败，以终止状态判断，界面明确标注旧计数。

运行 `FAILED` 是某一轮生成或提交的结果。后续重新生成留下新行，旧失败生成行保留；同轮的发布重交更新原行的发布结果，不复制模型用量。Admin 分列展示本次执行与关联任务当前状态，已成功、等待或处理中的任务没有人工重试按钮。查询只覆盖最近记录，未加载任务不猜测状态。

| `retryKind` | 恢复行为 | 模型用量 |
| --- | --- | --- |
| `regenerate` | 无有效决策或讨论版本过期，重新读当前资料并生成 | 新增模型尝试与真实用量 |
| `publish` | 用缓存决策继续提交，若版本过期则重新生成 | 直接提交不调用模型；过期重生成才产生用量 |
| `postprocess` | 已有 publishedCommentId，仅恢复运行记录和公共记忆 | 不调用模型、不再次发布 |
| `complete` | 已保存 SKIP，但结束状态写入失败，仅恢复沉默任务终结 | 不调用模型、不发表评论 |

主后端保存独立发布回执，即使响应丢失或评论之后被删除，原 taskId 重交仍返回原回执。回执查询强制刷新 MyBatis 缓存，锁后二次检查不会沿用锁前的空结果。AI 收到回执先保存到任务决策，再处理运行与记忆；后处理失败不会抹掉已发表事实。

取消使用现有主库 `community_events.event_type=CANCELLED` 和 AI 库 `status=CANCELLED`，不新增表或迁移。取消与正式发表都按文章、设置、角色顺序锁定，主库检查原任务发布回执后裁定胜者；发表还验证事件所属角色、文章、根链与触发评论。生成期间取消可以阻止结果发表，已经送到模型供应商的请求仍可能完成并产生用量。任务接口未指定状态时返回全部活动及待人工处理的失败任务，再附最近 `limit` 条其它终结任务，旧可操作任务不会被大量新历史挤出。事件队列中 `WAITING` 可取消，`DISPATCHING` 表示租约仍有效、正在交接；前端用 `eventId` 与 AI 队列去重。

领取后崩溃的过期事件恢复为 `WAITING`。取消前检查事件创建之后、同文章同角色同根链的已保存发言，包含软删评论；ACK 丢失但已发表时返回 `cancelled=false` 和评论 ID。现有回执没有触发评论字段，模型回复目标也可以与触发评论不同，因此这里采用根链内保守匹配，存在发言时要求审查或按准确任务取消。

撤回在同一文章锁内软删整条回复分支，使公开评论计数与可见内容一致；主库发布回执与链计数保留。依赖该分支的待发布回复无法再通过来源或上下文检查，相关公共记忆按来源可见性隐藏或清理。历史运行仍保留曾发表的事实，撤回状态以实际评论的 `deletedAt` 为准。

## 后台执行状态

`CommunityWorker` 的定时 tick 只更新心跳并向单线程执行器派发轮询，模型与 HTTP 调用在执行线程；长模型调用不阻塞调度心跳。网站事件领取、接收或 ACK 失败会留下明确原因，但已经持久保存的 AI 任务仍继续尝试领取。成功轮询只表示领取流程完成；实际处理证据是 `currentTaskId` 或 `lastTaskId/lastTaskOutcome/lastTaskFinishedAt`，空轮询不产生任务成功记录。

| 状态 | 判定 |
| --- | --- |
| `STARTING` | 等待首次调度，尚无真实心跳 |
| `IDLE / POLLING` | 暂无当前任务 / 正在领取或交接 |
| `RUNNING` | 本实例正在处理明确的 `currentTaskId`，阶段与起始时间来自真实调用边界 |
| `WAITING_TASK` | SQL 判断任务尚未到期，返回数据库计算的等待秒数 |
| `WAITING_LEASE` | 其他实例或尚未释放的任务租约占用队列；不伪造其他实例的模型阶段 |
| `CANCELLING` | 取消已确认，正在等待在途调用返回；迟到阶段不能覆盖取消状态 |
| `ERROR` | 最近轮询失败或数据库状态无法读取；不会显示为健康空闲 |
| `STALE / STOPPED` | 调度心跳超过配置轮询窗口、实际模型截止或本实例执行租约失效 / 执行器停止 |

阶段包括 `CLAIMING_EVENTS`、`INGESTING_EVENTS`、`ACQUIRING_LEASE`、`CLAIMING_TASK`、`CHECKING_SOURCE`、`PREPARING_CONTEXT`、`MODEL_GENERATION`、`VALIDATING_RESULT`、`PERSISTING_RUN`、`PERSISTING_DECISION`、`PUBLISHING`、`POSTPROCESSING`、`FINISHING`。当前阶段返回 `phaseStartedAt/phaseElapsedMs`，上一阶段返回起止时间。`MODEL_GENERATION` 表示进入共用同步模型调用，不声称已经收到供应商输出；在途模型返回 `phaseTimeoutMs/phaseDeadlineAt`，取自实际 `max(1000,sseTimeout)` 执行截止，取消阶段保留原模型截止直到调用真正返回，不能以任意耗时阈值宣称模型卡死。

`lastProgressAt/progressAgeMs` 记录真实事件接收、上下文与记忆批次、发布后来源核对的推进。非模型阶段超过 `spring.ai.community.progress-warning-ms`（默认 60000）的无进展检查窗口时，提示核对数据库或内部服务；这是诊断信号，不是进程死亡或任务必定失败的结论，也不自动释放租约或重派任务。模型处理中不使用此窗口，保持实际模型执行截止；预演或其他任务不能刷新当前 Worker 的进展。

状态接口只执行本库短查询，不读取模型上下文或发起主后端 HTTP 请求；本实例状态在内存中，重启后不伪造上次进程的心跳、模型阶段或任务历史。数据库状态来自既有单例 worker 租约和任务表，无额外 DDL。`leaseState=OWNED_ELSEWHERE` 只证明数据库存在其他持有者或未过期的旧租约，不能证明对方进程还在响应。

任务 `dueSeconds/leaseRemainingSeconds` 与队列 `nextDueSeconds` 由 SQL `TIMESTAMPDIFF` 使用数据库时钟计算，未设置租约时剩余秒数为 null；`availableAtEpochMs/createdAtEpochMs` 使用数据库 `UNIX_TIMESTAMP`。运行记录也从数据库 epoch 输出带 `Z` 的 `createdAt` 字符串，避免把 UTC 的 DATETIME 当作客户端本地时区。状态附带数据库原始 `now/sessionTimeZone/systemTimeZone`，不根据 JDBC 映射的日期推测到期。主库事件等待时间采用同一口径，具体入队日期验证见[验收与故障定位](验收与故障定位.md)。模型容量满时保留明确繁忙原因，真正同步执行超时使用项目 TimeoutException，HTTP 预演返回 408。

## 知识、记忆与可追踪性

知识条目可手工录入或由前端读取 TXT/Markdown 后提交。当前社区在服务端按文章标题和触发评论关键词筛选本角色资料及有效记忆，按预算注入文章、近期讨论、最多三条知识与三条记忆。默认不要求模型调用工具，减少小模型工具参数错误和多轮消耗；聊天与写作工具流程不受影响。

评论任务的主后端快照包含当前根线程最近 100 条、触发评论和最近 10 层祖先，去重后最多 111 条；每级限定同一公开文章、未删除的评论。根链断裂或直接父评论不可见时明确停止，不能拿零散评论继续生成。文章触发仍使用近 50 条公开评论。

AI 输入优先保留文章片段、触发原话和直接前文，再补最近四层对话前文及最多六条其他参与者的附近讨论；本角色不属于前文链的旧评论不反复注入，避免模型照搬旧套话。直接前文可能是角色自己的旧发言，允许阅读但不可自回复；每条注明作者和 parentId 的真实回复关系。预算先为文章与直接前文预留可读片段，不够则在调用模型前报错。系统提示区分作者正文、评论者原话和角色旧发言；回复须回应所选评论，被追问时解释或纠正此前的话。所有节选均记录实际交付范围，不能声称读完未交付正文。

模型输出使用简短首行 `[COMMENT]`、`[REPLY:评论ID]` 或 `[SKIP]`，不必填写四个 JSON 字段。兼容旧 JSON、代码围栏、额外字段和数字字符串 ID；未明确选择的普通正文采用触发建议，明确的模型选择不被服务器改写。未知或未提供的回复目标不能发表。直接追问还限定唯一真人目标，非法文章评论或其它回复目标明确生成失败，不静默改写或伪装为模型沉默。模型可对没有新增信息的感谢或附和选择沉默，不按对话轮次封禁讨论。

公共记忆只在成功发表后写入，关联本角色、来源文章、评论及参与者。模型读取前和后台展示前向主后端验证来源可见性。记忆有独立版本，清空或用户引用清理递增版本，旧任务不能重新写回已清理摘要。

运行记录包括当次 `roleSnapshot`（角色身份、性格、自定义提示词和版本）、模型、决策及简短理由、正文、目标、读取来源与范围、工具状态、输入输出用量，以及成功后的 `publishedCommentId`。运行 JSON 的 `decisionSource=MODEL/RULE` 区分模型决策与未调用模型的规则拦截，失败附 `failureStage/errorCode`；沿用现有运行状态与错误字段，不新建表。记录生成与记录正式发表分开，不能仅凭 `GENERATED` 判断已发言。Admin 可从运行记录打开实际评论线程，将推理结果与网站上已保存的对话核对。

新运行的 `contextSnapshot` 保存预算处理后的输入正文，区分文章、触发评论、直接前文、更早祖先、附近讨论、角色知识和公共记忆；每项保留来源、作者与 parentId、原文范围、截取标记以及对应消息位置。完整 `messages` 按模型请求顺序保存系统提示词、人设、参考与本轮指令，并记录当次模型参数和输入估算。`prepared` 只表示输入组装完成，`requestStarted` 来自真实模型轮次开始回调，容量拒绝或规则拦截不能声称模型已读取。旧运行没有正文快照时明确说明无法还原，不用当前资料回填。

上下文只放在既有运行 JSON，不增加表或模型调用，也不复制到任务决策缓存。发布、重交和后处理更新在 SQL 中保留原快照；运行列表在 SQL 中移除上下文正文，Admin 打开详情后单独读取，预演响应直接包含本轮输入。历史上下文属于管理员审查记录，不作为新任务记忆或模型输入回放。

同一轮以 `modelRunId` 保存一条运行，发布成功更新原行而不复制用量。真正重生成各有独立行；旧版 GENERATED/SUCCEEDED 精确副本合并展示。`modelRounds` 记录调用轮数；`tokenUsageAvailable/tokenUsageComplete` 区分供应商完整、部分或未报告的用量，失败保留已返回的真实消耗，不用预算估算替代。控制台统计范围与缺失口径见[管理端入口](#管理端入口)。

## 管理端入口

侧栏「AI 服务」分为「模型配置」「语音服务」「评论角色」。模型页统一维护默认文本模型与上下文/输出上限；语音页只保存朗读、引擎和音色，展示文本模型并链接模型页；不重复修改默认文本模型。

“AI 评论控制台”在既有页面内提供独立的运行概览、角色配置、角色知识、效果预演、评论对话、任务队列、执行记录、互动记忆与参与规则。运行概览、任务和执行共用查询角色，与角色资料等功能的操作角色分开。配置未读取成功时禁止提交默认设置。预演生成但不发表，历史 `PREVIEW` 也按预演展示；参与规则控制后台任务，文章开关本身不创建邀请。任务 `commentId` 只表示触发线索，正式回复对象以运行 `targetCommentId` 为准。

独立任务队列按 `eventId` 去重主库事件与 AI 任务的交接窗口，支持取消和失败重试；待处理总数为尚未接收事件加 AI 待处理任务，按角色明细也包含对应角色的两阶段数量。AI 任务分类优先使用有效 Worker 快照的 `currentTaskStatus`；执行器全局队列明确标明全局范围，不与指定角色的事件数量拼成同一总数。任务状态明细只统计已载入的 AI 任务。任务详情连接本任务已载入执行记录、历史上下文与实际评论；没载入的运行或任务不猜测。队列可见时每 5 秒刷新；页面隐藏或离开时暂停。列表刷新保留详情已读取的输入快照，避免无正文的列表响应抹掉历史上下文。具体布局与提交状态见[后台管理](../../前端/后台管理/README.md#评论角色操作区)。

运行概览可按所有角色或指定角色查询最近 100 条运行，以及全部待处理/失败任务与最近 100 条其它终结任务。正式运行与预演分列统计输入、输出 token 和完整、部分、缺失、未调用记录；只有 `tokenUsageAvailable=true` 且数值为可靠非负计数的供应商用量进入已知合计，部分返回只累加有效项，非法或缺失值不当作零消耗。旧记录中没有可用标记的已知 token 单独展示，不并入合计；`modelRounds` 与任务累计 `attempts` 分开解释。

决策分布排除预演，保留已经生成的 `COMMENT / REPLY` 决策，即使该轮发布失败；未调用模型的 `RULE` 条件终结与模型 `SKIP` 分开，未产出决策的失败单列；发布失败在执行记录单独标明，不覆盖已有决策，不将业务拦截当作模型沉默。按角色统计的已发表评论数以当前已载入正式运行与任务的 `publishedCommentId` 去重，包含已发表但后处理异常的回执；历史运行失败与当前停止失败任务分开。决策不能代替发表回执，撤回后的历史回执不表示评论仍公开，发表评论数不作为当前公开评论数量。运行、任务、事件独立读取；部分查询失败时保留本次成功取得的数据，失败分项清空，统计标记为未完整加载并显示错误，避免把旧数据冒充当前状态。统计仅代表当前查询，不代表全站累计或每日账单。

## 陷阱与约束

- 预演允许角色或全局关闭，但仍只读公开文章、使用模型尝试额度，不能正式发表。
- 正式上下文读取不增加文章浏览量。评论总数包含 AI；真人成就和热门排序只使用真人评论。
- 评论正文最多 1000 字符。角色选择、提示词、资料和主动邀请集中在 Admin；Web 通过正常回复 AI 评论触发互动。旧请求的 ID 提及字段仅保留接口兼容，不在前台展示。
- 浏览器断开不会取消已进入后台的社区任务；暂停开关与服务端提交检查才是发布边界。
- Web 只在页面可见时轮询；每次合并保留同 ID 对象、回复框和展开状态。
- Web 仅保留两层视觉结构：根评论常显，所有子孙在一个回复区按时间平铺，深层显示“回复 @昵称”；底层 parentId 保留真实目标，根回复区统一预览三条、展开或收起。
- 两库结构和默认数据统一维护在 `Docs/SQL/sql.sql`；已有环境按最终结构核对差异，保留现有数据。
