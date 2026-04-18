# 知识库管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts](file://apps/web-antd/src/api/ai/knowledge/document/index.ts)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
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
本文件系统性梳理并规范“知识库管理 API”的设计与使用，覆盖知识库创建、文档管理、段落处理、相似度检索等核心能力，并补充权限控制、版本管理、批量操作等高级主题。文档基于前端 API 层实现进行说明，便于开发者快速集成与扩展。

## 项目结构
知识库相关 API 位于前端应用的 AI 模块下，采用按功能域划分的组织方式：
- 知识库管理：/ai/knowledge/knowledge
- 文档管理：/ai/knowledge/document
- 段落管理：/ai/knowledge/segment
- 通用请求封装：/api/request.ts
- 认证与鉴权：/api/core/auth.ts

```mermaid
graph TB
subgraph "前端 API 层"
KI["知识库接口<br/>/ai/knowledge/knowledge"]
DI["文档接口<br/>/ai/knowledge/document"]
SI["段落接口<br/>/ai/knowledge/segment"]
REQ["请求客户端<br/>/api/request.ts"]
AUTH["认证接口<br/>/api/core/auth.ts"]
end
KI --> REQ
DI --> REQ
SI --> REQ
AUTH --> REQ
```

图表来源
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-52](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L52)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L82)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

章节来源
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-52](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L52)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L82)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 核心组件
- 知识库接口模块：提供知识库的分页查询、详情查询、新增、修改、删除、简单列表等能力。
- 文档接口模块：提供文档的分页查询、详情查询、单个/批量新增、修改、状态变更、删除等能力。
- 段落接口模块：提供段落的分页查询、详情查询、新增、修改、状态变更、删除、切片预览、处理进度查询、相似度检索等能力。
- 请求客户端：统一封装请求头、鉴权、加密、响应格式、错误处理等。
- 认证模块：提供登录、刷新 Token、登出、权限信息等基础能力。

章节来源
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-52](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L52)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L82)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 架构总览
前端通过统一请求客户端发起对后端服务的 RESTful 调用，请求头携带鉴权信息与多租户标识；后端返回标准结构的数据，前端统一解析与错误提示。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "知识库接口模块"
participant REQ as "请求客户端"
participant AUTH as "认证模块"
participant SVC as "后端服务"
FE->>AUTH : "登录/刷新 Token"
AUTH-->>FE : "返回访问令牌"
FE->>API : "调用知识库/文档/段落接口"
API->>REQ : "构造请求参数"
REQ->>REQ : "注入鉴权头/租户头/加密"
REQ->>SVC : "HTTP 请求"
SVC-->>REQ : "标准响应"
REQ-->>API : "解密/格式化响应"
API-->>FE : "返回业务结果"
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)
- [apps/web-antd/src/api/core/auth.ts:70-92](file://apps/web-antd/src/api/core/auth.ts#L70-L92)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:16-51](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L16-L51)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:20-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L20-L82)

## 详细组件分析

### 知识库接口规范
- 功能范围：分页查询、详情查询、新增、修改、删除、简单列表。
- 关键接口路径与用途：
  - 分页查询：GET /ai/knowledge/page
  - 详情查询：GET /ai/knowledge/get?id={id}
  - 新增：POST /ai/knowledge/create
  - 修改：PUT /ai/knowledge/update
  - 删除：DELETE /ai/knowledge/delete?id={id}
  - 简单列表：GET /ai/knowledge/simple-list
- 数据模型要点（字段语义参考接口文件注释）：
  - id：编号
  - name：知识库名称
  - description：知识库描述
  - embeddingModelId：嵌入模型编号（高质量模式时维护）
  - topK：检索返回条数
  - similarityThreshold：相似度阈值

```mermaid
classDiagram
class 知识库接口 {
+分页查询(params)
+详情查询(id)
+新增(data)
+修改(data)
+删除(id)
+简单列表()
}
class 知识库模型 {
+id : number
+name : string
+description : string
+embeddingModelId : number
+topK : number
+similarityThreshold : number
}
知识库接口 --> 知识库模型 : "使用"
```

图表来源
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:5-13](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L5-L13)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:16-51](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L16-L51)

章节来源
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-52](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L52)

### 文档接口规范
- 功能范围：分页查询、详情查询、单个/批量新增、修改、状态变更、删除。
- 关键接口路径与用途：
  - 分页查询：GET /ai/knowledge/document/page
  - 详情查询：GET /ai/knowledge/document/get?id={id}
  - 单个新增：POST /ai/knowledge/document/create
  - 批量新增：POST /ai/knowledge/document/create-list
  - 修改：PUT /ai/knowledge/document/update
  - 状态变更：PUT /ai/knowledge/document/update-status
  - 删除：DELETE /ai/knowledge/document/delete?id={id}
- 数据模型要点（字段语义参考接口文件注释）：
  - id：编号
  - knowledgeId：知识库编号
  - name：文档名称
  - contentLength：字符数
  - tokens：token 数
  - segmentMaxTokens：分片最大 token 数
  - retrievalCount：召回次数
  - status：启用状态

```mermaid
classDiagram
class 文档接口 {
+分页查询(params)
+详情查询(id)
+单个新增(data)
+批量新增(data)
+修改(data)
+状态变更(data)
+删除(id)
}
class 文档模型 {
+id : number
+knowledgeId : number
+name : string
+contentLength : number
+tokens : number
+segmentMaxTokens : number
+retrievalCount : number
+status : number
}
文档接口 --> 文档模型 : "使用"
```

图表来源
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:5-16](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L5-L16)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)

章节来源
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)

### 段落接口规范
- 功能范围：分页查询、详情查询、新增、修改、状态变更、删除、切片预览、处理进度查询、相似度检索。
- 关键接口路径与用途：
  - 分页查询：GET /ai/knowledge/segment/page
  - 详情查询：GET /ai/knowledge/segment/get?id={id}
  - 新增：POST /ai/knowledge/segment/create
  - 修改：PUT /ai/knowledge/segment/update
  - 状态变更：PUT /ai/knowledge/segment/update-status
  - 删除：DELETE /ai/knowledge/segment/delete?id={id}
  - 切片预览：GET /ai/knowledge/segment/split?url&segmentMaxTokens
  - 处理进度：GET /ai/knowledge/segment/get-process-list?documentIds=...
  - 相似度检索：GET /ai/knowledge/segment/search?...
- 数据模型要点（字段语义参考接口文件注释）：
  - id：编号
  - documentId：文档编号
  - knowledgeId：知识库编号
  - vectorId：向量库编号
  - content：切片内容
  - contentLength：切片内容长度
  - tokens：token 数量
  - retrievalCount：召回次数
  - status：启用状态
  - createTime：创建时间

```mermaid
classDiagram
class 段落接口 {
+分页查询(params)
+详情查询(id)
+新增(data)
+修改(data)
+状态变更(id,status)
+删除(id)
+切片预览(url,segmentMaxTokens)
+处理进度(documentIds[])
+相似度检索(params)
}
class 段落模型 {
+id : number
+documentId : number
+knowledgeId : number
+vectorId : string
+content : string
+contentLength : number
+tokens : number
+retrievalCount : number
+status : number
+createTime : number
}
段落接口 --> 段落模型 : "使用"
```

图表来源
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:5-18](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L5-L18)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:20-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L20-L82)

章节来源
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L82)

### 请求与认证流程
- 请求头注入：
  - Authorization：Bearer 令牌
  - Accept-Language：语言偏好
  - tenant-id / visit-tenant-id：多租户标识（按需）
- 加密机制：
  - 请求数据加密：当请求头标记加密时，对 data 进行加密并设置加密标识头
  - 响应数据解密：当响应头含加密标识时，对字符串响应进行解密
- 响应格式：
  - 统一采用 { code, data } 结构，成功码为 0
- 错误处理：
  - 通用错误提示：从响应体提取错误消息并弹窗提示
  - 401 特殊处理：避免重复提示，直接跳转登录
- 刷新 Token：
  - 在认证拦截器中自动刷新并更新本地存储

```mermaid
flowchart TD
Start(["发起请求"]) --> AddHeaders["注入鉴权/语言/租户头"]
AddHeaders --> EncryptCheck{"是否加密请求?"}
EncryptCheck --> |是| EncryptReq["加密请求数据并设置加密头"]
EncryptCheck --> |否| SendReq["发送 HTTP 请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> DecryptCheck{"是否加密响应?"}
DecryptCheck --> |是| DecryptResp["解密响应数据"]
DecryptCheck --> |否| ParseResp["解析响应结构"]
DecryptResp --> ParseResp
ParseResp --> Success{"code==0?"}
Success --> |是| ReturnOK["返回业务数据"]
Success --> |否| ShowError["展示错误消息"]
ShowError --> End(["结束"])
ReturnOK --> End
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:70-92](file://apps/web-antd/src/api/core/auth.ts#L70-L92)

## 依赖关系分析
- 知识库/文档/段落接口均依赖统一请求客户端，确保一致的鉴权、加密、响应格式与错误处理。
- 认证模块提供登录、刷新 Token、登出等能力，支撑请求头的 Authorization 注入。
- 多租户场景通过请求头 tenant-id/visit-tenant-id 控制访问范围。

```mermaid
graph LR
AUTH["认证模块"] --> REQ["请求客户端"]
KI["知识库接口"] --> REQ
DI["文档接口"] --> REQ
SI["段落接口"] --> REQ
REQ --> SVC["后端服务"]
```

图表来源
- [apps/web-antd/src/api/core/auth.ts:70-92](file://apps/web-antd/src/api/core/auth.ts#L70-L92)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:16-51](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L16-L51)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:18-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L18-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:20-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L20-L82)

章节来源
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/ai/knowledge/knowledge/index.ts:1-52](file://apps/web-antd/src/api/ai/knowledge/knowledge/index.ts#L1-L52)
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:1-54](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L1-L54)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:1-82](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L1-L82)

## 性能考虑
- 分页查询与过滤：优先使用分页接口，结合必要的筛选条件，避免一次性加载大量数据。
- 相似度检索：合理设置 topK 与相似度阈值，减少无效召回；必要时对检索参数进行缓存。
- 文档切片：通过 segmentMaxTokens 控制切片粒度，平衡召回精度与向量库写入成本。
- 并发控制：批量操作建议采用队列或节流策略，避免后端压力过大。
- 缓存策略：对静态配置类数据（如知识库简单列表）可做本地缓存，降低网络开销。
- 响应二进制：导出等场景使用二进制响应类型，避免 JSON 解析开销。

## 故障排查指南
- 401 未授权：
  - 检查本地访问令牌是否有效或已过期
  - 触发自动刷新流程，确认刷新接口返回新令牌
- 加密异常：
  - 确认请求/响应加密开关与头部设置正确
  - 核对加密密钥与算法一致性
- 响应格式异常：
  - 确保后端返回结构符合 { code, data }，且成功码为 0
- 多租户问题：
  - 检查 tenant-id 与 visit-tenant-id 是否正确设置
- 网络缓存：
  - GET 请求默认添加 no-cache 头，避免浏览器缓存导致数据陈旧

章节来源
- [apps/web-antd/src/api/request.ts:158-184](file://apps/web-antd/src/api/request.ts#L158-L184)
- [apps/web-antd/src/api/request.ts:90-94](file://apps/web-antd/src/api/request.ts#L90-L94)

## 结论
本文档基于现有前端 API 实现，给出了知识库管理的完整接口规范与使用建议。建议在实际后端落地时，严格遵循统一的响应结构与鉴权机制，确保前后端协作顺畅；同时结合性能与安全最佳实践，持续优化检索与写入效率。

## 附录

### 权限控制与多租户
- 鉴权：所有受保护接口均需携带 Authorization 头
- 多租户：通过 tenant-id/visit-tenant-id 控制资源访问范围
- 登录/登出/刷新 Token：由认证模块提供统一入口

章节来源
- [apps/web-antd/src/api/request.ts:74-94](file://apps/web-antd/src/api/request.ts#L74-L94)
- [apps/web-antd/src/api/core/auth.ts:70-92](file://apps/web-antd/src/api/core/auth.ts#L70-L92)

### 文档版本管理与批量操作
- 版本管理：建议在文档模型中引入版本号字段，配合状态字段实现灰度与回滚
- 批量操作：优先使用批量新增/状态变更接口，减少网络往返
- 处理进度：通过处理进度接口轮询任务状态，提升用户体验

章节来源
- [apps/web-antd/src/api/ai/knowledge/document/index.ts:30-38](file://apps/web-antd/src/api/ai/knowledge/document/index.ts#L30-L38)
- [apps/web-antd/src/api/ai/knowledge/segment/index.ts:62-74](file://apps/web-antd/src/api/ai/knowledge/segment/index.ts#L62-L74)