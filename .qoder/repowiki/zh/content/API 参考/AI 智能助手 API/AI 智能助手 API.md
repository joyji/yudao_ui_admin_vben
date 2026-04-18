# AI 智能助手 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts](file://apps/web-antd/src/api/ai/knowledge/document/index.ts)
- [apps/web-antd/src/api/ai/music/index.ts](file://apps/web-antd/src/api/ai/music/index.ts)
- [apps/web-antd/src/api/ai/workflow/index.ts](file://apps/web-antd/src/api/ai/workflow/index.ts)
- [apps/web-antd/src/api/ai/write/index.ts](file://apps/web-antd/src/api/ai/write/index.ts)
- [apps/web-antd/src/api/ai/mindmap/index.ts](file://apps/web-antd/src/api/ai/mindmap/index.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与并发特性](#性能与并发特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：接口清单与示例](#附录接口清单与示例)

## 简介
本文件为“AI 智能助手模块”的完整 API 文档，覆盖聊天机器人、图像生成、知识库管理、音乐生成、工作流与写作、思维导图等能力。文档面向开发者，提供各接口的请求参数、响应结构、错误处理与典型使用场景，帮助快速集成。

## 项目结构
AI 能力在前端以模块化 API 文件组织，按功能域划分：
- 聊天：对话管理、消息收发（含流式）
- 图像：绘图、MJ 专属操作
- 知识库：文档增删改查、状态变更
- 音乐：音乐生成记录的分页、更新、删除
- 工作流：流程定义的增删改查与测试
- 写作：文本生成流式输出
- 思维导图：内容生成流式输出

```mermaid
graph TB
subgraph "AI 模块"
CHAT_CONVERSATION["聊天对话 API<br/>conversation/index.ts"]
CHAT_MESSAGE["聊天消息 API<br/>message/index.ts"]
IMAGE["图像 API<br/>image/index.ts"]
KNOWLEDGE["知识库文档 API<br/>knowledge/document/index.ts"]
MUSIC["音乐 API<br/>music/index.ts"]
WORKFLOW["工作流 API<br/>workflow/index.ts"]
WRITE["写作 API<br/>write/index.ts"]
MINDMAP["思维导图 API<br/>mindmap/index.ts"]
end
CHAT_MESSAGE --> CHAT_CONVERSATION
IMAGE --> CHAT_MESSAGE
KNOWLEDGE --> CHAT_MESSAGE
WRITE --> CHAT_MESSAGE
MINDMAP --> CHAT_MESSAGE
```

图表来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-antd/src/api/ai/image/index.ts:1-116](file://apps/web-antd/src/api/ai/image/index.ts#L1-L116)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/music/index.ts:1-45](file://apps/web-antd/src/api/ai/music/index.ts#L1-L45)
- [apps/web-antd/src/api/ai/workflow/index.ts:1-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/write/index.ts:1-80](file://apps/web-antd/src/api/ai/write/index.ts#L1-L80)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L65)

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:1-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L1-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:1-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L1-L116)
- [apps/web-antd/src/api/ai/image/index.ts:1-116](file://apps/web-antd/src/api/ai/image/index.ts#L1-L116)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/music/index.ts:1-45](file://apps/web-antd/src/api/ai/music/index.ts#L1-L45)
- [apps/web-antd/src/api/ai/workflow/index.ts:1-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L1-L50)
- [apps/web-antd/src/api/ai/write/index.ts:1-80](file://apps/web-antd/src/api/ai/write/index.ts#L1-L80)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L65)

## 核心组件
- 聊天对话管理：创建、更新、删除、查询列表与分页
- 聊天消息管理：历史查询、消息发送（支持 SSE 流式）、删除
- 图像生成：通用绘图、MJ 专属 imagine 与 action
- 知识库文档：分页、详情、新增（单个/批量）、修改、启停、删除
- 音乐：分页、更新、删除
- 工作流：分页、详情、新增、修改、删除、测试
- 写作：流式生成、分页、删除
- 思维导图：流式生成、分页、删除

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-antd/src/api/ai/image/index.ts:57-116](file://apps/web-antd/src/api/ai/image/index.ts#L57-L116)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)
- [apps/web-antd/src/api/ai/music/index.ts:29-45](file://apps/web-antd/src/api/ai/music/index.ts#L29-L45)
- [apps/web-antd/src/api/ai/workflow/index.ts:18-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L18-L50)
- [apps/web-antd/src/api/ai/write/index.ts:39-80](file://apps/web-antd/src/api/ai/write/index.ts#L39-L80)
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L65)

## 架构总览
以下序列图展示“发送消息并接收流式响应”的典型调用链路，体现前端通过 SSE 连接后端服务，结合鉴权与可选上下文/联网搜索开关。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "聊天消息 API"
participant AUTH as "鉴权存储"
participant SVC as "AI 服务"
FE->>AUTH : "读取访问令牌"
FE->>API : "POST /ai/chat/message/send-stream<br/>携带 conversationId/content/useContext/useSearch"
API->>SVC : "转发请求带 Authorization"
SVC-->>API : "SSE 流式数据片段"
API-->>FE : "onmessage 回调推送片段"
SVC-->>API : "结束或错误"
API-->>FE : "onclose/onerror 回调"
```

图表来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)

章节来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)

## 详细组件分析

### 聊天对话管理（conversation）
- 功能要点
  - 获取单个对话、创建、更新、删除
  - 支持“仅保留未置顶”批量清理
  - 列表与分页查询
  - 管理员删除接口
- 关键接口
  - GET /ai/chat/conversation/get-my
  - POST /ai/chat/conversation/create-my
  - PUT /ai/chat/conversation/update-my
  - DELETE /ai/chat/conversation/delete-my
  - DELETE /ai/chat/conversation/delete-by-unpinned
  - GET /ai/chat/conversation/my-list
  - GET /ai/chat/conversation/page
  - DELETE /ai/chat/conversation/delete-by-admin

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)

### 聊天消息管理（message）
- 功能要点
  - 基于会话的历史消息查询
  - 发送消息（SSE 流式）：支持上下文检索与联网搜索开关
  - 删除单条消息、按会话批量删除
  - 管理员删除
- 关键接口
  - GET /ai/chat/message/list-by-conversation-id
  - POST /ai/chat/message/send-stream（SSE）
  - DELETE /ai/chat/message/delete
  - DELETE /ai/chat/message/delete-by-conversation-id
  - GET /ai/chat/message/page
  - DELETE /ai/chat/message/delete-by-admin

```mermaid
flowchart TD
Start(["开始：准备发送消息"]) --> BuildBody["构建请求体<br/>conversationId/content/useContext/useSearch/attachmentUrls"]
BuildBody --> Send["POST /ai/chat/message/send-stream"]
Send --> OnMsg{"收到片段？"}
OnMsg --> |是| Handle["onmessage 处理片段"]
OnMsg --> |否| CheckEnd{"结束/错误？"}
CheckEnd --> |结束| Close["onclose 清理资源"]
CheckEnd --> |错误| Error["onerror 处理错误"]
Handle --> OnMsg
Close --> End(["结束"])
Error --> End
```

图表来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:58-90](file://apps/web-antd/src/api/ai/chat/message/index.ts#L58-L90)

章节来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)

### 图像生成（image）
- 功能要点
  - 我的绘图分页、详情、批量查询
  - 生成图片（通用）
  - 删除我的绘图
  - Midjourney 专属：imagine 与 action
  - 管理视角：分页、更新公开状态、删除
- 关键接口
  - GET /ai/image/my-page
  - GET /ai/image/get-my
  - GET /ai/image/my-list-by-ids
  - POST /ai/image/draw
  - DELETE /ai/image/delete-my
  - POST /ai/image/midjourney/imagine
  - POST /ai/image/midjourney/action
  - GET /ai/image/page
  - PUT /ai/image/update
  - DELETE /ai/image/delete

章节来源
- [apps/web-antd/src/api/ai/image/index.ts:57-116](file://apps/web-antd/src/api/ai/image/index.ts#L57-L116)

### 知识库文档（knowledge/document）
- 功能要点
  - 分页、详情
  - 新增（单个/批量）、修改、启停、删除
- 关键接口
  - GET /ai/knowledge/document/page
  - GET /ai/knowledge/document/get
  - POST /ai/knowledge/document/create
  - POST /ai/knowledge/document/create-list
  - PUT /ai/knowledge/document/update
  - PUT /ai/knowledge/document/update-status
  - DELETE /ai/knowledge/document/delete

章节来源
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)

### 音乐生成（music）
- 功能要点
  - 分页、更新、删除
- 关键接口
  - GET /ai/music/page
  - PUT /ai/music/update
  - DELETE /ai/music/delete

章节来源
- [apps/web-antd/src/api/ai/music/index.ts:29-45](file://apps/web-antd/src/api/ai/music/index.ts#L29-L45)

### 工作流（workflow）
- 功能要点
  - 分页、详情、新增、修改、删除、测试
- 关键接口
  - GET /ai/workflow/page
  - GET /ai/workflow/get
  - POST /ai/workflow/create
  - PUT /ai/workflow/update
  - DELETE /ai/workflow/delete
  - POST /ai/workflow/test

章节来源
- [apps/web-antd/src/api/ai/workflow/index.ts:18-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L18-L50)

### 写作（write）
- 功能要点
  - 流式生成写作内容（撰写/回复）
  - 分页、删除
- 关键接口
  - POST /ai/write/generate-stream（SSE）
  - GET /ai/write/page
  - DELETE /ai/write/delete

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "写作 API"
participant AUTH as "鉴权存储"
participant SVC as "AI 写作服务"
FE->>AUTH : "读取访问令牌"
FE->>API : "POST /ai/write/generate-stream<br/>携带 type/prompt/originalContent/length/format/tone/language"
API->>SVC : "转发请求带 Authorization"
SVC-->>API : "SSE 流式数据片段"
API-->>FE : "onmessage 回调推送片段"
SVC-->>API : "结束或错误"
API-->>FE : "onclose/onerror 回调"
```

图表来源
- [apps/web-antd/src/api/ai/write/index.ts:39-67](file://apps/web-antd/src/api/ai/write/index.ts#L39-L67)

章节来源
- [apps/web-antd/src/api/ai/write/index.ts:39-80](file://apps/web-antd/src/api/ai/write/index.ts#L39-L80)

### 思维导图（mindmap）
- 功能要点
  - 流式生成思维导图内容
  - 分页、删除
- 关键接口
  - POST /ai/mind-map/generate-stream（SSE）
  - GET /ai/mind-map/page
  - DELETE /ai/mind-map/delete

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L65)

## 依赖关系分析
- 统一请求客户端
  - 所有模块均通过统一的 requestClient 发起 HTTP 请求，便于集中配置与拦截。
- SSE 依赖
  - 聊天消息、写作、思维导图均使用 fetchEventSource 实现服务端事件流，需注意中断控制与错误回调。
- 鉴权
  - SSE 请求头中携带 Bearer 令牌，令牌来自全局访问存储；确保登录态有效。
- 参数与分页
  - 分页接口统一使用 PageParam/PageResult 类型，便于前后端一致的分页交互。

```mermaid
graph LR
REQ["requestClient<br/>统一请求"] --> CHAT["聊天消息 API"]
REQ --> IMG["图像 API"]
REQ --> KGD["知识库文档 API"]
REQ --> MUS["音乐 API"]
REQ --> WFL["工作流 API"]
REQ --> WR["写作 API"]
REQ --> MM["思维导图 API"]
SSE["fetchEventSource<br/>SSE 客户端"] --> CHAT
SSE --> WR
SSE --> MM
```

图表来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:7-10](file://apps/web-antd/src/api/ai/chat/message/index.ts#L7-L10)
- [apps/web-antd/src/api/ai/write/index.ts:4-11](file://apps/web-antd/src/api/ai/write/index.ts#L4-L11)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-8](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L8)

章节来源
- [apps/web-antd/src/api/ai/chat/message/index.ts:7-10](file://apps/web-antd/src/api/ai/chat/message/index.ts#L7-L10)
- [apps/web-antd/src/api/ai/write/index.ts:4-11](file://apps/web-antd/src/api/ai/write/index.ts#L4-L11)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-8](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L8)

## 性能与并发特性
- 流式传输
  - SSE 适合长连接、低延迟的增量输出，建议在 UI 中按片段拼接，避免一次性渲染大文本。
- 并发与中断
  - 使用 AbortController 控制流式请求的取消，防止用户切换会话或离开页面导致资源泄漏。
- 分页与缓存
  - 分页接口应结合本地缓存策略，减少重复请求；对高频查询可考虑去抖/节流。
- 资源释放
  - 在组件卸载或会话切换时，及时关闭 SSE 连接并清理定时器/订阅。

## 故障排查指南
- 401 未授权
  - 检查鉴权存储中的访问令牌是否为空或过期；SSE 请求头必须包含 Authorization。
- 403 禁止访问
  - 确认用户权限与管理员操作接口的调用范围。
- SSE 连接异常
  - 确保网络稳定、跨域配置正确；检查 onerror/onclose 回调逻辑，必要时重试。
- 参数校验失败
  - 对照各接口的请求体字段与分页参数，确保必填项与类型匹配。
- 资源泄漏
  - 确保每次发起新流式请求前，先中断上一次的请求；在组件销毁时统一清理。

## 结论
本模块以清晰的领域划分与统一的请求/流式协议，提供了从对话、图像、知识库到工作流与写作的全栈 AI 能力接口。建议在业务层封装统一的调用与状态管理，配合 SSE 的中断控制与鉴权头注入，实现稳定高效的智能助手集成体验。

## 附录：接口清单与示例

- 聊天对话
  - GET /ai/chat/conversation/get-my
  - POST /ai/chat/conversation/create-my
  - PUT /ai/chat/conversation/update-my
  - DELETE /ai/chat/conversation/delete-my
  - DELETE /ai/chat/conversation/delete-by-unpinned
  - GET /ai/chat/conversation/my-list
  - GET /ai/chat/conversation/page
  - DELETE /ai/chat/conversation/delete-by-admin

- 聊天消息
  - GET /ai/chat/message/list-by-conversation-id
  - POST /ai/chat/message/send-stream（SSE）
  - DELETE /ai/chat/message/delete
  - DELETE /ai/chat/message/delete-by-conversation-id
  - GET /ai/chat/message/page
  - DELETE /ai/chat/message/delete-by-admin

- 图像
  - GET /ai/image/my-page
  - GET /ai/image/get-my
  - GET /ai/image/my-list-by-ids
  - POST /ai/image/draw
  - DELETE /ai/image/delete-my
  - POST /ai/image/midjourney/imagine
  - POST /ai/image/midjourney/action
  - GET /ai/image/page
  - PUT /ai/image/update
  - DELETE /ai/image/delete

- 知识库文档
  - GET /ai/knowledge/document/page
  - GET /ai/knowledge/document/get
  - POST /ai/knowledge/document/create
  - POST /ai/knowledge/document/create-list
  - PUT /ai/knowledge/document/update
  - PUT /ai/knowledge/document/update-status
  - DELETE /ai/knowledge/document/delete

- 音乐
  - GET /ai/music/page
  - PUT /ai/music/update
  - DELETE /ai/music/delete

- 工作流
  - GET /ai/workflow/page
  - GET /ai/workflow/get
  - POST /ai/workflow/create
  - PUT /ai/workflow/update
  - DELETE /ai/workflow/delete
  - POST /ai/workflow/test

- 写作
  - POST /ai/write/generate-stream（SSE）
  - GET /ai/write/page
  - DELETE /ai/write/delete

- 思维导图
  - POST /ai/mind-map/generate-stream（SSE）
  - GET /ai/mind-map/page
  - DELETE /ai/mind-map/delete

章节来源
- [apps/web-antd/src/api/ai/chat/conversation/index.ts:26-75](file://apps/web-antd/src/api/ai/chat/conversation/index.ts#L26-L75)
- [apps/web-antd/src/api/ai/chat/message/index.ts:49-116](file://apps/web-antd/src/api/ai/chat/message/index.ts#L49-L116)
- [apps/web-antd/src/api/ai/image/index.ts:57-116](file://apps/web-antd/src/api/ai/image/index.ts#L57-L116)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)
- [apps/web-antd/src/api/ai/music/index.ts:29-45](file://apps/web-antd/src/api/ai/music/index.ts#L29-L45)
- [apps/web-antd/src/api/ai/workflow/index.ts:18-50](file://apps/web-antd/src/api/ai/workflow/index.ts#L18-L50)
- [apps/web-antd/src/api/ai/write/index.ts:39-80](file://apps/web-antd/src/api/ai/write/index.ts#L39-L80)
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L65)