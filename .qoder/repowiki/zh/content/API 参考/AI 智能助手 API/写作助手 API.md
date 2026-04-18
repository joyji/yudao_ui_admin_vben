# 写作助手 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/write/index.ts](file://apps/web-antd/src/api/ai/write/index.ts)
- [apps/web-ele/src/api/ai/write/index.ts](file://apps/web-ele/src/api/ai/write/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/views/ai/write/index/modules/left.vue](file://apps/web-antd/src/views/ai/write/index/modules/left.vue)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“写作助手 API”的完整技术文档，聚焦于文本生成、内容编辑与格式转换等能力的接口规范，覆盖智能写作、内容润色、风格转换、多语言翻译等场景。文档同时提供写作模板、参数配置、批量处理等高级功能的使用指南，并总结质量控制、风格一致性与性能优化策略，帮助开发者快速集成智能写作能力。

## 项目结构
写作助手 API 的前端实现位于多个 Web 应用中，核心接口集中在 AI 写作模块；统一的网络层封装在请求客户端中，鉴权与租户相关逻辑在核心模块中定义。下图展示了与写作助手 API 直接相关的模块关系：

```mermaid
graph TB
subgraph "前端应用"
A["apps/web-antd/src/api/ai/write/index.ts"]
B["apps/web-ele/src/api/ai/write/index.ts"]
C["apps/web-antd/src/api/request.ts"]
D["apps/web-antd/src/api/core/auth.ts"]
E["apps/web-antd/src/views/ai/write/index/modules/left.vue"]
end
A --> C
B --> C
D --> C
E --> A
E --> D
```

图表来源
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-ele/src/api/ai/write/index.ts:39-79](file://apps/web-ele/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)

章节来源
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-ele/src/api/ai/write/index.ts:39-79](file://apps/web-ele/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)

## 核心组件
- 写作流式生成接口：提供基于 SSE 的流式文本生成能力，支持中断、消息回调与错误处理。
- 写作记录分页查询与删除：支持历史记录的分页检索与单条删除。
- 请求客户端与拦截器：统一封装请求头、鉴权、加密、响应解密与错误处理。
- 鉴权与租户：提供登录、刷新 Token、登出、租户选择等能力，贯穿请求头注入。

章节来源
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-ele/src/api/ai/write/index.ts:39-79](file://apps/web-ele/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:27-186](file://apps/web-antd/src/api/request.ts#L27-L186)
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)

## 架构总览
下图展示从页面到后端服务的典型调用链路，包括鉴权、请求头注入、流式事件源以及错误处理：

```mermaid
sequenceDiagram
participant V as "页面视图<br/>left.vue"
participant W as "写作API<br/>write/index.ts"
participant R as "请求客户端<br/>request.ts"
participant S as "后端服务<br/>/ai/write/*"
V->>W : 触发生成(携带参数)
W->>R : 发起POST请求(含Authorization)
R->>S : 发送HTTP请求(带租户/语言/加密头)
S-->>R : 返回SSE事件流
R-->>W : onmessage/onerror/onclose回调
W-->>V : 更新UI(渲染结果/错误提示)
```

图表来源
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:74-186](file://apps/web-antd/src/api/request.ts#L74-L186)

## 详细组件分析

### 写作流式生成接口
- 接口名称：写入流式生成
- 方法与路径：POST /ai/write/generate-stream
- 功能描述：以流式方式返回生成内容，支持中断、消息回调与错误处理。
- 请求参数（对象属性）：
  - data：生成参数对象（见“参数配置”）
  - ctrl：AbortController 实例，用于中断请求
  - onMessage：SSE 消息回调
  - onError：错误回调
  - onClose：连接关闭回调
- 响应：SSE 事件流，逐段推送生成片段
- 安全与鉴权：自动附加 Authorization: Bearer <access_token>，并按需添加租户与语言头
- 错误处理：onerror 回调中处理异常；网络层统一错误提示

```mermaid
sequenceDiagram
participant UI as "页面"
participant API as "writeStream()"
participant NET as "fetchEventSource"
participant SVC as "后端流式接口"
UI->>API : 调用 writeStream({data, ctrl, onMessage, onError})
API->>NET : 发起SSE订阅(附带Authorization)
NET->>SVC : 建立连接并发送请求体
SVC-->>NET : 分片推送SSE事件
NET-->>API : onmessage/onerror/onclose
API-->>UI : 渲染片段/错误提示
```

图表来源
- [apps/web-antd/src/api/ai/write/index.ts:39-67](file://apps/web-antd/src/api/ai/write/index.ts#L39-L67)
- [apps/web-ele/src/api/ai/write/index.ts:39-67](file://apps/web-ele/src/api/ai/write/index.ts#L39-L67)

章节来源
- [apps/web-antd/src/api/ai/write/index.ts:39-67](file://apps/web-antd/src/api/ai/write/index.ts#L39-L67)
- [apps/web-ele/src/api/ai/write/index.ts:39-67](file://apps/web-ele/src/api/ai/write/index.ts#L39-L67)

### 写作记录管理接口
- 获取写作记录分页
  - 方法与路径：GET /ai/write/page
  - 参数：分页查询参数对象
  - 返回：分页结果对象
- 删除写作记录
  - 方法与路径：DELETE /ai/write/delete
  - 参数：id（数字）

```mermaid
flowchart TD
Start(["开始"]) --> GetPage["调用分页接口<br/>GET /ai/write/page"]
GetPage --> PageOK{"请求成功？"}
PageOK -- 否 --> ShowErr["显示错误提示"]
PageOK -- 是 --> RenderList["渲染分页列表"]
RenderList --> Delete["调用删除接口<br/>DELETE /ai/write/delete?id=..."]
Delete --> DelOK{"删除成功？"}
DelOK -- 否 --> ShowErr
DelOK -- 是 --> Refresh["刷新列表"]
ShowErr --> End(["结束"])
Refresh --> End
```

图表来源
- [apps/web-antd/src/api/ai/write/index.ts:69-79](file://apps/web-antd/src/api/ai/write/index.ts#L69-L79)

章节来源
- [apps/web-antd/src/api/ai/write/index.ts:69-79](file://apps/web-antd/src/api/ai/write/index.ts#L69-L79)

### 请求客户端与拦截器
- 请求头注入
  - Authorization: Bearer <access_token>
  - Accept-Language: 当前语言偏好
  - tenant-id / visit-tenant-id: 租户相关头（启用租户时）
  - 缓存控制：GET 请求添加 no-cache 头
  - 加密头：当请求头标记 isEncrypt 时，对请求体进行加密并在响应头中识别并解密
- 响应处理
  - 默认响应格式化：以 code/data 字段映射业务状态
  - 认证拦截：Token 过期时尝试刷新或重新认证
  - 错误提示：兜底错误消息提示，避免重复提示 401

```mermaid
flowchart TD
Req["发起请求"] --> AddHeaders["注入鉴权/语言/租户/缓存头"]
AddHeaders --> EncryptCheck{"是否加密请求？"}
EncryptCheck -- 是 --> Encrypt["加密请求体并设置加密头"]
EncryptCheck -- 否 --> Send["发送HTTP请求"]
Encrypt --> Send
Send --> Resp["接收响应"]
Resp --> DecryptCheck{"是否加密响应？"}
DecryptCheck -- 是 --> Decrypt["解密响应体"]
DecryptCheck -- 否 --> Format["格式化响应"]
Decrypt --> Format
Format --> AuthCheck["认证拦截(过期/刷新)"]
AuthCheck --> ErrorTip["错误提示(兜底)"]
ErrorTip --> Done["完成"]
```

图表来源
- [apps/web-antd/src/api/request.ts:74-186](file://apps/web-antd/src/api/request.ts#L74-L186)

章节来源
- [apps/web-antd/src/api/request.ts:27-186](file://apps/web-antd/src/api/request.ts#L27-L186)

### 鉴权与租户
- 登录：返回 accessToken、refreshToken、用户信息与过期时间
- 刷新 Token：使用 refreshToken 获取新的 accessToken
- 登出：携带 Authorization 头调用登出接口
- 权限信息：获取当前权限信息（Mock 数据）
- 租户：获取租户列表、按网站获取租户信息
- 验证码：获取与校验验证码；短信验证码登录与注册、重置密码

```mermaid
sequenceDiagram
participant U as "用户"
participant A as "鉴权API"
participant RC as "请求客户端"
U->>A : 登录(用户名/密码/验证码)
A-->>U : 返回{accessToken, refreshToken,...}
U->>RC : 后续请求(自动附加Authorization)
RC->>A : 刷新Token(过期时)
A-->>RC : 返回新accessToken
```

图表来源
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
- [apps/web-antd/src/api/request.ts:54-68](file://apps/web-antd/src/api/request.ts#L54-L68)

章节来源
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/request.ts:54-68](file://apps/web-antd/src/api/request.ts#L54-L68)

## 依赖关系分析
- 写作 API 依赖请求客户端进行网络通信与拦截处理
- 页面视图通过写作 API 调用后端流式接口，并在 UI 层渲染结果
- 鉴权模块为请求客户端提供访问令牌，确保后续请求具备有效授权

```mermaid
graph LR
Left["left.vue"] --> WriteAPI["write/index.ts"]
WriteAPI --> Request["request.ts"]
Request --> Auth["core/auth.ts"]
```

图表来源
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

章节来源
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)
- [apps/web-antd/src/api/ai/write/index.ts:39-79](file://apps/web-antd/src/api/ai/write/index.ts#L39-L79)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 性能考虑
- 流式传输：优先使用流式接口，降低首屏延迟，提升交互体验
- 请求缓存控制：GET 请求强制 no-cache，避免浏览器缓存导致的数据陈旧
- 加密开销：仅在必要时开启请求加密，减少加解密带来的 CPU 开销
- 中断机制：通过 AbortController 在用户取消或切换任务时及时释放资源
- 错误兜底：统一错误提示与重试策略，避免频繁重试造成资源浪费

## 故障排查指南
- 401 未授权
  - 现象：出现未登录提示且消息仅提示一次
  - 处理：检查 accessToken 是否存在且未过期；若过期，触发刷新流程
- 流式接口无响应
  - 现象：onmessage 不触发
  - 处理：确认 Authorization 头正确；检查后端 SSE 连接；验证网络环境与跨域配置
- 响应解密失败
  - 现象：解密报错
  - 处理：确认响应头中的加密标识；核对密钥与版本；检查服务端返回格式
- 分页查询为空
  - 现象：分页接口返回空列表
  - 处理：确认查询参数与权限；检查后端分页逻辑与数据是否存在

章节来源
- [apps/web-antd/src/api/request.ts:169-184](file://apps/web-antd/src/api/request.ts#L169-L184)
- [apps/web-antd/src/api/request.ts:134-144](file://apps/web-antd/src/api/request.ts#L134-L144)

## 结论
本文档系统性梳理了写作助手 API 的接口规范与实现要点，覆盖流式生成、记录管理、鉴权与租户、请求拦截与错误处理等关键能力。建议在集成时遵循参数配置与安全策略，结合流式传输与中断机制优化用户体验，并通过统一的错误处理与日志监控保障稳定性。

## 附录

### 参数配置与使用指南
- 写作流式生成参数（data 对象常见属性）
  - 主题/内容：生成主题或输入内容
  - 长度：短/中/长等枚举值
  - 格式：纯文本/富文本/Markdown 等枚举值
  - 语气：正式/亲切/学术等枚举值
  - 语言：中文/英文/多语种等枚举值
- 页面交互参考
  - 左侧参数面板：长度、格式、语气、语言等标签选择
  - 生成按钮：触发写入流式生成
  - 重置按钮：清空表单并恢复默认值

章节来源
- [apps/web-antd/src/views/ai/write/index/modules/left.vue:209-241](file://apps/web-antd/src/views/ai/write/index/modules/left.vue#L209-L241)