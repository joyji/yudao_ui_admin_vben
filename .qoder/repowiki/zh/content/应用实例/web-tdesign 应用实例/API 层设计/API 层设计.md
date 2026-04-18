# API 层设计

<cite>
**本文引用的文件**
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/api/index.ts](file://apps/web-tdesign/src/api/index.ts)
- [apps/web-tdesign/src/api/core/index.ts](file://apps/web-tdesign/src/api/core/index.ts)
- [apps/web-tdesign/src/api/core/auth.ts](file://apps/web-tdesign/src/api/core/auth.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/router/guard.ts](file://apps/web-tdesign/src/router/guard.ts)
- [apps/web-tdesign/src/router/access.ts](file://apps/web-tdesign/src/router/access.ts)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本文件系统性阐述 web-tdesign 应用的 API 层设计，覆盖架构与职责划分、请求拦截器与响应处理机制、TDesign 特定集成方式（含错误提示与加载状态）、认证与权限控制、API 版本管理策略、调用示例与最佳实践，以及网络优化、缓存与离线处理建议。目标是帮助开发者快速理解并正确使用 API 层，同时为维护与扩展提供清晰指引。

## 项目结构
web-tdesign 的 API 层位于应用源码目录下，采用“按领域分层 + 适配器”的组织方式：
- 请求客户端与拦截器集中于 request.ts，统一处理认证、语言、租户、加解密、响应格式与错误提示。
- API 方法按领域拆分，如 core、infra、system 等；当前示例聚焦 core/auth.ts 的认证相关接口。
- 认证状态与用户信息由 Pinia Store 管理，并与路由守卫协作实现权限拦截与菜单生成。
- 路由守卫负责在访问受控页面前拉取用户信息、生成可访问菜单与路由，并处理加载态与跳转逻辑。

```mermaid
graph TB
subgraph "API 层"
REQ["请求客户端<br/>apps/web-tdesign/src/api/request.ts"]
CORE_AUTH["认证 API<br/>apps/web-tdesign/src/api/core/auth.ts"]
end
subgraph "状态与路由"
STORE_AUTH["认证 Store<br/>apps/web-tdesign/src/store/auth.ts"]
ROUTE_GUARD["路由守卫<br/>apps/web-tdesign/src/router/guard.ts"]
ACCESS_GEN["权限生成器<br/>apps/web-tdesign/src/router/access.ts"]
end
CLIENT["TDesign 组件/视图"] --> REQ
REQ --> CORE_AUTH
STORE_AUTH --> CORE_AUTH
ROUTE_GUARD --> STORE_AUTH
ROUTE_GUARD --> ACCESS_GEN
```

图表来源
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)
- [apps/web-tdesign/src/api/core/auth.ts:1-162](file://apps/web-tdesign/src/api/core/auth.ts#L1-L162)
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)

章节来源
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)
- [apps/web-tdesign/src/api/core/auth.ts:1-162](file://apps/web-tdesign/src/api/core/auth.ts#L1-L162)
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)

## 核心组件
- 请求客户端与拦截器
  - 统一基地址、请求头注入（认证、语言、租户、访问租户）。
  - 响应解密、默认数据结构规整、认证失效处理与刷新令牌、通用错误提示。
  - 支持按接口开关请求加密与响应解密。
- 认证 API
  - 登录、刷新 Token、登出、权限信息、租户、验证码、短信登录、注册、社交登录等。
- 认证 Store
  - 封装登录流程、拉取用户信息、设置用户与权限数据、登出与路由跳转。
- 路由守卫与权限生成
  - 在访问受控路由前校验 Token、拉取用户信息、生成可访问菜单与路由、处理加载态与跳转。

章节来源
- [apps/web-tdesign/src/api/request.ts:26-169](file://apps/web-tdesign/src/api/request.ts#L26-L169)
- [apps/web-tdesign/src/api/core/auth.ts:66-161](file://apps/web-tdesign/src/api/core/auth.ts#L66-L161)
- [apps/web-tdesign/src/store/auth.ts:25-160](file://apps/web-tdesign/src/store/auth.ts#L25-L160)
- [apps/web-tdesign/src/router/guard.ts:50-141](file://apps/web-tdesign/src/router/guard.ts#L50-L141)
- [apps/web-tdesign/src/router/access.ts:16-39](file://apps/web-tdesign/src/router/access.ts#L16-L39)

## 架构总览
API 层围绕“请求客户端 + 领域 API + 状态与路由”协同工作：
- 请求客户端负责横切能力（认证、语言、租户、加解密、响应规整、错误提示）。
- 领域 API 将业务语义封装为方法，供 Store 与视图调用。
- Store 负责登录、登出、用户信息与权限数据的持久化与派发。
- 路由守卫在访问受控页面前完成权限检查、菜单生成与跳转。

```mermaid
sequenceDiagram
participant View as "视图/组件"
participant Store as "认证 Store"
participant Req as "请求客户端"
participant API as "认证 API"
participant Srv as "后端服务"
View->>Store : 触发登录/登出/获取权限
Store->>API : 调用具体 API 方法
API->>Req : 发起 HTTP 请求
Req->>Srv : 携带认证/语言/租户/加密头
Srv-->>Req : 返回响应可能含加密体
Req->>Req : 解密响应/规整数据/认证刷新/错误提示
Req-->>API : 返回标准化结果
API-->>Store : 返回结果
Store-->>View : 更新状态并触发 UI 更新
```

图表来源
- [apps/web-tdesign/src/api/request.ts:74-166](file://apps/web-tdesign/src/api/request.ts#L74-L166)
- [apps/web-tdesign/src/api/core/auth.ts:66-98](file://apps/web-tdesign/src/api/core/auth.ts#L66-L98)
- [apps/web-tdesign/src/store/auth.ts:39-106](file://apps/web-tdesign/src/store/auth.ts#L39-L106)

## 详细组件分析

### 请求客户端与拦截器
- 基础配置
  - 基地址来自应用配置，支持多环境。
  - 提供两个客户端实例：requestClient（默认响应规整 + 错误提示 + 认证刷新）与 baseRequestClient（仅注入租户头）。
- 请求拦截器
  - 注入 Authorization、Accept-Language、tenant-id、visit-tenant-id。
  - 支持按接口开启请求加密，加密头与密文由工具生成。
- 响应拦截器
  - 响应解密：根据加密头自动解密字符串响应体。
  - 默认响应规整：将后端返回的 code/data 结构映射为统一的成功/失败语义。
  - 认证刷新：当响应指示认证异常时，尝试刷新 Token 并重试；失败则触发重新认证流程。
  - 通用错误提示：兜底错误处理，优先从响应体提取错误消息，避免 401 重复提示。
- 重新认证与刷新 Token
  - 无可用刷新 Token 时抛出异常，触发重新认证（弹窗或强制登出）。
  - 成功刷新后写入新 Token 并继续原请求。

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入请求头<br/>Authorization/Locale/Tenant"]
AddHeaders --> EncryptCheck{"是否启用加密？"}
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> DecryptCheck{"响应是否加密？"}
DecryptCheck --> |是| DecryptResp["解密响应体"]
DecryptCheck --> |否| Normalize["规整响应结构"]
DecryptResp --> Normalize
Normalize --> AuthCheck{"认证是否有效？"}
AuthCheck --> |否| Refresh["刷新 Token 或重新认证"]
AuthCheck --> |是| ErrorCheck{"是否存在业务错误？"}
Refresh --> SendReq
ErrorCheck --> |是| Toast["错误提示"]
ErrorCheck --> |否| Done(["返回数据"])
Toast --> Done
```

图表来源
- [apps/web-tdesign/src/api/request.ts:74-166](file://apps/web-tdesign/src/api/request.ts#L74-L166)

章节来源
- [apps/web-tdesign/src/api/request.ts:22-169](file://apps/web-tdesign/src/api/request.ts#L22-L169)

### 认证 API 与 Store 协作
- 认证 API
  - 登录、刷新 Token、登出、获取权限信息、租户列表、验证码、短信登录、注册、社交登录等。
  - 针对不同登录方式（用户名、手机、注册、社交）统一入口，内部根据类型选择对应 API。
- 认证 Store
  - 登录流程：根据类型调用对应 API，成功后写入 Token，拉取用户信息并设置菜单与权限，最后跳转首页或回调。
  - 登出流程：携带当前 Token 调用后端登出接口，清理所有 Store，跳转登录页并携带当前路由以便登录后回跳。
  - 用户信息：统一从后端获取权限信息，填充用户、角色、菜单与权限码。

```mermaid
sequenceDiagram
participant View as "视图/组件"
participant Store as "认证 Store"
participant API as "认证 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
View->>Store : 触发登录(type, params, onSuccess)
Store->>API : 根据类型调用对应登录 API
API->>Req : post(..., { isEncrypt : false })
Req->>Srv : 发送登录请求
Srv-->>Req : 返回 { accessToken, refreshToken }
Req-->>API : 返回登录结果
API-->>Store : 返回结果
Store->>Req : 获取权限信息
Req->>Srv : 拉取权限信息
Srv-->>Req : 返回权限信息
Req-->>Store : 返回权限信息
Store->>Store : 设置用户/角色/菜单/权限
Store-->>View : 完成登录并跳转
```

图表来源
- [apps/web-tdesign/src/api/core/auth.ts:66-98](file://apps/web-tdesign/src/api/core/auth.ts#L66-L98)
- [apps/web-tdesign/src/store/auth.ts:39-106](file://apps/web-tdesign/src/store/auth.ts#L39-L106)

章节来源
- [apps/web-tdesign/src/api/core/auth.ts:66-161](file://apps/web-tdesign/src/api/core/auth.ts#L66-L161)
- [apps/web-tdesign/src/store/auth.ts:25-160](file://apps/web-tdesign/src/store/auth.ts#L25-L160)

### 路由守卫与权限控制
- 通用守卫
  - 控制页面加载进度条与已加载页面标记。
- 访问守卫
  - 校验基础路由（无需权限）与忽略访问控制的路由。
  - 无 Token 且非忽略访问时，重定向至登录页并携带回跳路径。
  - 已生成动态路由则放行；否则拉取用户信息、生成可访问菜单与路由、写入状态并回跳。
  - 字典数据异步预加载，不阻塞路由生成。

```mermaid
flowchart TD
Enter(["进入受控路由"]) --> CheckBase["是否基础路由/忽略访问？"]
CheckBase --> |是| Allow1["放行"]
CheckBase --> |否| CheckToken["是否存在 AccessToken？"]
CheckToken --> |否| Redirect["重定向到登录页并携带回跳路径"]
CheckToken --> |是| CheckGen["是否已生成动态路由？"]
CheckGen --> |是| Allow2["放行"]
CheckGen --> |否| LoadUser["拉取用户信息/角色"]
LoadUser --> GenAccess["生成可访问菜单与路由"]
GenAccess --> SaveState["保存菜单/路由/已生成标志"]
SaveState --> RedirectBack["计算回跳路径并替换导航"]
```

图表来源
- [apps/web-tdesign/src/router/guard.ts:50-141](file://apps/web-tdesign/src/router/guard.ts#L50-L141)
- [apps/web-tdesign/src/router/access.ts:16-39](file://apps/web-tdesign/src/router/access.ts#L16-L39)

章节来源
- [apps/web-tdesign/src/router/guard.ts:20-141](file://apps/web-tdesign/src/router/guard.ts#L20-L141)
- [apps/web-tdesign/src/router/access.ts:16-39](file://apps/web-tdesign/src/router/access.ts#L16-L39)

## 依赖关系分析
- request.ts 依赖：
  - 应用配置与偏好设置（环境变量、登录过期模式、是否启用刷新 Token、默认首页等）。
  - 访问状态 Store（Token、租户 ID、访问租户 ID）。
  - 认证 API（刷新 Token）。
  - 加解密工具（请求/响应加解密）。
  - TDesign 适配的消息组件（错误提示）。
- core/auth.ts 依赖：
  - requestClient/baseRequestClient。
  - 类型定义（登录参数、结果、租户结果、短信验证码等）。
- store/auth.ts 依赖：
  - 认证 API（登录、登出、获取权限信息、短信登录、注册、社交登录）。
  - 访问状态 Store、用户 Store、路由。
  - TDesign 通知组件（登录成功提示）。
- router/guard.ts 依赖：
  - 访问状态 Store、用户 Store、字典 Store、认证 Store。
  - 权限生成器 access.ts。
  - 路由表与常量（登录路径、核心路由名）。
- router/access.ts 依赖：
  - 权限生成工具 generateAccessible。
  - 布局与视图组件映射。

```mermaid
graph LR
REQ["request.ts"] --> |使用| ACCESS["useAccessStore"]
REQ --> |使用| AUTH_API["core/auth.ts"]
REQ --> |使用| ENCRYPT["加密工具"]
REQ --> |使用| PREF["preferences"]
AUTH_STORE["store/auth.ts"] --> |调用| AUTH_API
AUTH_STORE --> |使用| ACCESS
AUTH_STORE --> |使用| USER_STORE["useUserStore"]
AUTH_STORE --> |使用| ROUTER["vue-router"]
ROUTE_GUARD["router/guard.ts"] --> |使用| ACCESS
ROUTE_GUARD --> |使用| USER_STORE
ROUTE_GUARD --> |使用| DICT_STORE["useDictStore"]
ROUTE_GUARD --> |使用| AUTH_STORE
ROUTE_GUARD --> |调用| ACCESS_GEN["router/access.ts"]
ACCESS_GEN --> |使用| ACCESS
ACCESS_GEN --> |使用| LAYOUTS["布局/视图映射"]
```

图表来源
- [apps/web-tdesign/src/api/request.ts:6-18](file://apps/web-tdesign/src/api/request.ts#L6-L18)
- [apps/web-tdesign/src/api/core/auth.ts:3-3](file://apps/web-tdesign/src/api/core/auth.ts#L3-L3)
- [apps/web-tdesign/src/store/auth.ts:10-23](file://apps/web-tdesign/src/store/auth.ts#L10-L23)
- [apps/web-tdesign/src/router/guard.ts:6-12](file://apps/web-tdesign/src/router/guard.ts#L6-L12)
- [apps/web-tdesign/src/router/access.ts:7-12](file://apps/web-tdesign/src/router/access.ts#L7-L12)

章节来源
- [apps/web-tdesign/src/api/request.ts:6-18](file://apps/web-tdesign/src/api/request.ts#L6-L18)
- [apps/web-tdesign/src/api/core/auth.ts:3-3](file://apps/web-tdesign/src/api/core/auth.ts#L3-L3)
- [apps/web-tdesign/src/store/auth.ts:10-23](file://apps/web-tdesign/src/store/auth.ts#L10-L23)
- [apps/web-tdesign/src/router/guard.ts:6-12](file://apps/web-tdesign/src/router/guard.ts#L6-L12)
- [apps/web-tdesign/src/router/access.ts:7-12](file://apps/web-tdesign/src/router/access.ts#L7-L12)

## 性能考虑
- 请求合并与并发控制
  - 对于频繁触发但互斥的请求（如权限信息拉取），建议在 Store 中引入去重与缓存策略，避免重复并发请求。
- 响应缓存
  - 对只读、低频变更的数据（如字典、租户列表），可在 Store 中增加内存缓存与失效策略，减少网络往返。
- 加载状态管理
  - 使用统一的加载状态（如登录 Loading）与进度条，避免重复渲染与闪烁。
- 网络优化
  - 合理使用请求加密与响应解密，避免对大体量明文传输造成性能损耗。
  - 对长列表与分页场景，结合服务端分页与本地虚拟滚动，降低首屏压力。
- 离线处理
  - 对关键写操作（如提交表单）建议引入本地队列与重试机制，结合 Token 刷新后批量同步。
  - 对只读数据，可采用浏览器缓存或 IndexedDB 存储，提升离线可用性。

## 故障排查指南
- 401 未认证/过期
  - 现象：出现“账号未登录”提示或自动跳转登录。
  - 排查：确认 Access Token 是否存在且未过期；若启用刷新 Token，检查刷新接口是否返回新 Token；必要时触发重新认证流程。
- 刷新 Token 失败
  - 现象：认证刷新失败，触发重新认证。
  - 排查：检查刷新接口返回体与格式；确认刷新 Token 是否有效；核对客户端刷新逻辑与服务端签名/时效策略。
- 响应解密失败
  - 现象：解密报错或返回空数据。
  - 排查：确认响应头中的加密标识；检查服务端是否正确返回加密字符串；核对本地加解密密钥与算法。
- 错误提示重复
  - 现象：同一错误多次提示。
  - 排查：确认错误拦截器逻辑，避免 401 场景重复提示；确保兜底错误消息来源一致。
- 登录后无法跳转
  - 现象：登录成功但未回到目标页。
  - 排查：检查路由守卫中的回跳路径解析与 replace 导航；确认用户首页路径与默认首页配置。

章节来源
- [apps/web-tdesign/src/api/request.ts:35-67](file://apps/web-tdesign/src/api/request.ts#L35-L67)
- [apps/web-tdesign/src/api/request.ts:151-166](file://apps/web-tdesign/src/api/request.ts#L151-L166)
- [apps/web-tdesign/src/store/auth.ts:112-133](file://apps/web-tdesign/src/store/auth.ts#L112-L133)
- [apps/web-tdesign/src/router/guard.ts:120-140](file://apps/web-tdesign/src/router/guard.ts#L120-L140)

## 结论
web-tdesign 的 API 层通过统一的请求客户端与拦截器，实现了认证、语言、租户、加解密、响应规整与错误提示的横切能力；配合领域 API 与 Store 的职责分离，使认证流程清晰可控；路由守卫与权限生成器确保了访问安全与菜单一致性。整体设计具备良好的扩展性与可维护性，适合在复杂业务场景中持续演进。

## 附录

### API 调用示例（在 TDesign 组件中使用）
- 登录
  - 步骤：收集登录参数 → 调用认证 Store 的登录方法 → 成功后拉取用户信息并跳转。
  - 参考路径：
    - [apps/web-tdesign/src/store/auth.ts:39-106](file://apps/web-tdesign/src/store/auth.ts#L39-L106)
    - [apps/web-tdesign/src/api/core/auth.ts:66-72](file://apps/web-tdesign/src/api/core/auth.ts#L66-L72)
- 获取权限信息
  - 步骤：在路由守卫中拉取 → 写入用户与权限 Store → 生成可访问菜单与路由。
  - 参考路径：
    - [apps/web-tdesign/src/store/auth.ts:135-147](file://apps/web-tdesign/src/store/auth.ts#L135-L147)
    - [apps/web-tdesign/src/router/guard.ts:100-125](file://apps/web-tdesign/src/router/guard.ts#L100-L125)
- 登出
  - 步骤：携带当前 Token 调用登出接口 → 清理所有 Store → 跳转登录页。
  - 参考路径：
    - [apps/web-tdesign/src/store/auth.ts:112-133](file://apps/web-tdesign/src/store/auth.ts#L112-L133)
    - [apps/web-tdesign/src/api/core/auth.ts:82-92](file://apps/web-tdesign/src/api/core/auth.ts#L82-L92)

### 认证与权限控制要点
- 认证机制
  - 请求头注入 Bearer Token；支持刷新 Token 与重新认证。
  - 登录成功后写入 Token 并拉取用户信息。
- 权限控制
  - 路由守卫在访问受控页面前生成可访问菜单与路由；忽略访问与基础路由不受限制。
  - 用户信息与角色用于生成菜单与路由，权限码用于按钮级控制。

章节来源
- [apps/web-tdesign/src/api/request.ts:74-148](file://apps/web-tdesign/src/api/request.ts#L74-L148)
- [apps/web-tdesign/src/store/auth.ts:39-106](file://apps/web-tdesign/src/store/auth.ts#L39-L106)
- [apps/web-tdesign/src/router/guard.ts:50-141](file://apps/web-tdesign/src/router/guard.ts#L50-L141)
- [apps/web-tdesign/src/router/access.ts:16-39](file://apps/web-tdesign/src/router/access.ts#L16-L39)