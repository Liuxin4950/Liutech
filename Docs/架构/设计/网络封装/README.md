# 网络封装架构

> 全链路 HTTP/SSE 封装：浏览器 ↔ 主后端、浏览器 ↔ AI 服务、AI ↔ 主后端、AI ↔ 大模型/TTS。读完能定位每个请求的发送方、客户端、超时与降级。
> 本文只讲**传输层封装**；SSE 事件协议、心跳与断流排查见[看板娘 SSE 流式与心跳机制](../../前端/看板娘/SSE流式与心跳机制.md)；跨服务密钥等硬约束见 `AGENTS.md` 与 [当前架构.md](../../README.md)。

## 目录

暂无（单文档未超 500 行）。

## 模块职责

LiuTech 的请求分五条链路，每条链路的封装位置和失败策略都不同：

| 链路 | 封装位置 | 归属 |
| --- | --- | --- |
| 浏览器 → 主后端 | axios 实例 + 拦截器 | 前端 |
| 浏览器 → AI 服务（SSE） | `fetch` + `ReadableStream` | 前端 |
| AI 服务 → 主后端 | `RestTemplate` | 后端 |
| AI 服务 → 大模型 | Spring AI `ChatModel` → OpenAI SDK | 后端 |
| AI 服务 → 外部 TTS | `RestTemplate` + JDK `HttpClient` | AI 服务 |

生产态所有浏览器请求先到 nginx，由 nginx 按 `location` 分流到各容器；开发态前端直连 `127.0.0.1:8080/8081`，只有静态资源走 vite proxy。

## 文件地图

### 前端 HTTP 封装

| 文件 | 职责 |
| --- | --- |
| [`Web/src/services/serviceConfig.ts`](../../../../Web/src/services/serviceConfig.ts) | 双服务配置：`ServiceType` 值对象、`getBackendURL`/`getAiBaseURL`（环境变量优先）、`SERVICE_CONFIG`（MAIN 30s / AI 60s） |
| [`Web/src/services/api.ts`](../../../../Web/src/services/api.ts) | 多实例工厂 + 请求/响应拦截器；响应双格式归一化（28-34 建实例，61-97 归一化，98-126 错误分支）；token 取自 `utils/auth` |
| [`Web/src/utils/auth.ts`](../../../../Web/src/utils/auth.ts) | Web 端登录凭证唯一读写入口（`getToken`/`setToken`/`removeToken`/`isLoggedIn`），与 Admin 同名同语义 |
| [`Web/src/utils/errorHandler.ts`](../../../../Web/src/utils/errorHandler.ts) | SweetAlert2 提示体系 + 5 秒同消息去重（`isDuplicateError`，166-181） |
| [`Web/src/services/sse.ts`](../../../../Web/src/services/sse.ts) | **SSE 协议解析唯一实现**：`parseSseEventText` 单帧解析（118）、`readSseStream` 读流+切帧（181）、`CONTRACT_VERSION` 与 envelope 剥离（32） |
| [`Web/src/services/writingStream.ts`](../../../../Web/src/services/writingStream.ts) | **写作助手流式客户端唯一实现**：`streamWritingAssistant` 负责 fetch、HTTP 错误文案、事件分发与未收到终态的断流判定；协议类型 `Writing*` 定义在此 |
| [`Web/src/services/writingReview.ts`](../../../../Web/src/services/writingReview.ts) | **写作采纳守卫唯一实现**：`useWritingReview` 保存请求前草稿、聚合建议、检查完整成功及编辑冲突；写作专用 HTML 净化阻断预览自动外连，不发网络请求 |
| [`Web/src/services/writingSession.ts`](../../../../Web/src/services/writingSession.ts) | **写作会话逻辑唯一实现**：真实活动、正文模式、多轮摘要、请求隔离；Admin同名镜像 |
| [`Web/src/services/aiStream.ts`](../../../../Web/src/services/aiStream.ts) | 看板娘聊天 SSE：复用 `sse.ts` 读流、事件分发、断流提示与取消请求 |
| [`Web/src/services/adminAgent.ts`](../../../../Web/src/services/adminAgent.ts) | Web 端写作助手薄封装（`stream`）：注入 baseURL 与 token，其余交给 `writingStream.ts` |
| [`Admin/src/services/serviceConfig.ts`](../../../../Admin/src/services/serviceConfig.ts) | Admin 统一 baseURL 解析（`getBackendURL` / `getAiBaseUrl`），与 Web 的 `serviceConfig.ts` 同策略：环境变量 → 开发本地 → 生产同源 |
| [`Admin/src/services/httpClient.ts`](../../../../Admin/src/services/httpClient.ts) | Admin 唯一 axios 工厂：注入 JWT、401 跳登录、403 跳权限页、业务错误统一提示后端 message；`normalizeResponse` 开关区分主后端与 AI |
| [`Admin/src/utils/auth.ts`](../../../../Admin/src/utils/auth.ts) | 登录凭证唯一读写入口（`getToken`/`setToken`/`removeToken`/`isLoggedIn`），全项目不再直接碰 localStorage 的 token |
| [`Admin/src/services/api.ts`](../../../../Admin/src/services/api.ts) | 主后端客户端：调用工厂（`normalizeResponse: true`）+ 导出 `get/post/put/del` 便捷方法 |
| [`Admin/src/services/aiClient.ts`](../../../../Admin/src/services/aiClient.ts) | AI 服务客户端：调用工厂（`normalizeResponse: false`，因 AI 部分接口直接返回原始对象/数组） |
| [`Admin/src/services/sse.ts`](../../../../Admin/src/services/sse.ts)、[`Admin/src/services/writingStream.ts`](../../../../Admin/src/services/writingStream.ts)、[`Admin/src/services/writingReview.ts`](../../../../Admin/src/services/writingReview.ts)、[`Admin/src/services/writingSession.ts`](../../../../Admin/src/services/writingSession.ts) | 与 Web 侧逐字节一致的四对镜像；提交前逐字节核验四对文件 |
| [`Admin/src/services/agent.ts`](../../../../Admin/src/services/agent.ts) | Admin 写作助手薄封装（`stream`，45 行）：注入 baseURL 与 token，其余交给 `writingStream.ts` |

### 后端出站封装

| 文件 | 职责 |
| --- | --- |
| [`LiuTech-AI/.../common/client/BackendApiTransport.java`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/common/client/BackendApiTransport.java) | AI → 主后端唯一 HTTP 传输层；集中 baseURL、超时、内部令牌和 `{code,data}` 解包 |
| [`LiuTech-AI/.../common/client/BlogApiClient.java`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/common/client/BlogApiClient.java) | 文章/分类/标签/作者消费适配；失败降级 null/空列表 |
| [`LiuTech-AI/.../common/client/AuthIntrospectionClient.java`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/common/client/AuthIntrospectionClient.java) | 调主后端 `/internal/auth/introspect`；成功身份按 token 摘要缓存 60s |
| [`LiuTech-AI/.../infra/config/AiHttpClientConfig.java`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/infra/config/AiHttpClientConfig.java) | AI 出站配置入口：大模型客户端允许正常重定向；TTS 专用客户端禁止自动重定向以便逐跳校验音频地址 |
| [`LiuTech-AI/.../service/tts/TtsSpeechService.java`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/service/tts/TtsSpeechService.java) | AI → SiliconFlow / GPT-SoVITS；TTS 专用 HttpClient、Semaphore 并发与 5s 状态缓存 |
| [`LiuTech/.../service/AiUserDataClient.java`](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/AiUserDataClient.java) | 主服务彻底删除用户前调用 AI 幂等清理接口；日常请求不调用 AI |

### 代理层

| 文件 | 职责 |
| --- | --- |
| [`Web/vite.config.ts`](../../../../Web/vite.config.ts) | 开发态只代理 `/uploads` → `http://localhost:8080`（16-22） |
| [`Web/nginx.conf`](../../../../Web/nginx.conf)、[`Admin/nginx.conf`](../../../../Admin/nginx.conf) | 前端容器内 nginx：静态托管 + `/api/`、`/ai/`；AI 音频有独立缓存 location，内部路径返回404 |
| [`nginx/conf.d/default.conf`](../../../../nginx/conf.d/default.conf) | 生产 location 拆分：`/api/`、`/ai/`、`/uploads/`、`/upload/`、`= /sitemap.xml` |
| [`nginx/conf.d/ai-proxy.include`](../../../../nginx/conf.d/ai-proxy.include) | SSE 代理、AI 音频缓存以及两组内部路径公网阻断 |
| [`nginx/conf.d/cors.include`](../../../../nginx/conf.d/cors.include) | 主后端 API 通配源 CORS |

## 数据流概览

```
浏览器
  ├─ axios 实例（MAIN，30s）──────→ nginx /api/ ──→ backend:8080
  ├─ fetch SSE（AI，无超时）──────→ nginx /ai/  ──→ ai:8081 ──→ SiliconFlow 大模型
  └─ fetch SSE（Admin 写作）──────→ nginx /ai/  ──→ ai:8081
                                        │
ai:8081 ──BackendApiTransport(3s/8s)────→ backend:8080（博客查询、身份内省）
        ├─ChatModel→OpenAI SDK─────→ SiliconFlow 大模型
        └─TtsSpeechService+Semaphore────→ SiliconFlow TTS / 本地 GPT-SoVITS

backend:8080 ──仅彻底删除用户时────────→ ai:8081 /ai/internal/users/**
```

## 1. 浏览器 → 主后端：axios 多实例

**实例工厂**（[`api.ts:28-34`](../../../../Web/src/services/api.ts)）按 `ServiceType` 循环创建，**不预设 `Content-Type`**——让 axios 按 data 类型自动判断（普通对象 JSON、`FormData` 自动带 boundary）。曾因默认 `application/json` 覆盖 FormData 检测，导致 TinyMCE 粘贴图片上传 400。

**请求拦截器**（[`api.ts:44-58`](../../../../Web/src/services/api.ts)）：通过 [`utils/auth.ts`](../../../../Web/src/utils/auth.ts) 的 `getToken()` 取 token（不直接碰 localStorage），拼 `Authorization: Bearer ${token}`。

**响应拦截器双格式归一化**（[`api.ts:61-97`](../../../../Web/src/services/api.ts)）：

| 分支 | 判定 | 处理 |
| --- | --- | --- |
| 标准 | `code` 为 number 且含 `message`/`data` | `code !== 200` → Toast + 抛 `err.isBusiness = true` |
| AI | 含 boolean `success` | `success !== true` → 同上；成功则包装成 `{code:200,message,data}` |
| 未知 | 都不匹配（如裸数组） | 包装成标准格式放行 |

上层调用方拿到的永远是 `ApiResponse<T>`，不感知背后是哪个服务。

**错误分支**（[`api.ts:98-126`](../../../../Web/src/services/api.ts)）：

- `401`：URL 含 `/user/` → 只 Toast；否则 `Swal.close()` + 清 token + 弹全局登录弹窗，**停留当前页**
- `403`：清弹窗静默
- 其他 4xx 且带 `message`：Toast + `error.isBusiness = true`

**`isBusiness` 的用途**：业务错误已在拦截器提示过，调用方 `catch` 里不要再弹通用模态框，否则覆盖 Toast。

**Admin 侧对应实现**（[`Admin/src/services/httpClient.ts`](../../../../Admin/src/services/httpClient.ts)）：同一套约定——错误分支统一提示后端 `message` 并标记 `isBusiness`；401 跳 `/login`、403 跳 `/403`（不弹窗）。主后端与 AI 两个实例共用这个工厂，仅 `normalizeResponse` 取值不同。页面写法 `if (!error?.isBusiness) message.error('...')`。

**为什么这样设计**：后端业务异常统一返回 HTTP 400 + `{code, message, data}`（`message` 面向用户可读），走的是 axios 错误分支。若拦截器不提示、由页面写死"操作失败"，用户就看不到"分类名称已存在"这类具体原因——这正是 Admin 历史实现的缺陷（已修复）。

## 2. 浏览器 → AI 服务：fetch + ReadableStream

不用 `EventSource` 的原因（[`aiStream.ts`](../../../../Web/src/services/aiStream.ts)）：它不支持自定义请求头（JWT）和 POST。

### 分层：一条协议实现，两类消费方

| 层 | 文件 | 职责 |
| --- | --- | --- |
| 协议层 | [`Web/src/services/sse.ts`](../../../../Web/src/services/sse.ts)（Admin 侧同名镜像） | 读流、切帧、JSON 解析、envelope 剥壳。不认识任何业务事件 |
| 写作采纳守卫 | [`Web/src/services/writingReview.ts`](../../../../Web/src/services/writingReview.ts)（Admin 侧同名镜像） | 不处理传输；只聚合待采纳结果并验证成功终态和草稿冲突 |
| 写作助手客户端 | [`Web/src/services/writingStream.ts`](../../../../Web/src/services/writingStream.ts)（Admin 侧同名镜像） | `POST {AI}/writing/stream` 的完整客户端：fetch、HTTP 错误文案、事件分发、连接中断判定、协议类型 |
| 看板娘客户端 | [`Web/src/services/aiStream.ts`](../../../../Web/src/services/aiStream.ts) | 复用协议层读流，自己负责看板娘事件集合、断流提示与请求取消 |

**分帧读取**（[`sse.ts:181-231`](../../../../Web/src/services/sse.ts)）三个要点：

```ts
buffer += decoder.decode(value, { stream: true })  // 避免多字节字符被截断
const frames = buffer.split(/\r?\n\r?\n/)          // 兼容 LF 与 CRLF
buffer = frames.pop() ?? ''                        // 保留半截帧留到下轮；流结束时再冲刷
```

**单帧解析**（[`sse.ts:118-169`](../../../../Web/src/services/sse.ts)）：按行取 `event:` / `data:` 前缀（忽略 `:` 注释行与 `id:`/`retry:`）；`data` 多行按 `\n` 拼接；JSON 解析失败返回 `invalid` 而不是抛异常，由调用方决定「跳过并留痕」。若 `payload.contractVersion === 1` 则剥掉 envelope 把 `payload` 交给上层——**后端当前不发送该字段**，走的是裸 payload 形态（见[看板娘 SSE 流式与心跳机制](../../前端/看板娘/SSE流式与心跳机制.md)）。

**事件集合**（与后端 `StreamingChatService` 对齐）：

| 消费方 | 消费的事件 |
| --- | --- |
| 看板娘 [`aiStream.ts`](../../../../Web/src/services/aiStream.ts) | `start` / `data` / `heartbeat` / `avatar-cue` / `audio` / `audio-skip` / `audio-complete` / `article-results` / `complete` / `error` |
| 写作助手 [`writingStream.ts:286-339`](../../../../Web/src/services/writingStream.ts) | `writing-event` 信封，统一 `started/activity/delta/proposal/references/heartbeat/completed/failed`；旧事件仅客户端兼容 |

**看板娘断流策略**（[`aiStream.ts`](../../../../Web/src/services/aiStream.ts)）：

- 每次 `streamChat` 只提交一次 POST。后端没有续传/幂等协议，客户端不自动重发原问题，也不发送 `lastSeq`。
- 未收到 `complete/error` 就结束或读取失败时，调用 `onError`；chatStore 保留已收到的正文并结束加载，用户可手动重试。
- HTTP 错误优先展示后端 JSON `message`；服务端 error 事件只报告一次错误。主动取消不报告连接错误。
- 每次请求持有自己的 AbortController，旧请求结束不会清理新请求；收到文本 `complete` 后仍继续消费剩余的音频事件。

**写作助手终态**：新写作信封严格校验版本、请求ID、连续序号和帧结构；坏帧、混协议、断流、取消、失败后晚到成功不允许采纳。不自动重连。写作终态或协议错误通过解析层可选shouldStop立即取消reader，聊天不启用该选项并继续音频。完整协议、段落补丁、原稿保护和前端会话状态见[写作事件与局部修改](../../后端/AI服务/写作事件与局部修改.md)。聊天仍消费原有事件，不受到写作协议改动影响。


## 3. AI 服务 → 主后端

`BlogApiClient` 的三个约定：

1. **超时显式注入**（连接 3s / 读 8s），不用框架默认的无限等待
2. **统一解析** `extractData(JsonNode)`：`code == 200` 且有 `data` 才返回节点，否则 null
3. **失败降级**：查询类方法返回 `null` 或空列表，异常只 `log.error`，避免主后端抖动导致 AI 工具调用整体失败

响应形态兼容分页对象（`records`）与裸数组两种（[`BlogApiClient.java:120`](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/common/client/BlogApiClient.java)）。

身份内省通过 `AuthIntrospectionClient` 完成。无效 token 为 401；主服务不可用为 503；只有无 token 的公开聊天进入游客模式。成功结果缓存 60 秒，博客工具查询继续维持 null/空列表降级。

## 4. AI 服务 → 大模型

[ChatClientConfig](../../../../LiuTech-AI/src/main/java/chat/liuxin/ai/infra/config/ChatClientConfig.java) 创建唯一 `CancellableOpenAiChatModel`，协议和响应解析委托原生 Spring AI 2 `OpenAiChatModel`，取消、完成和错误关闭原生SDK HTTP流。共享客户端由 `AiHttpClientConfig` 创建，供应商请求超时取 `spring.ai.openai.timeout`（300s），SDK重试关闭。

`SiliconFlowChatClient` 所有路径统一流式处理，按模式/角色注册工具、显式逐轮执行 `ToolCallingManager`、重新核对输入与累计输出预算；同步接口聚合流式文本。失败明确传播，写作不自动重发已经执行过的工具。详细生命周期见[模型预算与安全](../../后端/AI服务/模型预算与安全.md)。

## 5. TTS 与主服务反向调用

TTS 已完整迁入 AI 服务，主后端不再持有供应商密钥、状态探测、推理和缓存。AI 的 `TtsSpeechService` 使用禁止自动重定向的专用 JDK `HttpClient`，单请求设置超时，`Semaphore` 默认并发 1，状态缓存 5 秒。

主服务只在管理员执行用户彻底删除时调用 AI 数据清理接口；失败会中止主库物理删除。详细契约见 [TTS 与认证边界](../../后端/AI服务/TTS与认证边界.md)。

当前外呼边界：

| 目标 | 客户端 | 超时 | 说明 |
| --- | --- | --- | --- |
| SiliconFlow TTS | AI 统一 HttpClient / RestTemplate | 请求级120s | 音色、语音推理均在 AI 服务 |
| 本地 GPT-SoVITS | AI 统一 HttpClient | 请求级120s | 下载地址限制为同源并安全跟随最多3次重定向 |
| AI 用户数据清理 | 主服务 RestTemplate | 连接3s / 读8s | 只在彻底删除用户前调用，支持最多100个ID分片 |

邮件走 SMTP（`JavaMailSender`，QQ 邮箱 465 SSL），不是 HTTP 链路；COS 的 HTTP 由 SDK 内部处理，不在此配置。

## 超时与降级矩阵

| 链路 | 客户端 | 连接 / 读超时 | 重试 | 失败降级 |
| --- | --- | --- | --- | --- |
| 浏览器 → 主后端 | axios | — / 30s | 无 | 拦截器 Toast；401 弹登录 |
| 浏览器 → AI（SSE） | fetch + AbortSignal | 无客户端请求超时；服务器/代理有超时 | 无自动重发，用户手动重试 | 聊天保留 partial；写作失败不可采纳 |
| AI → 主后端（查询） | RestTemplate | 3s / 8s | 无 | 返回 null / 空列表 |
| AI → 主后端（身份内省） | BackendApiTransport | 3s / 8s | 无 | 60s 成功缓存；无效401、不可用503 |
| AI → 大模型 | ChatModel（Spring AI 2）+ SDK | `spring.ai.openai.timeout` 300s | 关闭自动重试 | 可读错误，截断不算成功 |
| AI → TTS | 统一 HttpClient / RestTemplate | 请求级120s | 无 | 单段失败发 `audio-skip` |
| 主后端 → AI（用户清理） | RestTemplate | 3s / 8s | 管理员重试 | 失败中止彻底删除 |

## 陷阱与约束

- **不要给 axios 实例预设 `Content-Type`**：会覆盖 FormData 自动检测，导致文件上传 400（[`api.ts:25-27`](../../../../Web/src/services/api.ts)）
- **不要用 `EventSource` 调 AI 流式**：它不支持 POST 与自定义头，拿不到 JWT
- **SSE 必须关 nginx 缓冲**：`proxy_buffering off` + `proxy_read_timeout 3600s`，否则失去流式（[`ai-proxy.include`](../../../../nginx/conf.d/ai-proxy.include)）
- **不要给非 SSE 路径加 `Accept: text/event-stream`**：会破坏 JSON 响应（406）
- **AI 服务与主后端的响应格式不同**：`{success,message,code}` vs `{code,message,data}`，新增 AI 非流式接口**不要引入第三种结构**；统一走 `api.ts` 归一化（见[跨服务规范](../../跨服务规范.md) 第 1 节）
- **`BlogApiClient` 无熔断**：只有超时与异常降级，主后端长时间慢时 AI 线程会被占用（可选改进项）
- **聊天与写作流都由用户手动重试**：后端未实现续传/幂等协议，不得用重复 POST 模拟断线续传
- **`sse.ts` / `writingStream.ts` / `writingReview.ts` / `writingSession.ts` 是四对跨端镜像，必须逐字节一致**：Web 与 Admin 各存一份，改完一侧必须 `cp` 同步另一侧，否则两端行为会发生漂移；自动化工作流是否启用见[当前架构](../../README.md)。镜像文件**不得引入应用内依赖**（`@/…`、`../…`），传输客户端的 baseURL 与 token 由调用方注入，采纳守卫只接受草稿和应用回调
- **新增 SSE 消费方不要再写第三份解析**：读流与切帧一律用 `sse.ts` 的 `readSseStream`，写作助手类客户端复用 `writingStream.ts`；只有事件集合、断流提示和取消策略属于各业务自己
- **坏帧由业务决定**：解析层将非法JSON交给调用方；写作链路必须使本轮失败，防止漏掉正文补丁后错误采纳，聊天保持原有容错策略
- **代理配置有两层**：前端容器内 nginx（`Web/nginx.conf` / `Admin/nginx.conf`）与根 nginx（`nginx/conf.d/`）都配了 `/api/`、`/ai/`，两套规则需同步，否则直接访问容器端口与走根网关的行为会不一致
- **身份边界**：`JWT_SECRET` 只属于主服务；`LIUTECH_INTERNAL_TOKEN` 两服务一致但不得下发浏览器，见 `AGENTS.md`

- **身份变化不复用旧请求结果**：聊天的普通请求传 `signal` 给 axios，SSE 请求由 `AiStream.cancel()` 中止；浏览器凭证变化通知与用户分桶恢复见[Markdown与会话](../../前端/看板娘/Markdown与会话.md#身份与持久化)。
