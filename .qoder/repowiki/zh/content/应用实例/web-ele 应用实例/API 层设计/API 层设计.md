# API 层设计

<cite>
**本文引用的文件**
- [apps/web-ele/src/api/request.ts](file://apps/web-ele/src/api/request.ts)
- [apps/web-ele/src/api/index.ts](file://apps/web-ele/src/api/index.ts)
- [apps/web-ele/src/api/core/index.ts](file://apps/web-ele/src/api/core/index.ts)
- [apps/web-ele/src/api/core/auth.ts](file://apps/web-ele/src/api/core/auth.ts)
- [apps/web-ele/src/store/auth.ts](file://apps/web-ele/src/store/auth.ts)
- [apps/web-ele/src/store/index.ts](file://apps/web-ele/src/store/index.ts)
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
本文件面向基于 Element Plus 的 web-ele 应用，系统性阐述其 API 层设计与实现。内容覆盖请求封装、响应处理、错误管理、认证与鉴权、请求/响应拦截器、租户多租户头注入、请求/响应加解密、以及典型业务 API 的组织方式。文档同时给出关键流程的时序图与类图，帮助读者快速理解并正确使用 API 层。

## 项目结构
web-ele 的 API 层采用“请求客户端 + 命名空间 API + Pinia Store”的分层组织方式：
- 请求客户端：统一在 request.ts 中创建与配置，内置请求/响应拦截器、认证刷新、加解密等能力。
- 命名空间 API：按领域拆分（如 core、ai、crm、erp 等），每个领域以命名空间导出接口定义与具体方法。
- Store：封装登录、登出、用户信息拉取等业务状态与流程控制。

```mermaid
graph TB
subgraph "应用层"
UI["页面/组件"]
Store["Pinia Store<br/>useAuthStore"]
end
subgraph "API 层"
NSAuth["命名空间 API<br/>AuthApi / 其他领域API"]
Req["请求客户端<br/>requestClient/baseRequestClient"]
end
subgraph "基础设施"
Interceptors["拦截器链<br/>请求/响应/认证/错误"]
Crypto["加解密工具"]
Access["访问态/租户头"]
end
UI --> Store
Store --> NSAuth
NSAuth --> Req
Req --> Interceptors
Interceptors --> Crypto
Interceptors --> Access
```

图表来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)

章节来源
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/index.ts:1-2](file://apps/web-ele/src/api/index.ts#L1-L2)
- [apps/web-ele/src/api/core/index.ts:1-2](file://apps/web-ele/src/api/core/index.ts#L1-L2)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/store/index.ts:1-2](file://apps/web-ele/src/store/index.ts#L1-L2)

## 核心组件
- 请求客户端与拦截器
  - 创建两个客户端：requestClient（带默认响应解析与错误处理）、baseRequestClient（用于不走默认解析或加密场景）。
  - 请求拦截器负责注入认证头、语言头、租户头、访问租户头，以及按需对请求体进行加密。
  - 响应拦截器负责对响应体进行解密、统一响应结构解析、认证刷新与错误提示。
- 认证与刷新
  - 支持刷新令牌与重新认证；当刷新失败或令牌无效时，触发登出或弹窗提醒。
- 加解密
  - 基于配置决定是否对请求/响应进行加解密，并自动设置加密头。
- Store 集成
  - useAuthStore 将登录、登出、用户信息拉取等流程与 API 层对接，统一状态管理。

章节来源
- [apps/web-ele/src/api/request.ts:27-169](file://apps/web-ele/src/api/request.ts#L27-L169)
- [apps/web-ele/src/api/core/auth.ts:65-92](file://apps/web-ele/src/api/core/auth.ts#L65-L92)
- [apps/web-ele/src/store/auth.ts:25-157](file://apps/web-ele/src/store/auth.ts#L25-L157)

## 架构总览
下图展示了从页面到 API 层的整体调用路径与拦截器链路：

```mermaid
sequenceDiagram
participant View as "页面/组件"
participant Store as "useAuthStore"
participant API as "AuthApi 方法"
participant Client as "requestClient/baseRequestClient"
participant Inter as "拦截器链"
participant Srv as "后端服务"
View->>Store : 触发登录/登出/获取权限
Store->>API : 调用具体 API 方法
API->>Client : 发起 HTTP 请求
Client->>Inter : 请求拦截器注入头/加解密
Inter->>Srv : 发送请求
Srv-->>Inter : 返回响应
Inter-->>Client : 响应拦截器解密/统一解析/错误处理
Client-->>API : 返回标准化结果
API-->>Store : 返回数据/错误
Store-->>View : 更新状态并导航
```

图表来源
- [apps/web-ele/src/store/auth.ts:39-108](file://apps/web-ele/src/store/auth.ts#L39-L108)
- [apps/web-ele/src/api/core/auth.ts:65-92](file://apps/web-ele/src/api/core/auth.ts#L65-L92)
- [apps/web-ele/src/api/request.ts:74-166](file://apps/web-ele/src/api/request.ts#L74-L166)

## 详细组件分析

### 请求客户端与拦截器
- 客户端创建
  - requestClient：默认开启“仅返回 data”模式，内置响应解析与错误提示。
  - baseRequestClient：不带默认解析，用于无需统一结构的场景（如上传、下载）。
- 请求拦截器
  - 注入 Authorization、Accept-Language、tenant-id、visit-tenant-id。
  - 条件加密：当请求头标记 isEncrypt 时，对请求体进行加密并设置加密头。
- 响应拦截器
  - 解密：若响应头显示已加密，对字符串响应体进行解密。
  - 统一解析：按 code/data 字段解析，successCode=0 表示成功。
  - 认证刷新：当检测到令牌失效，尝试刷新并重试；失败则触发重新认证。
  - 错误提示：兜底错误消息，优先使用后端返回的 error/message/msg。
- 重新认证与刷新
  - doRefreshToken：调用刷新接口更新 accessToken。
  - doReAuthenticate：根据配置决定弹窗或直接登出。

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入认证/语言/租户头"]
AddHeaders --> EncryptCheck{"请求头标记加密?"}
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> DecryptCheck{"响应头标记加密?"}
DecryptCheck --> |是| DecryptResp["解密响应体"]
DecryptCheck --> |否| ParseResp["统一解析 code/data"]
DecryptResp --> ParseResp
ParseResp --> AuthOK{"令牌有效?"}
AuthOK --> |是| Done["返回数据"]
AuthOK --> |否| Refresh["尝试刷新令牌"]
Refresh --> RefreshOK{"刷新成功?"}
RefreshOK --> |是| Retry["重试原请求"]
RefreshOK --> |否| ReAuth["重新认证(登出/弹窗)"]
Retry --> Done
ReAuth --> Done
```

图表来源
- [apps/web-ele/src/api/request.ts:74-166](file://apps/web-ele/src/api/request.ts#L74-L166)

章节来源
- [apps/web-ele/src/api/request.ts:27-169](file://apps/web-ele/src/api/request.ts#L27-L169)

### 认证与权限 API（命名空间）
- 命名空间：AuthApi
  - 定义登录、刷新、登出、权限信息、租户、短信验证码、社交登录等接口的参数与返回类型。
- 方法示例
  - 登录：loginApi
  - 刷新令牌：refreshTokenApi
  - 登出：logoutApi
  - 获取权限信息：getAuthPermissionInfoApi
  - 获取租户列表/按网站查询租户：getTenantSimpleList/getTenantByWebsite
  - 验证码：getCaptcha/checkCaptcha
  - 短信登录/注册/重置密码：sendSmsCode/smsLogin/register/smsResetPassword
  - 社交授权与登录：socialAuthRedirect/socialLogin

```mermaid
classDiagram
class AuthApi {
+LoginParams
+LoginResult
+TenantResult
+SmsCodeParams
+SmsLoginParams
+RegisterParams
+ResetPasswordParams
+SocialLoginParams
}
class AuthMethods {
+loginApi(data)
+refreshTokenApi(refreshToken)
+logoutApi(accessToken)
+getAuthPermissionInfoApi()
+getTenantSimpleList()
+getTenantByWebsite(website)
+getCaptcha(data)
+checkCaptcha(data)
+sendSmsCode(params)
+smsLogin(params)
+register(params)
+smsResetPassword(params)
+socialAuthRedirect(type, redirectUri)
+socialLogin(params)
}
AuthMethods --> AuthApi : "使用类型定义"
```

图表来源
- [apps/web-ele/src/api/core/auth.ts:5-162](file://apps/web-ele/src/api/core/auth.ts#L5-L162)

章节来源
- [apps/web-ele/src/api/core/auth.ts:5-162](file://apps/web-ele/src/api/core/auth.ts#L5-L162)

### Store 与认证流程
- useAuthStore
  - authLogin：根据登录类型（用户名/手机/注册/社交）调用对应 API，成功后写入访问态与用户信息，执行导航或回调。
  - logout：调用后端登出接口，清理所有 store，跳转登录页。
  - fetchUserInfo：拉取权限信息并填充 userStore/accessStore。
- 与 API 的协作
  - 直接调用 AuthApi 方法，确保请求头与拦截器生效。
  - 登录成功后，后续业务 API 自动携带认证头。

```mermaid
sequenceDiagram
participant UI as "页面"
participant Store as "useAuthStore"
participant AuthAPI as "AuthApi"
participant Req as "requestClient"
participant Srv as "后端"
UI->>Store : 触发登录
Store->>AuthAPI : loginApi/smsLogin/register/socialLogin
AuthAPI->>Req : post(...)
Req->>Srv : 发送请求(含Authorization/租户头)
Srv-->>Req : 返回登录结果
Req-->>AuthAPI : 标准化响应
AuthAPI-->>Store : 返回accessToken/refreshToken
Store->>Store : setAccessToken/setRefreshToken
Store->>AuthAPI : getAuthPermissionInfoApi()
AuthAPI->>Req : get(...)
Req-->>AuthAPI : 权限信息
AuthAPI-->>Store : 用户/角色/菜单/权限
Store-->>UI : 导航/通知
```

图表来源
- [apps/web-ele/src/store/auth.ts:39-108](file://apps/web-ele/src/store/auth.ts#L39-L108)
- [apps/web-ele/src/api/core/auth.ts:65-99](file://apps/web-ele/src/api/core/auth.ts#L65-L99)

章节来源
- [apps/web-ele/src/store/auth.ts:25-157](file://apps/web-ele/src/store/auth.ts#L25-L157)

### API 模块组织
- 核心 API（core）
  - 包含认证相关接口，位于 core/auth.ts。
  - 通过 core/index.ts 统一导出。
- 业务 API（按领域划分）
  - 代码库中存在 ai、bpm、crm、erp、infra、mall、member、mp、pay、system 等目录，体现按业务域划分的 API 组织方式。
  - 本仓库示例重点展示 core 领域的认证 API。
- 入口导出
  - api/index.ts 对外统一导出核心 API，便于上层按需引入。

章节来源
- [apps/web-ele/src/api/index.ts:1-2](file://apps/web-ele/src/api/index.ts#L1-L2)
- [apps/web-ele/src/api/core/index.ts:1-2](file://apps/web-ele/src/api/core/index.ts#L1-L2)

## 依赖分析
- 组件耦合
  - API 方法依赖 requestClient/baseRequestClient，间接依赖拦截器链。
  - Store 依赖 API 方法与访问态/用户态 store。
- 外部依赖
  - @vben/request 提供 RequestClient 与标准拦截器工厂。
  - Element Plus 的消息与通知组件用于错误提示。
  - @vben/stores/@vben/preferences/@vben/hooks 等提供访问态、偏好设置与环境配置。
- 循环依赖
  - 通过命名空间与独立文件组织，避免了 API 与 Store 的循环导入。

```mermaid
graph LR
Store["useAuthStore"] --> API["AuthApi 方法"]
API --> Client["requestClient/baseRequestClient"]
Client --> Inter["拦截器链"]
Inter --> Crypto["加解密工具"]
Inter --> Access["访问态/租户头"]
Store --> Access
```

图表来源
- [apps/web-ele/src/store/auth.ts:15-24](file://apps/web-ele/src/store/auth.ts#L15-L24)
- [apps/web-ele/src/api/core/auth.ts:3](file://apps/web-ele/src/api/core/auth.ts#L3)
- [apps/web-ele/src/api/request.ts:8-19](file://apps/web-ele/src/api/request.ts#L8-L19)

章节来源
- [apps/web-ele/src/store/auth.ts:15-24](file://apps/web-ele/src/store/auth.ts#L15-L24)
- [apps/web-ele/src/api/core/auth.ts:3](file://apps/web-ele/src/api/core/auth.ts#L3)
- [apps/web-ele/src/api/request.ts:8-19](file://apps/web-ele/src/api/request.ts#L8-L19)

## 性能考虑
- 请求头最小化：仅在必要时添加租户头与访问租户头，减少冗余字段。
- 加解密按需：通过 isEncrypt 控制，避免对非敏感数据进行加解密。
- 统一响应解析：减少前端对不同响应结构的适配成本，提升稳定性。
- 刷新策略：启用刷新令牌时，优先尝试刷新再重新认证，降低用户感知。
- 错误提示去重：针对 401 等关键错误避免重复提示，减少 UI 干扰。

## 故障排查指南
- 401 未认证/令牌过期
  - 现象：出现未认证提示或被强制登出。
  - 排查：确认请求头 Authorization 是否正确；检查刷新令牌开关；查看刷新流程是否成功。
- 响应解密失败
  - 现象：解密异常或报错。
  - 排查：确认响应头加密标识；核对后端加密配置；检查响应体类型。
- 登录后仍提示未登录
  - 现象：登录成功但后续接口仍 401。
  - 排查：确认登录成功后是否正确设置了访问令牌；检查拦截器是否注入了 Authorization。
- 错误提示过多
  - 现象：同一错误反复提示。
  - 排查：检查错误拦截器逻辑，避免对 401 等关键错误重复提示。

章节来源
- [apps/web-ele/src/api/request.ts:152-166](file://apps/web-ele/src/api/request.ts#L152-L166)
- [apps/web-ele/src/store/auth.ts:110-131](file://apps/web-ele/src/store/auth.ts#L110-L131)

## 结论
web-ele 的 API 层通过统一的请求客户端与拦截器链，实现了认证、加解密、统一响应解析与错误处理的一体化设计。结合命名空间 API 与 Pinia Store，既保证了代码的可维护性，也提升了开发效率。建议在新增业务 API 时遵循现有命名空间与拦截器约定，确保一致的用户体验与安全性。

## 附录

### API 使用示例（步骤说明）
- 登录
  - 步骤：调用 loginApi/smsLogin/register/socialLogin → 成功后设置访问令牌 → 拉取权限信息 → 导航。
  - 参考路径：[apps/web-ele/src/store/auth.ts:39-108](file://apps/web-ele/src/store/auth.ts#L39-L108)、[apps/web-ele/src/api/core/auth.ts:65-92](file://apps/web-ele/src/api/core/auth.ts#L65-L92)
- 刷新令牌
  - 步骤：在认证拦截器中触发 → 调用 refreshTokenApi → 更新访问令牌 → 重试原请求。
  - 参考路径：[apps/web-ele/src/api/request.ts:54-68](file://apps/web-ele/src/api/request.ts#L54-L68)、[apps/web-ele/src/api/core/auth.ts:74-79](file://apps/web-ele/src/api/core/auth.ts#L74-L79)
- 获取权限信息
  - 步骤：调用 getAuthPermissionInfoApi → 填充用户/角色/菜单/权限。
  - 参考路径：[apps/web-ele/src/api/core/auth.ts:94-99](file://apps/web-ele/src/api/core/auth.ts#L94-L99)、[apps/web-ele/src/store/auth.ts:133-144](file://apps/web-ele/src/store/auth.ts#L133-L144)
- 登出
  - 步骤：调用 logoutApi → 清理所有 store → 跳转登录页。
  - 参考路径：[apps/web-ele/src/api/core/auth.ts:82-92](file://apps/web-ele/src/api/core/auth.ts#L82-L92)、[apps/web-ele/src/store/auth.ts:110-131](file://apps/web-ele/src/store/auth.ts#L110-L131)