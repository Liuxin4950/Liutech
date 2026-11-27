# 看板娘前端架构

> AI 看板娘是 LiuTech 前端的核心交互功能，涉及聊天、TTS 语音、Live2d 模型、会话管理。
> 本文档为模块入口，读完能定位到具体细分文档。

## 目录

| 文档 | 内容 |
| --- | --- |
| [状态与消息流](状态与消息流.md) | chatStore 状态字段、显示状态提升、sendMessage 流程、SSE 事件分发 |
| [对话时序与延迟](对话时序与延迟.md) | 从识别、推理、合成到实际播放的时序、指标与验收边界 |
| [TTS与表情](TTS与表情.md) | seq 保序、audio↔cue 绑定、播放循环、音乐互斥、Avatar Cue |
| [Live2d渲染](Live2d渲染.md) | 统一角色状态、口型/表情/注视/姿态、PIXI 生命周期与 resize |
| [Markdown与会话](Markdown与会话.md) | 流式渲染、代码高亮、会话历史菜单、身份验证与用户分桶持久化 |
| [SSE流式与心跳机制](SSE流式与心跳机制.md) | 事件协议、成功/错误终态、手动重试、请求取消、心跳与分层排查 |

## 模块职责

看板娘负责：用户与 AI 的多轮对话、流式回复渲染、TTS 语音播报与口型同步、Live2d 模型表情动作驱动、会话历史管理。管理员写作助手与看板娘聊天分开：写作结果只进入预览，采纳后修改编辑器草稿，契约见[后台管理](../后台管理/README.md#写作助手)。前端在 `Web/`，后端 AI 服务在 `LiuTech-AI/`（聊天/SSE/TTS 合成）。

`MainLayout` 异步加载 `Live2d` 和 `AiChat`。聊天框的外部尺寸与定位由宿主 `.ai-box > .ai-chat` 管理，避免子组件后加载的 `.chat-box` 默认布局覆盖定位；聊天框内部样式仍归 `AiChat` 所有。

## 文件地图

### 状态与编排

| 文件 | 职责 |
| --- | --- |
| [`Web/src/stores/chat.ts`](../../../../Web/src/stores/chat.ts) | 状态中枢：用户身份分桶、消息、会话、TTS 队列、显示状态、发送与取消、旧响应隔离 |
| [`Web/src/stores/user.ts`](../../../../Web/src/stores/user.ts) | 主后端确认当前 token 的身份；`authenticatedUserId` 不持久化，旧 token 的返回不能恢复新会话 |
| [`Web/src/layouts/MainLayout.vue`](../../../../Web/src/layouts/MainLayout.vue) | 布局宿主：挂载 Live2d + AiChat，桥接模型加载状态、引导步骤、TTS 与音乐事件 |
| [`Web/src/composables/useTtsPlayer.ts`](../../../../Web/src/composables/useTtsPlayer.ts) | TTS 播放器：消费音频队列、驱动口型、音乐互斥、桥接 chatStore 与模型就绪状态 |
| [`Web/src/components/MusicCapsule.vue`](../../../../Web/src/components/MusicCapsule.vue)、[`useAudioLipSync.ts`](../../../../Web/src/composables/useAudioLipSync.ts) | 完整音轨播放、人声音轨静音分析、播放同步与共享口型分析支路 |
| [`Web/src/composables/useOnboarding.ts`](../../../../Web/src/composables/useOnboarding.ts) | 首次引导状态机与版本化持久化（welcome → spotlight → model-tip → chat-tip → done） |

### TTS 与表情

| 文件 | 职责 |
| --- | --- |
| [`Web/src/composables/avatarController.ts`](../../../../Web/src/composables/avatarController.ts)、[`lipEnvelope.ts`](../../../../Web/src/composables/lipEnvelope.ts) | 角色共用类型、帧内参数混合、状态/注视/温和表情与毫秒口型包络 |
| [`Web/src/composables/chatTts.ts`](../../../../Web/src/composables/chatTts.ts) | TTS 音频队列 + Avatar Cue 队列管理，包装 useSequencedBuffer |
| [`Web/src/composables/useSequencedBuffer.ts`](../../../../Web/src/composables/useSequencedBuffer.ts) | 通用 seq 保序缓冲区，解决 SSE 事件乱序到达 |

### 组件

| 文件 | 职责 |
| --- | --- |
| [`Web/src/components/Live2d.vue`](../../../../Web/src/components/Live2d.vue) | PIXI 模型渲染、加载占位与失败重试、ready/error 事件、口型同步、表情/动作驱动、resize |
| [`Web/src/components/AiChat.vue`](../../../../Web/src/components/AiChat.vue) | 聊天框主体，组合 Header/Body/Input，用 chatStore 显示状态 |
| [`Web/src/components/AiChatHeader.vue`](../../../../Web/src/components/AiChatHeader.vue) | 头部按钮群（模式/TTS/历史/模型/清空/展开/关闭） |
| [`Web/src/components/AiChatBody.vue`](../../../../Web/src/components/AiChatBody.vue) | 消息列表、Markdown 渲染、文章推荐卡片 |
| [`Web/src/components/AiChatInput.vue`](../../../../Web/src/components/AiChatInput.vue) | 输入框与语音输入；下一步建议已取消，不额外请求模型 |
| [`Web/src/components/MarkdownRenderer.vue`](../../../../Web/src/components/MarkdownRenderer.vue) | Markdown 流式渲染、代码高亮、DOMPurify 净化 |
| [`Web/src/components/OnboardingGuide.vue`](../../../../Web/src/components/OnboardingGuide.vue) | 三步首次引导：AI 入口、Live2d 就绪、聊天输入区 |

### 会话与语音

| 文件 | 职责 |
| --- | --- |
| [`Web/src/composables/useConversationManager.ts`](../../../../Web/src/composables/useConversationManager.ts) | 会话列表加载/删除/重命名、侧边栏开关 |
| [`Web/src/composables/useVoiceRecognition.ts`](../../../../Web/src/composables/useVoiceRecognition.ts) | Web Speech API 语音输入、轮流免提与识别生命周期 |

### 服务层

| 文件 | 职责 |
| --- | --- |
| [`Web/src/services/aiStream.ts`](../../../../Web/src/services/aiStream.ts) | SSE 流式聊天，fetch + 断流提示与取消请求 |
| [`Web/src/services/conversation.ts`](../../../../Web/src/services/conversation.ts) | 会话 CRUD API |
| [`Web/src/services/aiRuntime.ts`](../../../../Web/src/services/aiRuntime.ts) | 默认模型与 TTS 配置/验证状态，前端无模型名称兜底 |
| [`Web/src/services/writingReview.ts`](../../../../Web/src/services/writingReview.ts) | 写作结果暂存、完整成功标记、草稿冲突检查与单次采纳；Admin 同名镜像 |

## 数据流概览

```
用户输入
  └─ AiChatInput ─> AiChat ─> chatStore.sendMessage
                                    ├─ 确认当前身份并恢复对应用户分桶
                                    ├─ 捕获身份代次，过滤旧响应
                                    │
                                    ▼
                        AiStream.streamChat (SSE POST)
                                    │
              ┌─────────────────────┼─────────────────────┐
              ▼                     ▼                     ▼
        onChunk(data)        onEvent              onComplete
        追加流式消息          事件分发              完成流式
                          ┌──────┴──────┐
                          ▼             ▼
                    avatar-cue       audio
                    入 Cue 队列      入 TTS 队列
                          │             │
                          ▼             ▼
              useTtsPlayer watch    useTtsPlayer watch
              avatarCuePendingCount  ttsPendingCount
                          │             │
                          ▼             ▼
              applyNextAvatarCues   playNextTts
              ─> 控制器表情目标     ─> 分析器口型目标
                          └──────┬──────┘
                                 ▼
                   beforeModelUpdate 统一参数混合
```

**显示状态**（showModel/showChat/isExpanded）集中在 chatStore，MainLayout 和 AiChat 直接读写，不再经 props/emit 中转。

## 语音对话入口

输入区提供手动语音输入和“免提对话”。点击麦克风会停止旧回复及朗读；免提在最终识别结束后自动发送，整轮回复和实际音频播放都结束后再开麦。具体状态、停止条件和兼容边界见 [TTS与表情](TTS与表情.md#语音输入与轮流免提)。

## 音乐播放与素材生命周期

音乐保留两条时间轴对齐的音轨：`fullAudioUrl` 是包含伴奏与人声的完整成品，负责可听输出；`vocalUrl` 是分离人声，仅驱动 Live2D 口型，不叠加播放声音。纯伴奏不等同于完整音轨；仅靠管理页标签不能判断已有文件实际包含什么，需要试听核验素材。

`MusicCapsule` 创建两条独立音频，人声先经 `prepareAnalysisOnlyAudio` 标记；Web Audio 接入后通过零增益输出支路静音，保留原始振幅供分析，无 Web Audio 时维持原生静音。播放进度以完整音轨为准，人声偏移超过 0.08 秒时同步。TTS 与音乐共用口型分析入口，分析支路释放不切断完整音轨的可听输出。

[MusicService](../../../../LiuTech/src/main/java/chat/liuxin/liutech/service/MusicService.java)使用现有 `FileStorage` 保存素材；编辑/删除先锁音乐行，字段级更新避免排序或旧元数据覆写音轨。替换的旧音轨在数据库提交后由 `StorageFileCleanup` 清理，回滚补偿删除本次新存音轨；单轨替换保留另一轨仍引用的同路径文件。封面使用现有图片引用计数。提交结果未知时保留新文件，提交后清理属于当前进程回调，不能视为持久清理队列。管理员编辑契约与试听生命周期见[后台管理](../后台管理/README.md#音乐素材与试听)。

排序在服务端锁定全部未删除歌曲，并校验提交 ID 集合与完整歌单一致，再仅更新排序列；筛选子集、过期列表或重复 ID 均拒绝。音乐没有回收站，单条和批量删除调用 [MusicMapper.deletePermanently](../../../../LiuTech/src/main/java/chat/liuxin/liutech/mapper/MusicMapper.java) 的显式物理 SQL，不通过可能受全局逻辑删除配置影响的 `deleteById`；数据库删除与文件提交后清理保持同一语义。

## 陷阱与约束

- **流式 Markdown 渲染不要用 rAF 节流**：会"一顿一顿"，保持 computed 同步渲染。性能优化从减少单次解析耗时入手
- **Live2d 隐藏时必须停 ticker**：`visible` prop 控制，否则 PIXI 60fps 空转
- **引导第二步必须消费 Live2d 的真实加载状态**：不能用固定延时假定模型已经可交互
- **chatStore 包装 chatTts 是接口适配**，不是假拆分，不要删除
- **ttsCancelCounter 是合理的响应式桥接**，不要改成回调 hook
- **TTS 与音乐共用 lipSync 单实例**：TTS 优先，恢复音乐前校验用户操作版本

- 私有会话恢复必须经当前 token 的真实用户 ID 确认；不能用持久化 `userInfo` 或 token 是否存在直接选历史，见[Markdown与会话](Markdown与会话.md#身份与持久化)。
- 写作 `field-update` 只生成待采纳建议，不能作为即时覆盖编辑器的信号，见[后台写作助手](../后台管理/README.md#写作助手)。
