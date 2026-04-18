# API 层设计

<cite>
**本文引用的文件**
- [apps/web-naive/src/api/index.ts](file://apps/web-naive/src/api/index.ts)
- [apps/web-naive/src/api/request.ts](file://apps/web-naive/src/api/request.ts)
- [apps/web-naive/src/api/core/index.ts](file://apps/web-naive/src/api/core/index.ts)
- [apps/web-naive/src/api/core/auth.ts](file://apps/web-naive/src/api/core/auth.ts)
- [apps/web-naive/src/store/auth.ts](file://apps/web-naive/src/store/auth.ts)
- [apps/web-naive/src/store/index.ts](file://apps/web-naive/src/store/index.ts)
- [apps/web-naive/src/adapter/component/index.ts](file://apps/web-naive/src/adapter/component/index.ts)
- [apps/web-naive/src/adapter/form.ts](file://apps/web-naive/src/adapter/form.ts)
- [apps/web-naive/src/adapter/vxe-table.ts](file://apps/web-naive/src/adapter/vxe-table.ts)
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
本文件面向基于 Naive UI 的 web-naive 应用，系统性阐述其 API 层设计与实现，覆盖请求封装、响应处理、错误管理、认证流程、拦截器配置、数据加解密策略以及与后端服务的交互模式与数据格式规范。文档同时给出 API 模块的组织结构（核心 API、业务 API、基础设施 API）与典型使用示例，帮助开发者快速理解与高效集成。

## 项目结构
web-naive 应用的 API 层位于应用源码的 api 目录下，采用“按领域分层 + 统一请求客户端”的组织方式：
- 核心 API：统一的认证与基础能力（如登录、登出、刷新 Token、权限信息等）
- 业务 API：按业务域划分（如 CRM、ERP、系统管理等），在实际工程中以子目录体现
- 基础设施 API：与系统运行相关的能力（如配置、文件、作业等）

请求层通过一个统一的请求客户端对所有业务请求进行封装，内置请求头注入、租户隔离、加解密、响应标准化与错误处理等横切能力。

```mermaid
graph TB
subgraph "API 层"
A["api/index.ts<br/>导出核心 API"]
B["api/request.ts<br/>统一请求客户端与拦截器"]
C["api/core/index.ts<br/>核心 API 导出入口"]
D["api/core/auth.ts<br/>认证相关接口"]
end
subgraph "状态与适配"
E["store/auth.ts<br/>认证状态与登录流程"]
F["adapter/form.ts<br/>表单规则与组件映射"]
G["adapter/vxe-table.ts<br/>表格渲染与格式化"]
H["adapter/component/index.ts<br/>Naive UI 组件适配"]
end
A --> C
C --> D
B --> D
E --> D
E --> B
F --> H
G --> H
```

图表来源
- [apps/web-naive/src/api/index.ts:1-2](file://apps/web-naive/src/api/index.ts#L1-L2)
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)
- [apps/web-naive/src/api/core/index.ts:1-2](file://apps/web-naive/src/api/core/index.ts#L1-L2)
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)

章节来源
- [apps/web-naive/src/api/index.ts:1-2](file://apps/web-naive/src/api/index.ts#L1-L2)
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)
- [apps/web-naive/src/api/core/index.ts:1-2](file://apps/web-naive/src/api/core/index.ts#L1-L2)
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)

## 核心组件
- 统一请求客户端
  - 基于 @vben/request 的 RequestClient 实例，支持请求头注入、租户隔离、加解密、响应标准化与错误处理
  - 提供 requestClient（默认返回 data 字段）与 baseRequestClient（仅注入租户头）两个实例
- 认证 API
  - 登录、刷新 Token、登出、权限信息、验证码、短信登录、注册、社交登录等
- 状态与流程
  - 认证状态管理 store，负责登录流程、用户信息拉取、路由跳转与登出清理
- UI 适配
  - 表单与表格组件的 Naive UI 适配，提供组件映射、默认占位符、格式化器等

章节来源
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)

## 架构总览
API 层围绕“请求客户端 + 拦截器 + 接口封装 + 状态管理 + UI 适配”构建，形成清晰的职责边界与可扩展性：

```mermaid
sequenceDiagram
participant View as "视图/页面"
participant Store as "认证状态(store)"
participant API as "认证 API(auth.ts)"
participant Req as "请求客户端(request.ts)"
participant Srv as "后端服务"
View->>Store : 触发登录(authLogin)
Store->>API : 调用登录接口(loginApi/smsLogin/socialLogin/register)
API->>Req : 发起请求(带认证头/租户头/加密)
Req->>Srv : HTTP 请求
Srv-->>Req : 标准化响应(code/data/msg)
Req-->>API : 返回 data
API-->>Store : 写入 accessToken/refreshToken
Store->>API : 拉取权限信息(getAuthPermissionInfoApi)
API->>Req : 发起请求
Req->>Srv : HTTP 请求
Srv-->>Req : 权限信息
Req-->>API : 返回 data
API-->>Store : 写入用户信息/菜单/权限
Store-->>View : 跳转首页/显示成功提示
```

图表来源
- [apps/web-naive/src/store/auth.ts:39-109](file://apps/web-naive/src/store/auth.ts#L39-L109)
- [apps/web-naive/src/api/core/auth.ts:66-98](file://apps/web-naive/src/api/core/auth.ts#L66-L98)
- [apps/web-naive/src/api/request.ts:26-168](file://apps/web-naive/src/api/request.ts#L26-L168)

## 详细组件分析

### 统一请求客户端与拦截器
- 请求头注入
  - 自动附加 Authorization、Accept-Language、tenant-id、visit-tenant-id 等头部
  - 支持租户开关与访问租户隔离
- 数据加解密
  - 请求侧：按 isEncrypt 标记对请求体进行加密，并设置加密头
  - 响应侧：检测加密头并对字符串响应进行解密
- 响应标准化
  - 默认响应拦截器将后端返回的 code/data/msg 标准化为统一结构
- 认证与刷新
  - 认证拦截器在 401 场景触发重新认证或刷新 Token
  - 刷新成功后写回新 Token 并重试原请求
- 错误处理
  - 通用错误拦截器从响应体提取错误消息并以消息提示形式反馈
  - 特殊处理 401 避免重复提示

```mermaid
flowchart TD
Start(["请求发起"]) --> AddHeaders["注入请求头<br/>Authorization/语言/租户"]
AddHeaders --> CheckEncrypt{"是否加密?"}
CheckEncrypt --> |是| EncryptReq["加密请求体并设置加密头"]
CheckEncrypt --> |否| SendReq["发送请求"]
EncryptReq --> SendReq
SendReq --> Resp["接收响应"]
Resp --> Decrypt{"响应需解密?"}
Decrypt --> |是| DecryptResp["解密响应体"]
Decrypt --> |否| Normalize["标准化响应(code/data/msg)"]
DecryptResp --> Normalize
Normalize --> AuthCheck{"认证异常?"}
AuthCheck --> |是| ReAuth["重新认证/刷新Token"]
AuthCheck --> |否| ErrorCheck{"业务错误?"}
ErrorCheck --> |是| ShowMsg["展示错误消息"]
ErrorCheck --> |否| Done(["返回 data"])
ReAuth --> Retry["重试原请求"]
Retry --> Done
ShowMsg --> Done
```

图表来源
- [apps/web-naive/src/api/request.ts:74-165](file://apps/web-naive/src/api/request.ts#L74-L165)

章节来源
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)

### 认证 API 与登录流程
- 登录接口族
  - 用户名密码登录、短信验证码登录、注册、社交登录、刷新 Token、登出、权限信息获取等
- 登录流程
  - store 根据登录类型选择对应 API，成功后写入 Token 并拉取权限信息，最后跳转首页或执行回调
- 退出登录
  - 若存在有效 Token，先调用后端登出接口，再清理全部状态并跳转登录页

```mermaid
sequenceDiagram
participant Page as "登录页"
participant Store as "useAuthStore"
participant AuthAPI as "loginApi/smsLogin/register/socialLogin"
participant PermAPI as "getAuthPermissionInfoApi"
participant Router as "路由"
Page->>Store : 触发 authLogin(类型, 参数)
Store->>AuthAPI : 调用对应登录接口
AuthAPI-->>Store : 返回 {accessToken, refreshToken}
Store->>PermAPI : 拉取权限信息
PermAPI-->>Store : 返回用户/角色/菜单/权限
Store->>Router : 跳转首页或回调
```

图表来源
- [apps/web-naive/src/store/auth.ts:39-109](file://apps/web-naive/src/store/auth.ts#L39-L109)
- [apps/web-naive/src/api/core/auth.ts:66-161](file://apps/web-naive/src/api/core/auth.ts#L66-L161)

章节来源
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)

### UI 适配与组件映射
- 组件适配
  - 将 Naive UI 组件映射为通用表单/表格组件，提供默认占位符、模型属性名映射、事件绑定等
- 表单规则
  - 定义通用校验规则（必填、手机号等），并结合本地化文案
- 表格渲染
  - 注册多种单元格渲染器（图片、链接、标签、字典、开关等）与格式化器（金额、文件大小、小数位等）

章节来源
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)

## 依赖关系分析
- API 层内部
  - api/index.ts 导出 core 下的认证 API
  - api/request.ts 提供 requestClient/baseRequestClient，被各业务 API 调用
  - api/core/auth.ts 依赖 requestClient/baseRequestClient
- 状态与 API
  - store/auth.ts 依赖 api/core/auth.ts 与 store 仓库，协调登录、权限与路由
- UI 适配
  - adapter/* 为 UI 框架适配层，为表单与表格提供组件与规则

```mermaid
graph LR
Index["api/index.ts"] --> CoreIndex["api/core/index.ts"]
CoreIndex --> Auth["api/core/auth.ts"]
Request["api/request.ts"] --> Auth
Store["store/auth.ts"] --> Auth
Store --> Request
Form["adapter/form.ts"] --> Comp["adapter/component/index.ts"]
Table["adapter/vxe-table.ts"] --> Comp
```

图表来源
- [apps/web-naive/src/api/index.ts:1-2](file://apps/web-naive/src/api/index.ts#L1-L2)
- [apps/web-naive/src/api/core/index.ts:1-2](file://apps/web-naive/src/api/core/index.ts#L1-L2)
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)

章节来源
- [apps/web-naive/src/api/index.ts:1-2](file://apps/web-naive/src/api/index.ts#L1-L2)
- [apps/web-naive/src/api/core/index.ts:1-2](file://apps/web-naive/src/api/core/index.ts#L1-L2)
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/api/request.ts:1-189](file://apps/web-naive/src/api/request.ts#L1-L189)
- [apps/web-naive/src/store/auth.ts:1-160](file://apps/web-naive/src/store/auth.ts#L1-L160)
- [apps/web-naive/src/adapter/form.ts:1-67](file://apps/web-naive/src/adapter/form.ts#L1-L67)
- [apps/web-naive/src/adapter/vxe-table.ts:1-221](file://apps/web-naive/src/adapter/vxe-table.ts#L1-L221)
- [apps/web-naive/src/adapter/component/index.ts:1-242](file://apps/web-naive/src/adapter/component/index.ts#L1-L242)

## 性能考量
- 请求复用与拦截器链
  - 通过统一请求客户端减少重复代码，拦截器链顺序影响性能与可观测性，建议保持“请求头注入 → 加解密 → 标准化 → 认证 → 错误处理”的稳定顺序
- 加解密成本
  - 对大体量请求体进行加解密会带来 CPU 开销，建议仅对敏感接口开启 isEncrypt
- 响应标准化
  - 标准化与解密均在内存中完成，注意避免对超大响应体进行二次拷贝
- 缓存策略
  - 当前实现未内置通用缓存层；对于高频只读数据，可在上层 store 或页面级缓存中实现轻量缓存，避免重复请求

## 故障排查指南
- 401 未认证/过期
  - 现象：自动触发重新认证或弹窗登录
  - 排查：确认刷新 Token 流程是否正常，检查刷新接口返回与 accessStore 中的 Token 更新
- 加密/解密失败
  - 现象：控制台报错，请求中断
  - 排查：核对加密头与后端一致，确认密钥与算法配置正确
- 错误消息未显示
  - 现象：业务错误无提示
  - 排查：确认响应体包含 error/message/msg 字段，或在通用错误拦截器中补充字段映射
- 租户隔离异常
  - 现象：跨租户数据泄露或访问受限
  - 排查：确认 tenant-id/visit-tenant-id 头是否正确注入，后端是否启用租户校验

章节来源
- [apps/web-naive/src/api/request.ts:35-67](file://apps/web-naive/src/api/request.ts#L35-L67)
- [apps/web-naive/src/api/request.ts:98-125](file://apps/web-naive/src/api/request.ts#L98-L125)
- [apps/web-naive/src/api/request.ts:151-165](file://apps/web-naive/src/api/request.ts#L151-L165)
- [apps/web-naive/src/api/request.ts:175-188](file://apps/web-naive/src/api/request.ts#L175-L188)

## 结论
web-naive 的 API 层以统一请求客户端为核心，结合拦截器链实现了请求头注入、租户隔离、加解密、响应标准化与认证刷新等横切能力；认证 API 与状态管理协同，提供了完整的登录与权限拉取流程；UI 适配层则保证了表单与表格在 Naive UI 下的一致体验。整体设计具备良好的可维护性与扩展性，适合在多业务域场景下快速落地。

## 附录

### API 模块组织结构
- 核心 API（core）
  - 认证相关：登录、刷新 Token、登出、权限信息、验证码、短信登录、注册、社交登录
- 业务 API（按领域划分）
  - 示例：CRM、ERP、系统管理、IoT、支付、会员、小程序等
- 基础设施 API（infra）
  - 示例：配置、文件、作业、Redis、演示等

章节来源
- [apps/web-naive/src/api/core/auth.ts:1-162](file://apps/web-naive/src/api/core/auth.ts#L1-L162)
- [apps/web-naive/src/api/index.ts:1-2](file://apps/web-naive/src/api/index.ts#L1-L2)
- [apps/web-naive/src/api/core/index.ts:1-2](file://apps/web-naive/src/api/core/index.ts#L1-L2)

### 数据格式规范
- 请求头
  - Authorization: Bearer {accessToken}
  - Accept-Language: 应用语言
  - tenant-id: 当启用租户时注入
  - visit-tenant-id: 登录时访问的租户
  - 加密场景：设置加密头标识
- 响应结构
  - code: 业务状态码（约定 0 为成功）
  - data: 业务数据
  - msg: 错误消息（若存在）
- 加解密
  - 请求体加密与响应体解密，加密头由工具生成并注入

章节来源
- [apps/web-naive/src/api/request.ts:74-165](file://apps/web-naive/src/api/request.ts#L74-L165)

### 使用示例（路径指引）
- 登录
  - 触发：store.auth.ts 中的 authLogin
  - 实现：core/auth.ts 中的 loginApi/smsLogin/register/socialLogin
  - 路径参考：
    - [apps/web-naive/src/store/auth.ts:39-109](file://apps/web-naive/src/store/auth.ts#L39-L109)
    - [apps/web-naive/src/api/core/auth.ts:66-161](file://apps/web-naive/src/api/core/auth.ts#L66-L161)
- 刷新 Token
  - 接口：refreshTokenApi
  - 路径参考：
    - [apps/web-naive/src/api/core/auth.ts:75-78](file://apps/web-naive/src/api/core/auth.ts#L75-L78)
    - [apps/web-naive/src/api/request.ts:53-67](file://apps/web-naive/src/api/request.ts#L53-L67)
- 获取权限信息
  - 接口：getAuthPermissionInfoApi
  - 路径参考：
    - [apps/web-naive/src/api/core/auth.ts:95-98](file://apps/web-naive/src/api/core/auth.ts#L95-L98)
    - [apps/web-naive/src/store/auth.ts:134-146](file://apps/web-naive/src/store/auth.ts#L134-L146)
- 表单与表格
  - 表单：adapter/form.ts
  - 表格：adapter/vxe-table.ts
  - 组件：adapter/component/index.ts
  - 路径参考：
    - [apps/web-naive/src/adapter/form.ts:12-67](file://apps/web-naive/src/adapter/form.ts#L12-L67)
    - [apps/web-naive/src/adapter/vxe-table.ts:21-221](file://apps/web-naive/src/adapter/vxe-table.ts#L21-L221)
    - [apps/web-naive/src/adapter/component/index.ts:128-242](file://apps/web-naive/src/adapter/component/index.ts#L128-L242)