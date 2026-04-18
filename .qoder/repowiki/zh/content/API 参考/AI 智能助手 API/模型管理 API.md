# 模型管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/api/ai/mindmap/index.ts](file://apps/web-antd/src/api/ai/mindmap/index.ts)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue)
- [apps/web-antd/src/router/routes/modules/ai.ts](file://apps/web-antd/src/router/routes/modules/ai.ts)
- [apps/web-ele/src/api/ai/mindmap/index.ts](file://apps/web-ele/src/api/ai/mindmap/index.ts)
- [apps/web-ele/src/router/routes/modules/ai.ts](file://apps/web-ele/src/router/routes/modules/ai.ts)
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
本文件面向开发者与运维人员，系统性梳理“模型管理 API”的接口规范与实现要点，覆盖以下能力范围：
- 模型配置与参数管理
- API Key 管理与鉴权
- 聊天角色与工具管理
- 模型列表查询、配置更新、角色管理、工具调用
- 权限控制、使用统计、安全策略、性能监控与故障处理

说明：当前仓库中与“AI 模型管理”直接相关的后端接口主要体现在前端 API 层面（如思维导图生成接口），以及前端路由与视图层对相关权限点的声明。因此本文在“接口规范”部分以现有前端 API 为依据进行描述；在“高级功能与最佳实践”部分提供通用指导与落地建议。

## 项目结构
前端采用多框架适配方案（web-antd、web-ele 等），AI 相关模块集中在各框架下的 api/ai 与 views/ai 目录中。核心请求封装位于 request.ts，统一处理鉴权、加密、响应格式与错误提示。

```mermaid
graph TB
subgraph "前端应用"
A["请求客户端<br/>apps/web-antd/src/api/request.ts"]
B["核心导出<br/>apps/web-antd/src/api/core/index.ts"]
C["AI 思维导图 API<br/>apps/web-antd/src/api/ai/mindmap/index.ts"]
D["AI 路由模块<br/>apps/web-antd/src/router/routes/modules/ai.ts"]
E["AI 视图组件<br/>apps/web-antd/src/views/ai/mindmap/manager/index.vue"]
end
subgraph "其他框架适配"
F["Ele 思维导图 API<br/>apps/web-ele/src/api/ai/mindmap/index.ts"]
G["Ele 路由模块<br/>apps/web-ele/src/router/routes/modules/ai.ts"]
end
A --> B
A --> C
A --> F
D --> E
G --> E
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L64)
- [apps/web-antd/src/router/routes/modules/ai.ts:51-113](file://apps/web-antd/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:84-120](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L84-L120)
- [apps/web-ele/src/api/ai/mindmap/index.ts:1-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L1-L64)
- [apps/web-ele/src/router/routes/modules/ai.ts:51-113](file://apps/web-ele/src/router/routes/modules/ai.ts#L51-L113)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L64)
- [apps/web-antd/src/router/routes/modules/ai.ts:51-113](file://apps/web-antd/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:84-120](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L84-L120)
- [apps/web-ele/src/api/ai/mindmap/index.ts:1-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L1-L64)
- [apps/web-ele/src/router/routes/modules/ai.ts:51-113](file://apps/web-ele/src/router/routes/modules/ai.ts#L51-L113)

## 核心组件
- 请求客户端与拦截器
  - 统一注入 Authorization、语言、租户等头部
  - 支持请求/响应加解密
  - 统一响应格式与错误提示
  - 刷新 Token 与重新认证流程
- AI 思维导图 API
  - SSE 流式生成
  - 分页查询与删除
- 路由与权限
  - AI 模块路由定义
  - 权限点声明（如 ai:mind-map:delete）

章节来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L64)
- [apps/web-antd/src/router/routes/modules/ai.ts:51-113](file://apps/web-antd/src/router/routes/modules/ai.ts#L51-L113)

## 架构总览
下图展示从前端请求到后端接口的整体交互路径，以及权限与视图层的协同关系。

```mermaid
sequenceDiagram
participant V as "视图组件<br/>mindmap/manager/index.vue"
participant R as "请求客户端<br/>request.ts"
participant API as "AI 思维导图接口<br/>/ai/mind-map/*"
participant S as "后端服务"
V->>R : "发起请求含鉴权头"
R->>API : "HTTP 请求带租户/语言/加密头"
API->>S : "转发请求"
S-->>API : "响应可能含加密头"
API-->>R : "响应解密/统一封装"
R-->>V : "返回结果成功/错误提示"
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L64)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:84-120](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L84-L120)

## 详细组件分析

### 请求客户端与拦截器
- 请求阶段
  - 自动注入 Authorization: Bearer token
  - 注入 Accept-Language、tenant-id、visit-tenant-id
  - GET 请求添加防缓存头
  - 可选请求体加密（按 isEncrypt 头）
- 响应阶段
  - 统一响应格式（code/data/message）
  - 响应解密（按加密头）
  - 通用错误提示与 401 特殊处理
- 认证与刷新
  - 刷新 Token 接口调用
  - 失效时触发重新认证或登出

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入鉴权/租户/语言头"]
AddHeaders --> EncryptCheck{"是否启用请求加密？"}
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> DecryptCheck{"响应是否加密？"}
DecryptCheck --> |是| DecryptResp["解密响应体"]
DecryptCheck --> |否| WrapResp["统一封装响应"]
DecryptResp --> WrapResp
WrapResp --> ErrorCheck{"是否错误？"}
ErrorCheck --> |是| ShowMsg["错误提示/401 特例处理"]
ErrorCheck --> |否| Done(["完成"])
ShowMsg --> Done
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)

### AI 思维导图 API
- 流式生成
  - 方法：POST
  - 路径：/ai/mind-map/generate-stream
  - 请求体：AiMindMapGenerateReqVO（包含 prompt 字段）
  - 响应：SSE 流，支持 onmessage/onerror/onclose 回调
  - 鉴权：Authorization: Bearer ${token}
  - 取消：AbortController.signal
- 分页查询
  - 方法：GET
  - 路径：/ai/mind-map/page
  - 参数：分页查询参数（由调用方传入）
- 删除
  - 方法：DELETE
  - 路径：/ai/mind-map/delete
  - 参数：id

```mermaid
sequenceDiagram
participant UI as "调用方"
participant API as "generateMindMap()"
participant S as "后端服务"
UI->>API : "传入 data(prompt)/ctrl/onMessage/onError/onClose"
API->>S : "POST /ai/mind-map/generate-streamSSE"
S-->>API : "SSE 数据流"
API-->>UI : "onmessage/onerror/onclose 回调"
UI->>API : "AbortController.abort() 取消"
```

图表来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-54](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L54)

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L64)
- [apps/web-ele/src/api/ai/mindmap/index.ts:26-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L26-L64)

### 权限与路由
- 路由模块
  - 定义了 AI 相关页面的路由与元信息
- 权限点
  - 视图中声明了如 ai:mind-map:delete 等权限点
  - 控制按钮显示与操作行为

章节来源
- [apps/web-antd/src/router/routes/modules/ai.ts:51-113](file://apps/web-antd/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-ele/src/router/routes/modules/ai.ts:51-113](file://apps/web-ele/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:94-116](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L94-L116)

## 依赖关系分析
- 模块耦合
  - 视图组件依赖请求客户端与权限存储
  - 请求客户端依赖配置、偏好设置、访问存储与加密工具
  - AI API 封装复用请求客户端
- 外部依赖
  - @vben/request（请求客户端与拦截器）
  - @vben/stores（访问存储）
  - @vben/preferences（应用偏好）
  - @vben/hooks（应用配置）

```mermaid
graph LR
V["视图组件"] --> RC["请求客户端"]
RC --> VS["@vben/stores"]
RC --> CFG["@vben/hooks"]
RC --> PREF["@vben/preferences"]
RC --> ENC["@vben/utils加密"]
API["AI 思维导图 API"] --> RC
```

图表来源
- [apps/web-antd/src/api/request.ts:14-25](file://apps/web-antd/src/api/request.ts#L14-L25)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-9](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L9)

章节来源
- [apps/web-antd/src/api/request.ts:14-25](file://apps/web-antd/src/api/request.ts#L14-L25)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-9](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L9)

## 性能考虑
- 流式传输
  - 使用 SSE 减少首字节延迟，提升交互体验
- 请求优化
  - GET 请求添加防缓存头，避免代理层缓存导致的数据陈旧
  - 可选请求体加密，平衡安全性与性能
- 响应优化
  - 统一响应封装减少前端分支判断
  - 二进制响应（如导出）直接透传，避免不必要的解析

章节来源
- [apps/web-antd/src/api/request.ts:90-127](file://apps/web-antd/src/api/request.ts#L90-L127)
- [apps/web-antd/src/api/request.ts:114-147](file://apps/web-antd/src/api/request.ts#L114-L147)

## 故障排查指南
- 鉴权失败（401）
  - 检查 Authorization 头是否正确注入
  - 若刷新 Token 失败，确认 refreshToken 是否存在且有效
- 响应异常
  - 检查响应是否被加密，确保解密头一致
  - 关注统一拦截器中的错误提示逻辑
- 流式连接问题
  - 确认后端 SSE 路由可用
  - 使用 AbortController 正确取消请求，避免资源泄漏

章节来源
- [apps/web-antd/src/api/request.ts:159-184](file://apps/web-antd/src/api/request.ts#L159-L184)
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-54](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L54)

## 结论
本文件基于现有前端实现，梳理了模型管理相关的请求封装、AI 思维导图接口与权限路由。对于“模型配置、API Key 管理、聊天角色与工具管理”等更广泛的模型管理能力，建议结合后端服务接口逐步完善。同时，遵循本文的权限控制、安全策略与性能优化建议，可有效提升模型管理 API 的稳定性与可维护性。

## 附录

### 接口清单与规范（基于现有实现）
- 流式生成思维导图
  - 方法：POST
  - 路径：/ai/mind-map/generate-stream
  - 请求头：Content-Type: application/json；Authorization: Bearer ${token}
  - 请求体：AiMindMapGenerateReqVO（prompt）
  - 响应：SSE 流，回调 onmessage/onerror/onclose
  - 取消：AbortController.signal
- 分页查询思维导图
  - 方法：GET
  - 路径：/ai/mind-map/page
  - 参数：分页参数（由调用方传入）
- 删除思维导图
  - 方法：DELETE
  - 路径：/ai/mind-map/delete
  - 参数：id

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:26-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L26-L64)
- [apps/web-ele/src/api/ai/mindmap/index.ts:26-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L26-L64)

### 权限与路由参考
- 路由模块中定义了 AI 相关页面
- 视图中声明了 ai:mind-map:delete 等权限点

章节来源
- [apps/web-antd/src/router/routes/modules/ai.ts:51-113](file://apps/web-antd/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-ele/src/router/routes/modules/ai.ts:51-113](file://apps/web-ele/src/router/routes/modules/ai.ts#L51-L113)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:94-116](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L94-L116)