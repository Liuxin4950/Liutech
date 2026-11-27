# 资源管理架构

> 资源（zip/pdf/音频等）的上传、购买鉴权下载、管理端维护与下载记录。读完本文能看懂一个资源从「上传」到「被积分用户下载」再到「被彻底删除」的完整链路，以及下载鉴权与积分扣减的安全设计。

## 模块职责

资源 = 可下载的文件或外部链接，分**免费**与**积分**（付费）两种下载类型。涉及：

- 上传：文件走存储层（本地磁盘/COS，与图片共用 `FileStorage` 抽象），外部链接直接存 URL
- 购买：积分资源先购买（扣积分）再下载，唯一索引防重复购买
- 下载：后端鉴权后经存储层流式返回（不直出 URL，防止绕过积分）
- 管理：管理端 CRUD、软删/恢复/物理删除、下载记录查询

前端位置：Web 端在文章详情页下载附件（[`Web/src/views/PostDetail.vue:281`](../../../../Web/src/views/PostDetail.vue) 的 `handleDownload`，优先直链、失败回退流式下载），Admin 端在资源管理页（[`Admin/src/views/admin/ResourcesManagement.vue`](../../../../Admin/src/views/admin/ResourcesManagement.vue)）。

## 文件地图

| 文件 | 职责 |
| --- | --- |
| [\`controller/web/ResourceDownloadController.java:26\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/ResourceDownloadController.java) | 用户端购买/下载/直链/购买状态查询（`/resource/*`） |
| [\`controller/web/ResourceDownloadController.java:82\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/ResourceDownloadController.java) | `GET /resource/download-url/{id}` 直链下载地址（COS 预签名；本地存储返回 `url=null`） |
| [\`service/ResourceDownloadService.java:195\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ResourceDownloadService.java) | `getDownloadUrl`：鉴权与 `downloadResource` 一致，再由存储层签发短期签名 URL（有效期 10 分钟） |
| [\`resp/DownloadUrlResp.java\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/DownloadUrlResp.java) | `{url, expiresAt}`；`url=null` 表示当前存储不支持直链，前端回退流式下载 |
| [\`service/ResourceDownloadService.java:41\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ResourceDownloadService.java) | 核心：购买（积分扣减）、鉴权下载（路径校验 + 流式返回） |
| [\`service/FileUploadService.java:183\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/FileUploadService.java) | 资源文件上传（含草稿附件）、外部链接资源创建、附件删除 |
| [\`service/FileUploadService.java:219\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/FileUploadService.java) | `saveResourceFile` 私有保存入口：校验元信息 → 同一草稿任务内校验内容后复用 → 存存储层 → 入库；事务由公开上传入口管理 |
| [\`service/FileUploadService.java:401\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/FileUploadService.java) | `uploadResourceChunk` 分片接收（单片 ≤5MB，临时目录 `uploads/tmp/{userId}/{uploadId}/{index}.part`，标识白名单、拒绝符号链接、临时文件完成后替换分片） |
| [\`service/FileUploadService.java:456\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/FileUploadService.java) | `mergeResourceChunks` 分片合并（完整性校验 → 按序拼接 → 复用 `saveResourceFile` → 事务提交后清理临时目录） |
| [\`controller/web/FileUploadController.java:133\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/FileUploadController.java) | `POST /upload/resource/chunk` 分片上传接口 |
| [\`controller/web/FileUploadController.java:161\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/web/FileUploadController.java) | `POST /upload/resource/merge` 分片合并接口 |
| [\`controller/admin/ResourcesAdminController.java:24\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/controller/admin/ResourcesAdminController.java) | 管理端 CRUD + 下载记录查询（`/admin/resources`） |
| [\`service/ResourcesAdminService.java:33\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ResourcesAdminService.java) | 管理端实现：列表/创建/更新/软删/物理删（删物理文件+下载记录）/恢复 |
| [\`model/Resources.java:19\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/model/Resources.java) | 资源模型，`DOWNLOAD_TYPE_FREE=0` / `DOWNLOAD_TYPE_PAID=1` |
| [\`model/ResourceDownloads.java:22\`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/model/ResourceDownloads.java) | 下载记录模型，映射表 `download_logs`（`uk_user_resource` 唯一索引防重复购买） |
| [\`Web/src/services/post.ts:384\`](../../../../Web/src/services/post.ts) | 前端附件上传：>5MB 自动分片（5MB/片）逐片传 + merge；≤5MB 走普通上传 |
| [\`Web/src/services/post.ts:502\`](../../../../Web/src/services/post.ts) | 前端下载：blob 响应解包（拦截器会把非标准响应包成 `{code,message,data}`，取 `.data`） |

## 数据流概览

```
上传（≤5MB 普通上传）
  FileUploadController /upload/resource
    → FileUploadService.uploadResource → saveResourceFile
      → 查重候选：同用户 + 同名 + 同一未绑定草稿任务 + 10 分钟窗口
      → 元信息相同且存储内容逐字节一致 → 复用资源/草稿关联（isDuplicate=true）
      → 无草稿任务 / 内容或元信息不同 → 新建独立资源
      → fileStorage.save（本地或 COS，路径 resources/...）
      → resources 表插入（downloadType/pointsNeeded）
      → （可选）post_attachments 草稿附件关联
      → DB 回滚：补偿删除本次新保存的文件

上传（>5MB 分片上传，规避 CDN 传输超时）
  前端切 5MB/片（post.ts uploadAttachment）
    → POST /upload/resource/chunk × N（降低每次请求体积，耗时依实际链路而定）
    → POST /upload/resource/merge
      → 校验片数/单片大小/总大小（默认 ≤100MB）→ 按序拼接
      → saveResourceFile（同一草稿任务内查重，与普通上传同路径）
      → 提交成功：清理分片；失败回滚：保留分片供再次 merge

购买（积分资源）
  ResourceDownloadController POST /resource/purchase/{id}
    → purchaseResource：先插 download_logs（唯一索引防重）
    → PointsService.deductPoints（原子扣减，SOURCE_RESOURCE_DOWNLOAD）
    → 任一失败事务回滚

下载
  ResourceDownloadController GET /resource/download/{id}
    → 鉴权：免费 / 已购买 / 上传者本人，否则拒绝
    → extractResourceRelativePath（统一走 FileUtil 口径 + resources/ 前缀 + 穿越校验）
    → fileStorage.open 读取 → 流式返回（不直出 URL）

直链下载（大文件/对象存储）
  ResourceDownloadController GET /resource/download-url/{id}
    → 同一套鉴权（资源存在 / 免费或已购买 / 路径安全）
    → fileStorage.generateDownloadUrl(relativePath, name, 10min)
        ├─ COS：返回预签名 URL（带 content-disposition: attachment）
        └─ 本地磁盘：返回 null → DownloadUrlResp(url=null) → 前端回退 /resource/download/{id}

管理端
  ResourcesAdminController /admin/resources/*
    → 列表 / 详情 → 批量加载 associatedPosts
    → 创建 / 更新 / 软删 / 恢复 / 物理删（提交后清理文件）/ 下载记录分页
```

## 管理端资源与文章引用

`GET /admin/resources` 和 `GET /admin/resources/{id}` 返回 `associatedPosts`；每项为 `resourceId/postId/title/status/authorUsername/deletedAt`。实现见 [ResourcesAdminService](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ResourcesAdminService.java)、[ResourcesMapper.xml](../../../../LiuTech/src/main/resources/mapper/ResourcesMapper.xml) 和 [ResourcePostResp](../../../../LiuTech/src/main/java/chat/liuxin/liutech/resp/ResourcePostResp.java)。

查询先完成资源分页，再用本页资源 ID 批量查询有效的 `post_attachments` 引用，去重后按资源分组；不会把多篇文章 JOIN 到资源分页中，也不逐资源查询。文章不加公开可见性过滤，因此保留草稿和已软删除文章；已经删除的附件关联不计入引用。未绑定文章的草稿附件和独立资源可返回空清单。

[后台资源详情](../../../../Admin/src/views/admin/ResourcesManagement.vue)展示文件/链接、下载类型、积分、上传者、时间、状态和关联文章。已发布/草稿文章跳入后台编辑，已删除文章打开回收站；文章管理读取路由参数后用详情接口加载目标，而不从当前分页寻找。该管理查询不改变公开下载鉴权。

## 陷阱与约束

- **大文件分片**：前端对 >5MB 文件按 5MB/片上传，以降低 CDN 链路中单次请求体积。历史超时与重复提交的排查见[CDN 案例](../../../教程/CDN上传事故排查.md)；案例中的秒数不是当前链路的延迟保证。
- **重试与独立上传**：查重仅限「同用户 + 同名 + 同一非空 `draftKey` 下未绑定文章的附件 + 10 分钟窗口」，还需下载类型、积分、说明与文件字节一致。同名不同内容、不同草稿、无草稿上下文都保存为独立资源，避免价格和删除动作影响其它文章。候选时间参数使用应用 `Date`，与 `created_at` 入库类型一致，不与数据库 `NOW()` 混用。
- **查重保留附件关联**：命中后通过 `selectByDraftKeyAndResourceId` 返回原关联；关联缺失时补建，避免只显示资源但保存文章时绑定不到附件。
- **前端 blob 下载要解包**：axios 响应拦截器会把非标准响应包成 `{code,message,data}` 对象，`new Blob([response.data])` 会得到 15 字节的 `[object Object]`——取 `response.data.data`。
- **COS 控制台手动删对象不同步数据库**：对象删了数据库记录还在，下载报 400「文件不存在」；恢复需把原文件补传到原对象 key（数据库存的就是该 key）。
- **URL 解析必须走 `FileUtil.extractRelativePath` 统一口径**：曾自实现只认 `/uploads/` 前缀，COS 直出 URL（`https://static.liuxin.chat/resources/...`）解析失败导致下载报「非法资源路径」——已收敛到 FileUtil（兼容相对路径/站内完整 URL/COS 直出），新写解析不要自己拼。
- **永久删除与清理**：`ResourcesAdminService` 先删除下载/附件关联与资源元数据，数据库提交后才经 [StorageFileCleanup](../../../../LiuTech/src/main/java/chat/liuxin/liutech/storage/StorageFileCleanup.java) 清理文件；回滚保留原文件。该回调在当前进程执行，异常退出可能留下孤儿文件，不能视作持久清理队列。
- **下载鉴权在服务端**：流式下载（`/resource/download/{id}`）文件经后端代理返回，不暴露本地磁盘路径；直链下载（`/resource/download-url/{id}`）在**同一套鉴权之后**才签发短期签名 URL（COS 模式，10 分钟有效），前端拿到 `url=null` 必须回退流式下载，不能当作错误
- **分片边界与清理**：`uploadId` 仅接受 1～64 位字母、数字、下划线、短横线；临时目录按用户隔离，不跟随目录或分片符号链接。普通上传和合并均有外层事务；分片只在提交成功后清理，新正式文件在 DB 回滚后做补偿删除。
- **共享资源删除保护**：`DELETE /upload/attachments/{resourceId}` 没有文章/附件关联上下文，存在多个有效引用时拒绝删除；只有单一引用或未引用资源可销毁，物理文件在数据库提交后删除。显式引用已有资源仍共享价格和资源状态。
- **路径安全**：`isInvalidRelativePath` 拦截绝对路径与 `..` 目录穿越（[`ResourceDownloadService.java:229`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/ResourceDownloadService.java)），对本地磁盘与 COS 统一生效。
- **防重复购买**：`download_logs` 表 `uk_user_resource` 唯一索引 + `DuplicateKeyException` 捕获（[`Docs/SQL/sql.sql`](../../../SQL/sql.sql)）。
- **扣积分顺序**：先插购买记录、后扣积分，扣减失败靠事务回滚，避免"积分扣了但购买记录没插上"。
- **免费判定**：`isPaidResource` = `downloadType != FREE` **或** `pointsNeeded > 0`，两个条件任一成立都算付费，需购买后才能下载。
- **后台计费校验**：创建/编辑共用校验，下载类型仅允许免费或积分；免费强制将价格归零，积分价格必须大于 0、最多两位小数且不超过 `9999999999.99`。局部编辑不提交计费字段时保留原值，单独修改价格时沿用现行下载类型。后台表单切换免费同步清零，切换积分时给出正数默认值。
- **历史计费兼容**：购买与下载复用同一付费判定。历史“免费类型但正价格”的记录按既有价格购买；历史“积分类型但零价格”的记录创建零积分购买记录，不调用积分扣减、不新增积分流水，唯一键仍防止重复领取。负价格或缺失价格在购买前明确拒绝。此兼容不批量改价、不修改通用积分扣减规则，也不改变存储地址、COS 签名或鉴权下载入口。
- **上传者免购买**：资源上传者本人下载不扣积分（`hasUserPurchased` 判断）。
- 积分流水与余额扣减由 PointsService 统一管理，资源模块只传 `SOURCE_RESOURCE_DOWNLOAD`（`resource_download`）来源标识。
