# 聊天机器人 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/views/ai/chat/index/index.vue](file://apps/web-antd/src/views/ai/chat/index/index.vue)
- [apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts](file://apps/web-ele/src/api/ai/chat/conversation/index.ts)
- [apps/web-ele/src/api/ai/chat/message/index.ts](file://apps/web-ele/src/api/ai/chat/message/index.ts)
- [apps/web-ele/src/views/ai/chat/index/index.vue](file://apps/web-ele/src/views/ai/chat/index/index.vue)
- [apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为聊天机器人 API 的权威技术文档，覆盖对话管理、消息发送、会话历史与清理等核心能力。文档面向前后端开发者，提供接口规范、数据模型、错误码、实时消息流控制与上下文保持的技术细节，并给出可复用的使用示例路径，帮助快速集成智能聊天功能。

## 项目结构
聊天机器人 API 在多套前端框架（web-antd、web-ele 等）中均有实现，核心位于各应用的 ai/chat 子模块中：
- 对话管理：在 conversation 目录下提供对话的创建、更新、删除、分页与列表查询等接口封装。
- 消息管理：在 message 目录下提供消息列表查询、流式发送、删除与分页查询等接口封装。
- 前端视图：在 views/ai/chat/index 下提供对话创建、消息输入、上下文开关、联网搜索开关、停止流式输出等交互逻辑。

```mermaid
graph TB
subgraph "前端应用"
A["web-antd<br/>views/ai/chat/index/index.vue"]
B["web-antd<br/>views/ai/chat/index/modules/conversation/list.vue"]
C["web-antd<br/>api/ai/chat/conversation/index.ts"]
D["web-antd<br/>api/ai/chat/message/index.ts"]
E["web-ele<br/>views/ai/chat/index/index.vue"]
F["web-ele<br/>views/ai/chat/index/modules/conversation/list.vue"]
G["web-ele<br/>api/ai/chat/conversation/index.ts"]
H["web-ele<br/>api/ai/chat/message/index.ts"]
end
A --> C
A --> D
B --> C
E --> G
E --> H
F --> G
```

图表来源
- [apps/web-antd/src/views/ai/chat/index/index.vue:600-677](file://apps/web-antd/src/views/ai/chat/index/index.vue#L600-L677)
- [apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue:117-173](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue#L117-L173)
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-694](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L694)
- [apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue:124-180](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue#L124-L180)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:1-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L1-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:1-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L1-L116)

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-antd/src/views/ai/chat/index/index.vue:600-677](file://apps/web-antd/src/views/ai/chat/index/index.vue#L600-L677)
- [apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue:117-173](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue#L117-L173)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:1-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L1-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:1-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-694](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L694)
- [apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue:124-180](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue#L124-L180)

## 核心组件
- 对话管理 API：提供获取单个对话、创建对话、更新对话、删除对话、按条件分页查询、管理员删除等能力。
- 消息管理 API：提供按对话查询消息列表、发送流式消息（支持上下文与联网搜索）、删除单条消息、批量删除、分页查询、管理员删除等能力。
- 前端交互：提供对话创建、消息输入、上下文保持开关、联网搜索开关、停止流式输出、消息列表渲染与编辑回调等。

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-antd/src/views/ai/chat/index/index.vue:617-670](file://apps/web-antd/src/views/ai/chat/index/index.vue#L617-L670)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:27-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L27-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:49-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-687](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L687)

## 架构总览
聊天机器人前端通过统一的 API 封装访问后端服务，采用事件源（Server-Sent Events）实现流式消息传输，支持上下文与联网搜索增强。

```mermaid
sequenceDiagram
participant U as "用户界面"
participant V as "视图组件<br/>index.vue"
participant M as "消息API<br/>message/index.ts"
participant S as "后端服务"
U->>V : 输入消息并点击发送
V->>M : 调用发送流式消息(含上下文/联网搜索/附件)
M->>S : POST /ai/chat/message/send-stream
S-->>M : SSE 流式返回增量内容
M-->>V : onmessage/onerror/onclose 回调
V-->>U : 实时渲染消息片段
U->>V : 点击停止
V->>M : 取消流式请求
```

图表来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)
- [apps/web-antd/src/views/ai/chat/index/index.vue:645-668](file://apps/web-antd/src/views/ai/chat/index/index.vue#L645-L668)
- [apps/web-ele/src/api/ai/chat/message/index.ts:58-90](file://apps/web-ele/src/api/ai/chat/message/index.ts#L58-L90)
- [apps/web-ele/src/views/ai/chat/index/index.vue:663-686](file://apps/web-ele/src/views/ai/chat/index/index.vue#L663-L686)

## 详细组件分析

### 对话管理 API
- 接口概览
  - 获取单个对话：GET /ai/chat/conversation/get-my
  - 创建对话：POST /ai/chat/conversation/create-my
  - 更新对话：PUT /ai/chat/conversation/update-my
  - 删除对话：DELETE /ai/chat/conversation/delete-my
  - 删除非置顶对话（清空历史）：DELETE /ai/chat/conversation/delete-by-unpinned
  - 我的对话列表：GET /ai/chat/conversation/my-list
  - 对话分页查询：GET /ai/chat/conversation/page
  - 管理员删除对话：DELETE /ai/chat/conversation/delete-by-admin

- 请求参数与响应
  - 公共请求头：Authorization: Bearer <access_token>
  - 数据模型字段（节选）：id、userId、title、pinned、roleId、modelId、model、temperature、maxTokens、maxContexts、createTime、systemMessage、modelName、roleAvatar、modelMaxTokens、modelMaxContexts
  - 响应类型：单个对象或分页结果（PageResult）

- 使用示例路径
  - 创建新对话并选中：[apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue:162-173](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue#L162-L173)
  - 创建新对话并选中（Ele 版本）：[apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue:169-179](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue#L169-L179)

- 错误处理
  - 鉴权失败：401 Unauthorized
  - 权限不足：403 Forbidden
  - 资源不存在：404 Not Found
  - 业务异常：由后端返回具体错误码与信息

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)
- [apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue:162-173](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue#L162-L173)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:27-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L27-L38)
- [apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue:169-179](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue#L169-L179)

### 消息管理 API
- 接口概览
  - 按对话查询消息列表：GET /ai/chat/message/list-by-conversation-id
  - 发送流式消息：POST /ai/chat/message/send-stream
  - 删除单条消息：DELETE /ai/chat/message/delete
  - 删除指定对话的所有消息：DELETE /ai/chat/message/delete-by-conversation-id
  - 消息分页查询：GET /ai/chat/message/page
  - 管理员删除消息：DELETE /ai/chat/message/delete-by-admin

- 流式发送（SSE）
  - 请求体字段：conversationId、content、useContext、useSearch、attachmentUrls
  - 支持取消：通过 AbortController 控制信号
  - 回调事件：onmessage、onerror、onclose

- 数据模型（节选）
  - ChatMessage：id、conversationId、type、userId、roleId、model、modelId、content、reasoningContent、tokens、segmentIds、segments、webSearchPages、attachmentUrls、createTime、roleAvatar、userAvatar
  - WebSearchPage：name、icon、title、url、snippet、summary

- 使用示例路径
  - 发送按钮与停止按钮交互：[apps/web-antd/src/views/ai/chat/index/index.vue:645-668](file://apps/web-antd/src/views/ai/chat/index/index.vue#L645-L668)
  - 发送按钮与停止按钮交互（Ele 版本）：[apps/web-ele/src/views/ai/chat/index/index.vue:663-686](file://apps/web-ele/src/views/ai/chat/index/index.vue#L663-L686)
  - 流式发送实现：[apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)
  - 流式发送实现（Ele 版本）：[apps/web-ele/src/api/ai/chat/message/index.ts:58-90](file://apps/web-ele/src/api/ai/chat/message/index.ts#L58-L90)

- 错误处理
  - 网络中断：onerror 回调触发
  - 流被取消：onclose 回调触发
  - 业务异常：后端返回错误信息，前端根据状态码与提示处理

```mermaid
flowchart TD
Start(["开始发送"]) --> Build["构建请求体<br/>conversationId/content/useContext/useSearch/attachmentUrls"]
Build --> Send["发起 SSE 请求"]
Send --> OnMsg{"收到增量消息?"}
OnMsg --> |是| Append["追加到消息列表"]
OnMsg --> |否| CheckEnd{"连接结束?"}
CheckEnd --> |是| Done["完成"]
CheckEnd --> |否| Send
Append --> Wait["等待下一条"]
Wait --> OnMsg
Send --> Stop{"用户点击停止?"}
Stop --> |是| Cancel["取消请求"]
Cancel --> Close["触发 onclose"]
Close --> Done
Send --> Error{"发生错误?"}
Error --> |是| Handle["触发 onerror 并提示"]
Handle --> Done
```

图表来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)
- [apps/web-antd/src/views/ai/chat/index/index.vue:645-668](file://apps/web-antd/src/views/ai/chat/index/index.vue#L645-L668)
- [apps/web-ele/src/api/ai/chat/message/index.ts:58-90](file://apps/web-ele/src/api/ai/chat/message/index.ts#L58-L90)
- [apps/web-ele/src/views/ai/chat/index/index.vue:663-686](file://apps/web-ele/src/views/ai/chat/index/index.vue#L663-L686)

章节来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-antd/src/views/ai/chat/index/index.vue:617-670](file://apps/web-antd/src/views/ai/chat/index/index.vue#L617-L670)
- [apps/web-ele/src/api/ai/chat/message/index.ts:49-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-687](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L687)

### 前端交互与上下文保持
- 对话创建
  - 调用创建对话接口，刷新对话列表并选中新建对话。
- 上下文保持
  - 通过开关控制是否携带历史上下文参与推理。
- 联网搜索
  - 通过开关控制是否启用联网搜索增强回答。
- 附件上传
  - 支持上传附件 URL 列表随消息一并发送。
- 停止流式输出
  - 通过 AbortController 中断 SSE 连接。

章节来源
- [apps/web-antd/src/views/ai/chat/index/index.vue:617-670](file://apps/web-antd/src/views/ai/chat/index/index.vue#L617-L670)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-687](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L687)
- [apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue:162-173](file://apps/web-antd/src/views/ai/chat/index/modules/conversation/list.vue#L162-L173)
- [apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue:169-179](file://apps/web-ele/src/views/ai/chat/index/modules/conversation/list.vue#L169-L179)

## 依赖关系分析
- 前端视图依赖 API 封装，API 封装依赖统一请求客户端与鉴权存储。
- 消息流式发送依赖事件源库与访问令牌。
- 对话列表依赖对话 API 与时间分组逻辑。

```mermaid
graph LR
V["视图组件 index.vue"] --> AC["对话API 封装"]
V --> AM["消息API 封装"]
AM --> ES["事件源(fetchEventSource)"]
AM --> AS["访问令牌(useAccessStore)"]
AC --> RC["请求客户端(requestClient)"]
AM --> RC
```

图表来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-antd/src/views/ai/chat/index/index.vue:617-670](file://apps/web-antd/src/views/ai/chat/index/index.vue#L617-L670)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:1-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L1-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:1-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-ele/src/views/ai/chat/index/index.vue:661-687](file://apps/web-ele/src/views/ai/chat/index/index.vue#L661-L687)

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:1-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L1-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:1-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L1-L116)

## 性能考量
- 流式传输：优先使用 SSE 逐步渲染，避免一次性加载大文本。
- 上下文长度控制：合理设置 maxContexts 与 maxTokens，平衡质量与延迟。
- 附件上传：建议限制数量与大小，必要时预压缩或分片上传。
- 请求去抖：输入框防抖与组合输入结束再提交，减少无效请求。
- 缓存策略：对常用对话与消息列表做本地缓存，提升切换体验。

## 故障排查指南
- 401 未授权
  - 检查访问令牌是否过期或缺失；确保请求头 Authorization 正确。
- 403 权限不足
  - 管理员操作需具备相应权限；普通用户尝试管理员接口会失败。
- 404 资源不存在
  - 对话或消息 ID 无效；请先确认对话存在且未被删除。
- 网络中断或超时
  - 检查网络状态与后端可用性；SSE 断开时触发 onerror/onclose。
- 流式输出卡顿
  - 检查 maxContexts 与 useSearch 开关；适当降低上下文长度或关闭联网搜索。

章节来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)
- [apps/web-ele/src/api/ai/chat/message/index.ts:58-90](file://apps/web-ele/src/api/ai/chat/message/index.ts#L58-L90)

## 结论
本文档提供了聊天机器人 API 的完整接口规范与实现要点，涵盖对话管理、消息发送、历史查询与清理等关键能力。通过统一的 API 封装与事件源流式传输，结合上下文与联网搜索增强，能够满足大多数智能聊天场景的需求。建议在生产环境中关注鉴权、上下文长度与网络稳定性，并结合前端交互优化用户体验。

## 附录

### API 接口一览（按模块）
- 对话管理
  - GET /ai/chat/conversation/get-my
  - POST /ai/chat/conversation/create-my
  - PUT /ai/chat/conversation/update-my
  - DELETE /ai/chat/conversation/delete-my
  - DELETE /ai/chat/conversation/delete-by-unpinned
  - GET /ai/chat/conversation/my-list
  - GET /ai/chat/conversation/page
  - DELETE /ai/chat/conversation/delete-by-admin

- 消息管理
  - GET /ai/chat/message/list-by-conversation-id
  - POST /ai/chat/message/send-stream
  - DELETE /ai/chat/message/delete
  - DELETE /ai/chat/message/delete-by-conversation-id
  - GET /ai/chat/message/page
  - DELETE /ai/chat/message/delete-by-admin

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-ele/src/api/ai/chat/conversation/index.ts:27-38](file://apps/web-ele/src/api/ai/chat/conversation/index.ts#L27-L38)
- [apps/web-ele/src/api/ai/chat/message/index.ts:49-116](file://apps/web-ele/src/api/ai/chat/message/index.ts#L49-L116)