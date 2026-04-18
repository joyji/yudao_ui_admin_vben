# API 层设计

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)
- [apps/web-antd/src/store/index.ts](file://apps/web-antd/src/store/index.ts)
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件系统性阐述 web-antd 应用的 API 层设计与实现，重点覆盖以下方面：
- 整体架构与设计原则：统一请求客户端、拦截器体系、错误与认证处理、加密与响应解密。
- 请求拦截器：统一注入鉴权头、语言头、租户头、防缓存策略、请求加密。
- 响应处理：统一数据结构映射、二进制响应透传、响应解密、错误提示策略。
- 错误管理：基于响应拦截器的统一错误提示与异常分支处理。
- 业务模块组织：按领域划分（AI、CRM、ERP、IoT、BPM、系统等），命名规范与导出策略。
- 认证机制：登录、刷新令牌、登出、权限信息拉取与本地存储。
- 缓存策略：GET 请求防缓存；结合前端路由与组件缓存策略。
- 重试逻辑：当前未内置自动重试，建议在调用侧或自定义拦截器中扩展。
- 版本管理：通过基础路径与模块化组织实现版本隔离与演进。
- Mock 数据与联调测试：Mock 接口与真实接口切换策略。

## 项目结构
web-antd 的 API 层采用“请求客户端 + 业务模块”的分层组织方式：
- 请求客户端集中于 src/api/request.ts，封装统一的请求/响应拦截器与错误处理。
- 业务 API 按模块划分在 src/api 下，例如 core、ai、crm、erp、iot、bpm、infra、mall、member、mp、pay、system 等。
- store 层负责认证态与用户态的持久化与流转，API 层通过 store 注入认证头与租户信息。
- 根级导出入口位于 src/api/index.ts 与 src/api/core/index.ts，便于上层按需引入。

```mermaid
graph TB
subgraph "应用层"
UI["视图组件<br/>页面与表单"]
Store["Pinia Store<br/>认证/用户/访问控制"]
end
subgraph "API 层"
Req["请求客户端<br/>request.ts"]
Core["核心模块<br/>core/*"]
AI["AI 模块<br/>ai/*"]
CRM["CRM 模块<br/>crm/*"]
ERP["ERP 模块<br/>erp/*"]
IoT["IoT 模块<br/>iot/*"]
BPM["BPM 模块<br/>bpm/*"]
Infra["基础设施模块<br/>infra/*"]
Mall["商城模块<br/>mall/*"]
Member["会员模块<br/>member/*"]
MP["小程序模块<br/>mp/*"]
Pay["支付模块<br/>pay/*"]
System["系统模块<br/>system/*"]
end
UI --> Store
Store --> Req
UI --> Req
Req --> Core
Req --> AI
Req --> CRM
Req --> ERP
Req --> IoT
Req --> BPM
Req --> Infra
Req --> Mall
Req --> Member
Req --> MP
Req --> Pay
Req --> System
```

图表来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)

## 核心组件
- 请求客户端与拦截器
  - 请求拦截器：统一注入 Authorization、Accept-Language、tenant-id、visit-tenant-id；GET 请求添加防缓存头；按 isEncrypt 开启请求加密并设置加密头。
  - 响应拦截器：二进制响应透传；响应解密；默认数据结构映射；认证相关错误处理；通用错误提示。
- 认证与权限
  - 登录、刷新令牌、登出、权限信息拉取、用户信息加载。
  - 通过 Pinia Store 管理 accessToken、refreshToken、租户信息、登录态与菜单/权限集合。
- 业务 API 模块
  - 按领域划分，每个模块以 index.ts 暴露一组 CRUD 与业务方法，统一使用 requestClient/baseRequestClient。
  - 示例：AI 聊天对话、消息流式推送；AI 绘图；系统认证等。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

## 架构总览
API 层围绕统一请求客户端构建，形成“请求头注入 → 请求加密 → 发送请求 → 响应解密 → 数据映射 → 错误处理”的闭环，并通过 Store 注入认证与租户信息，确保跨模块的一致性与可维护性。

```mermaid
sequenceDiagram
participant View as "视图组件"
participant Store as "认证/用户 Store"
participant Req as "请求客户端"
participant Inter as "拦截器链"
participant Srv as "后端服务"
View->>Store : "读取认证态/租户信息"
View->>Req : "发起业务请求"
Req->>Inter : "请求拦截器<br/>注入头/加密/防缓存"
Inter->>Srv : "发送请求"
Srv-->>Inter : "返回响应"
Inter->>Inter : "二进制透传/响应解密"
Inter->>Inter : "默认数据结构映射"
Inter->>Inter : "认证错误处理/刷新令牌"
Inter-->>View : "返回业务数据或触发错误处理"
```

图表来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

## 详细组件分析

### 请求客户端与拦截器体系
- 请求拦截器
  - 注入 Authorization: Bearer <token>。
  - 注入 Accept-Language 与租户相关头（tenant-id、visit-tenant-id）。
  - GET 请求添加 Cache-Control: no-cache、Pragma: no-cache。
  - 支持请求加密：当 headers.isEncrypt 为真时，对 data 进行加密并设置加密头。
- 响应拦截器
  - 二进制响应透传：对 blob/arraybuffer 类型直接返回，避免 JSON 解析。
  - 响应解密：根据加密头判断是否需要解密字符串响应。
  - 默认数据结构映射：将后端 code/data 结构映射为前端约定的数据结构。
  - 认证错误处理：支持刷新令牌与重新认证流程。
  - 通用错误提示：提取后端错误信息或按状态码提示，避免重复提示 401。
- 基础请求客户端
  - 仅注入租户头，不参与加密与认证处理，适用于无需鉴权或特殊场景。

```mermaid
flowchart TD
Start(["请求开始"]) --> InjectHeaders["注入认证/语言/租户头<br/>GET 防缓存"]
InjectHeaders --> EncryptCheck{"是否启用请求加密？"}
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> BinaryCheck{"是否二进制响应？"}
BinaryCheck --> |是| ReturnBinary["直接返回二进制数据"]
BinaryCheck --> |否| DecryptCheck{"是否响应加密？"}
DecryptCheck --> |是| DecryptResp["解密响应数据"]
DecryptCheck --> |否| MapData["默认数据结构映射"]
DecryptResp --> MapData
MapData --> AuthErr{"认证错误？"}
AuthErr --> |是| Refresh["刷新令牌/重新认证"]
AuthErr --> |否| ErrorCheck{"通用错误？"}
ErrorCheck --> |是| Toast["错误提示"]
ErrorCheck --> |否| Done(["完成"])
Refresh --> Done
Toast --> Done
ReturnBinary --> Done
```

图表来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

### 认证与权限模块（core/auth）
- 登录：支持用户名密码、短信验证码、社交登录、注册、SSO 等多种登录方式。
- 刷新令牌：基于 refreshTokenApi 刷新 accessToken，并写入 Store。
- 登出：调用后端登出接口并重置 Store，跳转登录页。
- 权限信息：拉取用户、角色、菜单、权限等信息，写入 Store。
- 租户相关：提供租户列表、按网站查询租户等接口。

```mermaid
sequenceDiagram
participant UI as "登录页面"
participant AuthStore as "AuthStore"
participant AuthAPI as "AuthApi"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>AuthStore : "选择登录方式并提交参数"
AuthStore->>AuthAPI : "调用对应登录接口"
AuthAPI->>Req : "POST /system/auth/*"
Req-->>AuthAPI : "返回登录结果"
AuthAPI-->>AuthStore : "返回 accessToken/refreshToken"
AuthStore->>Req : "拉取权限信息"
Req-->>AuthStore : "返回用户/角色/菜单/权限"
AuthStore-->>UI : "跳转首页并显示欢迎信息"
```

图表来源
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

章节来源
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

### 业务模块组织与命名规范
- 模块划分：AI、CRM、ERP、IoT、BPM、Infra、Mall、Member、MP、Pay、System 等。
- 命名规范：模块内以 index.ts 暴露功能方法，方法名遵循“动词+名词”语义，如 getChatConversationMy、sendChatMessageStream、getImagePageMy 等。
- 导出策略：根级导出通过 api/index.ts 与 core/index.ts 统一聚合，便于上层按需引入。
- 示例模块：
  - AI 聊天对话：对话 CRUD、分页、管理员删除。
  - AI 聊天消息：消息列表、SSE 流式推送、分页、管理员删除。
  - AI 绘图：我的绘图分页/详情、批量查询、生成、Midjourney 专属能力、管理端分页与更新。

章节来源
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)

### 认证机制与租户策略
- 认证头注入：请求拦截器从 Store 读取 accessToken 并注入 Authorization。
- 租户头注入：根据 isTenantEnable 与 Store 中 tenantId/visitTenantId 注入 tenant-id/visit-tenant-id。
- 刷新令牌：当响应拦截器检测到认证错误时，调用 refreshTokenApi 并更新 Store 中的 accessToken。
- 登录过期模式：preferences.app.loginExpiredMode 控制弹窗或直接登出。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

### 缓存策略与防抖
- GET 请求防缓存：统一添加 Cache-Control: no-cache、Pragma: no-cache。
- 建议：结合组件级缓存（如 useRequest/useAsync）与路由级缓存策略，避免重复请求相同数据。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

### 重试逻辑
- 当前未内置自动重试机制。可在调用侧或自定义拦截器中扩展，建议：
  - 仅对幂等请求（GET/HEAD）进行有限次数重试。
  - 区分网络错误与业务错误，避免对 4xx/5xx 业务错误盲目重试。
  - 结合指数退避与抖动，降低雪崩风险。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

### 版本管理
- 基础路径：通过 useAppConfig 获取 apiURL，作为 baseURL。
- 模块化演进：不同业务模块独立维护接口路径，便于并行开发与版本迭代。
- 建议：在 baseURL 中加入版本前缀（如 /api/v1），并在模块内保持稳定的路径结构。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

### Mock 数据与联调测试
- Mock 接口：部分认证流程（如登录、权限信息）使用 mock 数据，便于本地联调。
- 切换策略：通过 mock 相关导入与环境变量控制，联调时可快速切换至真实接口。
- 建议：为关键接口提供稳定 Mock，保证前端开发与后端接口解耦。

章节来源
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)

## 依赖关系分析
API 层内部依赖清晰，职责分离明确：
- request.ts 为核心依赖点，被各业务模块复用。
- store/auth.ts 依赖 API 层进行认证与权限拉取。
- 各业务模块仅依赖 request.ts 与自身命名空间类型，降低耦合。

```mermaid
graph LR
Req["request.ts"] --> CoreAuth["core/auth.ts"]
Req --> AIConv["ai/chat/conversation/index.ts"]
Req --> AIMsg["ai/chat/message/index.ts"]
Req --> AIImg["ai/image/index.ts"]
StoreAuth["store/auth.ts"] --> CoreAuth
StoreAuth --> Req
```

图表来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/ai/chat/conversation/index.ts](file://apps/web-antd/src/api/ai/chat/conversation/index.ts)
- [apps/web-antd/src/api/ai/chat/message/index.ts](file://apps/web-antd/src/api/ai/chat/message/index.ts)
- [apps/web-antd/src/api/ai/image/index.ts](file://apps/web-antd/src/api/ai/image/index.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)

## 性能考量
- 请求加密与解密：仅在必要时开启加密，避免对大体积请求造成额外开销。
- 二进制响应透传：导出类接口直接返回 Blob/ArrayBuffer，减少不必要的 JSON 解析。
- 防缓存策略：GET 请求统一防缓存，避免陈旧数据影响用户体验。
- 并发控制：合理限制并发请求数，结合组件级缓存与去抖策略。
- 错误提示：统一错误提示策略，避免重复提示与频繁弹窗。

## 故障排查指南
- 401 未认证/过期
  - 检查 Store 中 accessToken/refreshToken 是否存在与有效。
  - 观察是否触发刷新令牌流程与重新认证逻辑。
- 响应解密失败
  - 确认响应头中加密标识是否存在且匹配。
  - 检查后端返回的响应数据格式是否符合预期。
- 错误提示缺失
  - 确认后端返回的错误字段（如 error/message/msg）是否正确。
  - 检查通用错误拦截器是否被覆盖或屏蔽。
- GET 请求缓存问题
  - 确认请求拦截器已注入防缓存头。
  - 检查浏览器缓存策略与代理配置。

章节来源
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)

## 结论
web-antd 的 API 层通过统一请求客户端与拦截器体系，实现了认证、加密、解密、错误处理与租户策略的一致性。业务模块按领域划分，命名规范清晰，便于扩展与维护。建议在现有基础上补充自动重试、版本前缀与更完善的 Mock 切换策略，进一步提升稳定性与可测试性。

## 附录
- 最佳实践
  - 在调用侧对幂等请求进行有限重试，非幂等请求避免重试。
  - 对大文件/二进制接口使用二进制透传，避免 JSON 解析。
  - 统一错误提示策略，避免重复提示与干扰用户。
  - 为关键接口提供稳定 Mock，保障前后端并行开发效率。
- 性能优化建议
  - 合理使用组件级缓存与去抖策略，减少无效请求。
  - 对高频接口进行分页与懒加载，降低首屏压力。
  - 优化加密算法与参数，平衡安全与性能。