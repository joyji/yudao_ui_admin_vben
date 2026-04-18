# 业务模块 API

<cite>
**本文引用的文件**
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/src/api/index.ts](file://apps/web-tdesign/src/api/index.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/router/index.ts](file://apps/web-tdesign/src/router/index.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/components/table-action/index.ts](file://apps/web-tdesign/src/components/table-action/index.ts)
- [apps/web-tdesign/src/views/_core/index.ts](file://apps/web-tdesign/src/views/_core/index.ts)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
- [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- [apps/web-tdesign/src/app.vue](file://apps/web-tdesign/src/app.vue)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 web-tdesign 应用的业务模块 API 文档，聚焦系统管理、客户关系管理（CRM）、工作流管理（BPM）等模块的接口设计与集成实践。文档从请求客户端、鉴权与租户头注入、响应拦截与错误处理、TDesign 组件与业务 API 的数据绑定方式、以及常见业务场景调用流程等方面进行系统性梳理，帮助开发者快速理解并正确使用各业务模块的 API。

## 项目结构
web-tdesign 应用采用多包工作区组织，核心运行时由 Vite 构建，前端框架为 Vue 3，UI 框架为 TDesign。业务 API 通过统一的请求客户端封装，配合鉴权、租户、加密等横切能力，形成一致的调用体验。

```mermaid
graph TB
subgraph "应用层"
APP["app.vue<br/>应用入口"]
MAIN["main.ts<br/>引导程序"]
BOOT["bootstrap.ts<br/>启动装配"]
end
subgraph "路由与状态"
ROUTER["router/index.ts<br/>路由配置"]
STORE["store/index.ts<br/>全局状态"]
AUTHSTORE["store/auth.ts<br/>鉴权状态"]
end
subgraph "适配层"
ADAPTER["adapter/tdesign.ts<br/>UI 适配"]
end
subgraph "API 层"
APIIDX["api/index.ts<br/>导出聚合"]
REQUEST["api/request.ts<br/>请求客户端"]
end
APP --> MAIN --> BOOT
BOOT --> ROUTER
BOOT --> STORE
BOOT --> AUTHSTORE
BOOT --> ADAPTER
BOOT --> APIIDX
APIIDX --> REQUEST
```

图表来源
- [apps/web-tdesign/src/app.vue](file://apps/web-tdesign/src/app.vue)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
- [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- [apps/web-tdesign/src/router/index.ts](file://apps/web-tdesign/src/router/index.ts)
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/api/index.ts](file://apps/web-tdesign/src/api/index.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

章节来源
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/src/api/index.ts](file://apps/web-tdesign/src/api/index.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

## 核心组件
- 请求客户端与拦截器
  - 统一请求客户端：基于 @vben/request 创建，支持基础 URL、响应返回格式约定、加密/解密、鉴权刷新、错误消息提示等。
  - 请求拦截器：自动注入 Authorization、Accept-Language、tenant-id、visit-tenant-id 等头部；按需对请求体进行加密。
  - 响应拦截器：统一响应结构解析、刷新令牌、错误消息提示、响应体解密。
- 鉴权与租户
  - 通过访问存储（AccessStore）与鉴权存储（AuthStore）维护 token 与租户上下文，支持刷新令牌与登出流程。
- UI 适配
  - 通过 adapter/tdesign.ts 将 UI 框架的消息提示与全局状态对接，确保错误提示与交互一致。
- 组件与视图
  - 表格动作组件（table-action）用于封装列表操作按钮与行为。
  - 视图层（views）承载具体业务页面，路由与权限控制在路由模块中定义。

章节来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/components/table-action/index.ts](file://apps/web-tdesign/src/components/table-action/index.ts)

## 架构总览
下图展示了 web-tdesign 应用中业务 API 的端到端调用链路，涵盖请求构建、鉴权与租户注入、加密/解密、响应处理与错误提示。

```mermaid
sequenceDiagram
participant View as "业务视图"
participant Store as "鉴权/访问状态"
participant Req as "请求客户端"
participant API as "后端服务"
participant Msg as "消息提示"
View->>Req : 发起业务请求(携带参数)
Req->>Store : 读取 accessToken/租户信息
Req->>Req : 注入Authorization/语言/租户头
Req->>Req : 可选加密请求体
Req->>API : 发送HTTP请求
API-->>Req : 返回响应(含加密标记?)
Req->>Req : 解密响应体(如需)
Req->>Req : 统一响应结构解析
alt 需要刷新令牌
Req->>API : 刷新令牌请求
API-->>Req : 新令牌
Req->>Store : 更新accessToken
end
alt 错误码或异常
Req->>Msg : 显示错误消息
else 成功
Req-->>View : 返回业务数据
end
```

图表来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)

## 详细组件分析

### 请求客户端与拦截器
- 基础配置
  - 基于 @vben/request 的 RequestClient 实例，设置 baseURL、响应返回格式等。
- 请求拦截器
  - 自动注入 Authorization: Bearer token。
  - 注入 Accept-Language 与租户相关头（tenant-id、visit-tenant-id），支持多租户场景。
  - 条件加密：当请求头包含加密开关时，对请求体进行加密并设置加密标识头。
- 响应拦截器
  - 统一响应结构：约定 code/data 字段与成功码。
  - 响应解密：若响应头标记加密，则对字符串响应进行解密。
  - 刷新令牌：当响应指示需要刷新时，调用刷新接口更新本地 token。
  - 错误提示：兜底错误消息拦截器，优先使用后端返回的错误字段，避免重复提示。
- 客户端实例
  - requestClient：默认启用统一响应与错误处理。
  - baseRequestClient：仅注入租户头，不附加统一响应与错误处理，适用于特定场景。

章节来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

### 鉴权与租户上下文
- 鉴权状态
  - AccessStore：维护 accessToken、refreshToken、登录过期状态等。
  - AuthStore：提供登出等操作，配合登录过期模式（模态框或直接跳转）。
- 租户上下文
  - 在请求头中注入 tenant-id 与 visit-tenant-id，支持登录态与访问态租户分离。
- 登录过期处理
  - 当 token 失效或过期时，根据配置决定弹窗提示或直接登出。

章节来源
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

### UI 适配与消息提示
- 适配层
  - adapter/tdesign.ts 将 UI 框架的消息提示与全局状态对接，保证错误提示一致性。
- 使用建议
  - 在业务调用失败时，优先依赖请求拦截器的错误提示；必要时可在上层补充业务级提示。

章节来源
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

### 表格动作组件
- 功能定位
  - 封装列表页常用操作（新增、编辑、删除、详情等），统一行为与交互。
- 集成方式
  - 在业务视图中引入表格组件，结合该动作组件实现按钮点击事件与确认流程。
- 数据绑定
  - 通过传入当前行数据与回调函数，完成数据绑定与状态更新。

章节来源
- [apps/web-tdesign/src/components/table-action/index.ts](file://apps/web-tdesign/src/components/table-action/index.ts)

### 业务模块 API 设计要点
- 系统管理、客户关系管理（CRM）、工作流管理（BPM）等模块的 API 设计遵循统一的请求与响应规范：
  - 统一的响应结构：code、data 字段与成功码约定。
  - 统一的错误处理：优先使用后端返回的错误信息，避免重复提示。
  - 统一的鉴权与租户头注入：无需在各模块重复处理。
- CRUD 与查询条件
  - 列表查询：通常以分页参数（页码、每页条数）与过滤条件（名称、时间范围等）组合。
  - 分页处理：后端返回 total 与列表数据，前端负责渲染与交互。
  - 新增/修改/删除：遵循幂等性与校验前置原则，失败时显示错误提示。
- TDesign 组件与 API 集成
  - 表格：使用分页组件与表格组件绑定，通过请求客户端加载数据。
  - 表单：使用表单组件绑定数据模型，提交时调用对应 API 并处理结果。
  - 弹窗：使用弹窗组件承载表单或详情，通过状态切换控制显示与隐藏。

章节来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/components/table-action/index.ts](file://apps/web-tdesign/src/components/table-action/index.ts)

### 典型业务场景调用流程
以下流程以“列表查询 + 分页 + 表格展示”为例，展示从前端到后端的关键步骤与数据流转。

```mermaid
sequenceDiagram
participant Page as "业务页面"
participant Table as "表格组件"
participant Form as "查询表单"
participant API as "请求客户端"
participant Srv as "后端服务"
Page->>Form : 用户输入查询条件
Form-->>Page : 提交查询
Page->>API : 发起查询请求(页码/条数/条件)
API->>Srv : 发送HTTP请求
Srv-->>API : 返回列表数据与总数
API-->>Page : 返回标准化数据
Page->>Table : 渲染表格与分页控件
```

图表来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

## 依赖分析
- 应用依赖
  - @vben/request：统一请求客户端与拦截器能力。
  - @vben/stores、@vben/hooks、@vben/preferences：状态管理、工具与偏好配置。
  - tdesign-vue-next：UI 组件库。
  - vue、vue-router：前端框架与路由。
- 关键耦合点
  - API 层依赖请求客户端与拦截器，统一处理鉴权、租户、加密与错误提示。
  - 视图层通过组件与状态层协作，实现数据绑定与交互反馈。

章节来源
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

## 性能考虑
- 请求加密与解密
  - 仅在需要时开启加密，避免对高频小请求造成额外开销。
- 响应解密
  - 仅对标记为加密的响应进行解密，减少不必要的计算。
- 分页策略
  - 合理设置每页条数，避免一次性加载过多数据导致渲染卡顿。
- 错误提示
  - 通过统一拦截器减少重复提示，降低 UI 重绘频率。

## 故障排查指南
- 常见问题
  - 401 未登录：检查鉴权状态与刷新令牌逻辑，避免重复提示。
  - 令牌过期：确认刷新令牌开关与刷新流程是否正常。
  - 租户头缺失：确认租户启用与访问存储中的租户 ID 是否正确。
  - 加密失败：检查请求头加密开关与加解密实现。
- 排查步骤
  - 查看请求拦截器日志，确认请求头是否正确注入。
  - 查看响应拦截器日志，确认响应结构与解密流程。
  - 检查错误拦截器输出，定位后端返回的错误信息。

章节来源
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)

## 结论
web-tdesign 应用通过统一的请求客户端与拦截器体系，实现了鉴权、租户、加密、解密与错误处理的一致性，为系统管理、CRM、BPM 等业务模块提供了稳定可靠的 API 能力。结合 TDesign 组件与表格动作组件，开发者可以高效地完成 CRUD 与查询分页等常见业务场景。

## 附录
- 快速开始
  - 在业务页面中引入请求客户端，发起查询或提交请求。
  - 使用表格组件绑定数据，结合分页控件实现分页展示。
  - 使用表单组件绑定数据模型，提交时进行校验与调用 API。
- 最佳实践
  - 所有业务请求统一走请求客户端，避免分散处理。
  - 对敏感数据使用加密开关，确保传输安全。
  - 保持响应结构与错误提示的统一，提升用户体验。