# API 层设计

<cite>
**本文引用的文件**
- [apps/web-antdv-next/src/api/request.ts](file://apps/web-antdv-next/src/api/request.ts)
- [apps/web-antdv-next/src/api/index.ts](file://apps/web-antdv-next/src/api/index.ts)
- [apps/web-antdv-next/src/api/core/index.ts](file://apps/web-antdv-next/src/api/core/index.ts)
- [apps/web-antdv-next/src/api/core/auth.ts](file://apps/web-antdv-next/src/api/core/auth.ts)
- [apps/web-antdv-next/src/store/auth.ts](file://apps/web-antdv-next/src/store/auth.ts)
- [apps/web-antdv-next/package.json](file://apps/web-antdv-next/package.json)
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
本文件面向 web-antdv-next 应用的 API 层设计，系统性阐述其整体架构、请求与响应处理机制、错误处理策略、模块组织方式（核心 API 与业务 API）、认证与刷新流程、以及典型调用示例与最佳实践。目标是帮助开发者快速理解并正确使用 API 层，同时为后续扩展与维护提供清晰的参考。

## 项目结构
web-antdv-next 的 API 层位于应用源码的 api 目录下，采用“核心 API + 业务 API”的分层组织方式：
- 核心 API：提供与系统基础能力相关的接口，如认证、菜单、用户等。
- 业务 API：按领域划分（如 CRM、ERP、IoT、支付等），在各自子目录内进一步细分模块。
- 统一入口：通过 index.ts 导出核心模块，便于上层按需引入。

```mermaid
graph TB
subgraph "API 层"
REQ["request.ts<br/>请求客户端与拦截器"]
CORE["core/<br/>核心模块"]
AUTH["core/auth.ts<br/>认证相关接口"]
INDEX["api/index.ts<br/>导出入口"]
end
subgraph "应用层"
STORE["store/auth.ts<br/>认证状态与登录流程"]
end
REQ --> AUTH
INDEX --> CORE
STORE --> REQ
STORE --> AUTH
```

图表来源
- [apps/web-antdv-next/src/api/request.ts:1-114](file://apps/web-antdv-next/src/api/request.ts#L1-L114)
- [apps/web-antdv-next/src/api/core/auth.ts:1-52](file://apps/web-antdv-next/src/api/core/auth.ts#L1-L52)
- [apps/web-antdv-next/src/api/core/index.ts:1-4](file://apps/web-antdv-next/src/api/core/index.ts#L1-L4)
- [apps/web-antdv-next/src/api/index.ts:1-2](file://apps/web-antdv-next/src/api/index.ts#L1-L2)
- [apps/web-antdv-next/src/store/auth.ts:1-118](file://apps/web-antdv-next/src/store/auth.ts#L1-L118)

章节来源
- [apps/web-antdv-next/src/api/request.ts:1-114](file://apps/web-antdv-next/src/api/request.ts#L1-L114)
- [apps/web-antdv-next/src/api/core/index.ts:1-4](file://apps/web-antdv-next/src/api/core/index.ts#L1-L4)
- [apps/web-antdv-next/src/api/core/auth.ts:1-52](file://apps/web-antdv-next/src/api/core/auth.ts#L1-L52)
- [apps/web-antdv-next/src/api/index.ts:1-2](file://apps/web-antdv-next/src/api/index.ts#L1-L2)
- [apps/web-antdv-next/src/store/auth.ts:1-118](file://apps/web-antdv-next/src/store/auth.ts#L1-L118)

## 核心组件
- 请求客户端与拦截器
  - 基于统一的 RequestClient 创建带拦截器的请求实例，负责：
    - 设置请求头（Authorization、Accept-Language）
    - 统一响应数据结构（code/data/successCode）
    - 认证失败与 Token 刷新策略
    - 通用错误消息提示
  - 提供两个实例：
    - requestClient：用于常规受保护接口，内置认证拦截器
    - baseRequestClient：用于无需认证或特殊场景的接口（如刷新 Token）

- 认证模块
  - 提供登录、刷新 Token、退出登录、获取权限码等接口
  - 使用 requestClient/baseRequestClient 分别处理受保护与非受保护的端点

- 认证状态管理
  - 在 Pinia Store 中封装登录、登出、用户信息拉取等流程
  - 与 AccessStore/UserStore 协作，维护全局状态

章节来源
- [apps/web-antdv-next/src/api/request.ts:24-114](file://apps/web-antdv-next/src/api/request.ts#L24-L114)
- [apps/web-antdv-next/src/api/core/auth.ts:21-52](file://apps/web-antdv-next/src/api/core/auth.ts#L21-L52)
- [apps/web-antdv-next/src/store/auth.ts:16-118](file://apps/web-antdv-next/src/store/auth.ts#L16-L118)

## 架构总览
API 层围绕 RequestClient 与拦截器构建，形成“请求拦截 -> 发送请求 -> 响应拦截 -> 错误处理”的闭环。认证拦截器负责在必要时刷新 Token 或触发重新认证；通用错误拦截器负责兜底提示。

```mermaid
sequenceDiagram
participant View as "视图/页面"
participant Store as "认证 Store"
participant Req as "RequestClient"
participant Inter as "拦截器链"
participant Srv as "后端服务"
View->>Store : 触发登录/业务请求
Store->>Req : 调用 API 接口
Req->>Inter : 进入请求拦截器
Inter-->>Req : 注入 Authorization/语言头
Req->>Srv : 发送 HTTP 请求
Srv-->>Req : 返回响应
Req->>Inter : 进入响应拦截器
alt 认证失败/Token 过期
Inter->>Req : 尝试刷新 Token 或触发重新认证
else 成功响应
Inter-->>Req : 标准化数据结构
end
Inter-->>Store : 返回处理后的结果
Store-->>View : 更新状态并渲染
```

图表来源
- [apps/web-antdv-next/src/api/request.ts:64-104](file://apps/web-antdv-next/src/api/request.ts#L64-L104)
- [apps/web-antdv-next/src/store/auth.ts:28-78](file://apps/web-antdv-next/src/store/auth.ts#L28-L78)

## 详细组件分析

### 请求客户端与拦截器
- 请求拦截器
  - 功能：注入 Authorization 与 Accept-Language 头
  - 来源：从 AccessStore 读取 accessToken，并拼接 Bearer 前缀
- 响应拦截器
  - 默认拦截器：将后端返回标准化为 { code, data } 结构，successCode=0 表示成功
  - 认证拦截器：检测认证失败或 Token 过期，支持两种模式：
    - 启用刷新 Token：调用刷新接口更新本地 Token 并重试
    - 关闭刷新 Token：触发重新认证（弹窗或跳转登录）
  - 通用错误拦截器：兜底错误提示，优先使用后端返回的 error/message 字段

```mermaid
flowchart TD
Start(["进入响应拦截器"]) --> CheckAuth["检查认证状态"]
CheckAuth --> |认证失败/过期| TryRefresh["尝试刷新 Token"]
TryRefresh --> RefreshOK{"刷新成功？"}
RefreshOK --> |是| Retry["重试原请求"]
RefreshOK --> |否| ReAuth["触发重新认证"]
CheckAuth --> |正常| Normalize["标准化响应结构"]
Retry --> Normalize
ReAuth --> End(["结束"])
Normalize --> End
```

图表来源
- [apps/web-antdv-next/src/api/request.ts:33-57](file://apps/web-antdv-next/src/api/request.ts#L33-L57)
- [apps/web-antdv-next/src/api/request.ts:84-104](file://apps/web-antdv-next/src/api/request.ts#L84-L104)

章节来源
- [apps/web-antdv-next/src/api/request.ts:24-114](file://apps/web-antdv-next/src/api/request.ts#L24-L114)

### 认证模块（核心 API）
- 登录接口
  - 使用 requestClient.post 调用 /auth/login，返回 accessToken
- 刷新 Token 接口
  - 使用 baseRequestClient.post 调用 /auth/refresh，withCredentials=true
- 退出登录接口
  - 使用 baseRequestClient.post 调用 /auth/logout，withCredentials=true
- 获取权限码接口
  - 使用 requestClient.get 调用 /auth/codes，返回字符串数组

```mermaid
sequenceDiagram
participant Store as "认证 Store"
participant AuthAPI as "AuthApi"
participant Req as "RequestClient"
participant Srv as "后端服务"
Store->>AuthAPI : loginApi(params)
AuthAPI->>Req : post("/auth/login", params)
Req->>Srv : 发送请求
Srv-->>Req : 返回 { accessToken }
Req-->>AuthAPI : 返回结果
AuthAPI-->>Store : 完成登录流程
```

图表来源
- [apps/web-antdv-next/src/api/core/auth.ts:24-26](file://apps/web-antdv-next/src/api/core/auth.ts#L24-L26)
- [apps/web-antdv-next/src/store/auth.ts:36-46](file://apps/web-antdv-next/src/store/auth.ts#L36-L46)

章节来源
- [apps/web-antdv-next/src/api/core/auth.ts:1-52](file://apps/web-antdv-next/src/api/core/auth.ts#L1-L52)

### 认证状态管理（Store）
- 登录流程
  - 调用 loginApi 获取 accessToken
  - 并行获取用户信息与权限码，写入 UserStore 与 AccessStore
  - 根据 homePath 或默认首页跳转
- 退出登录
  - 调用 logoutApi，清理所有 Store，跳转登录页并携带当前路由

```mermaid
sequenceDiagram
participant Page as "页面"
participant AuthStore as "useAuthStore"
participant AuthAPI as "AuthApi"
participant Access as "AccessStore"
participant User as "UserStore"
Page->>AuthStore : authLogin(params)
AuthStore->>AuthAPI : loginApi(params)
AuthAPI-->>AuthStore : { accessToken }
AuthStore->>Access : setAccessToken
AuthStore->>AuthAPI : 并行获取用户信息/权限码
AuthAPI-->>AuthStore : 用户信息/权限码
AuthStore->>User : setUserInfo
AuthStore-->>Page : 登录完成
```

图表来源
- [apps/web-antdv-next/src/store/auth.ts:28-78](file://apps/web-antdv-next/src/store/auth.ts#L28-L78)

章节来源
- [apps/web-antdv-next/src/store/auth.ts:16-118](file://apps/web-antdv-next/src/store/auth.ts#L16-L118)

### API 模块组织与使用
- 统一导出
  - api/index.ts 导出 core 下的所有模块，便于上层按需引入
- 核心模块
  - core/index.ts 汇总导出 auth、menu、user 等核心模块
- 业务模块
  - 业务 API 按领域划分，建议遵循相同命名与导出规范，保持一致性

章节来源
- [apps/web-antdv-next/src/api/index.ts:1-2](file://apps/web-antdv-next/src/api/index.ts#L1-L2)
- [apps/web-antdv-next/src/api/core/index.ts:1-4](file://apps/web-antdv-next/src/api/core/index.ts#L1-L4)

### 典型 API 调用示例（方法与路径）
以下示例展示常见 HTTP 方法的调用方式，具体路径以实际后端定义为准。调用时请确保已正确设置 baseURL 与认证状态。

- GET 获取列表/详情
  - 示例路径：/users/{id}
  - 使用：requestClient.get('/users/1')
- POST 新增/登录
  - 示例路径：/auth/login
  - 使用：requestClient.post('/auth/login', payload)
- PUT 更新
  - 示例路径：/users/{id}
  - 使用：requestClient.put('/users/1', payload)
- DELETE 删除
  - 示例路径：/users/{id}
  - 使用：requestClient.delete('/users/1')

章节来源
- [apps/web-antdv-next/src/api/request.ts:24-114](file://apps/web-antdv-next/src/api/request.ts#L24-L114)
- [apps/web-antdv-next/src/api/core/auth.ts:24-26](file://apps/web-antdv-next/src/api/core/auth.ts#L24-L26)

## 依赖分析
- 外部依赖
  - @vben/request：提供 RequestClient 与拦截器基础设施
  - antdv-next：UI 组件库，用于消息与通知提示
  - pinia/vue-router：状态与路由管理
- 内部依赖
  - @vben/stores：AccessStore/UserStore 等全局状态
  - @vben/preferences：偏好配置（如启用刷新 Token、语言等）
  - @vben/hooks：环境配置读取（apiURL）

```mermaid
graph LR
Pkg["@vben/web-antdv-next/package.json"] --> Req["@vben/request"]
Pkg --> UI["antdv-next"]
Pkg --> Pinia["pinia"]
Pkg --> VR["vue-router"]
Pkg --> Hooks["@vben/hooks"]
Pkg --> Pref["@vben/preferences"]
Pkg --> Stores["@vben/stores"]
Req --> API["apps/web-antdv-next/src/api/request.ts"]
API --> AuthAPI["apps/web-antdv-next/src/api/core/auth.ts"]
API --> AuthStore["apps/web-antdv-next/src/store/auth.ts"]
```

图表来源
- [apps/web-antdv-next/package.json:28-49](file://apps/web-antdv-next/package.json#L28-L49)
- [apps/web-antdv-next/src/api/request.ts:1-19](file://apps/web-antdv-next/src/api/request.ts#L1-L19)
- [apps/web-antdv-next/src/api/core/auth.ts:1-1](file://apps/web-antdv-next/src/api/core/auth.ts#L1-L1)
- [apps/web-antdv-next/src/store/auth.ts:1-14](file://apps/web-antdv-next/src/store/auth.ts#L1-L14)

章节来源
- [apps/web-antdv-next/package.json:1-51](file://apps/web-antdv-next/package.json#L1-L51)

## 性能考虑
- 并行请求
  - 登录成功后并行获取用户信息与权限码，减少等待时间
- 请求头复用
  - 通过请求拦截器统一注入 Authorization，避免重复设置
- 响应标准化
  - 统一的响应结构简化上层处理逻辑，降低分支判断成本
- 刷新策略
  - 合理开启/关闭刷新 Token，避免频繁刷新导致的额外开销

章节来源
- [apps/web-antdv-next/src/store/auth.ts:43-46](file://apps/web-antdv-next/src/store/auth.ts#L43-L46)
- [apps/web-antdv-next/src/api/request.ts:64-92](file://apps/web-antdv-next/src/api/request.ts#L64-L92)

## 故障排查指南
- 认证失败/Token 过期
  - 现象：出现重新认证弹窗或被强制跳转登录
  - 处理：确认是否启用刷新 Token；若关闭，需引导用户重新登录
- 刷新 Token 失败
  - 现象：连续触发重新认证
  - 处理：检查 /auth/refresh 接口可用性与跨域配置；确认 withCredentials 设置
- 无错误信息提示
  - 现象：仅显示状态码提示
  - 处理：后端应返回 error 或 message 字段；前端已兜底使用状态码提示
- 语言与鉴权头缺失
  - 现象：接口返回语言不一致或未鉴权
  - 处理：确认请求拦截器已注入 Authorization 与 Accept-Language

章节来源
- [apps/web-antdv-next/src/api/request.ts:33-57](file://apps/web-antdv-next/src/api/request.ts#L33-L57)
- [apps/web-antdv-next/src/api/request.ts:95-104](file://apps/web-antdv-next/src/api/request.ts#L95-L104)
- [apps/web-antdv-next/src/api/request.ts:64-72](file://apps/web-antdv-next/src/api/request.ts#L64-L72)

## 结论
web-antdv-next 的 API 层通过统一的 RequestClient 与拦截器体系，实现了请求与响应的标准化、认证与错误处理的自动化，配合 Pinia Store 完成登录与状态管理。该设计具备良好的扩展性与可维护性，适合在多业务域中复用与演进。

## 附录
- 配置项参考
  - enableRefreshToken：是否启用刷新 Token
  - loginExpiredMode：登录过期弹窗模式
  - locale：请求语言头
  - baseURL：后端服务地址（由 useAppConfig 提供）
- 最佳实践
  - 所有受保护接口使用 requestClient，非受保护接口使用 baseRequestClient
  - 对并发请求使用 Promise.all 优化用户体验
  - 自定义错误提示时，优先使用后端返回的 error/message 字段