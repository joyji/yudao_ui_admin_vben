# 核心 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/store/auth.ts](file://apps/web-antd/src/store/auth.ts)
- [apps/web-antd/src/router/guard.ts](file://apps/web-antd/src/router/guard.ts)
- [apps/web-antd/src/api/mock/login-flow-mock.ts](file://apps/web-antd/src/api/mock/login-flow-mock.ts)
- [apps/web-antd/src/api/system/menu/index.ts](file://apps/web-antd/src/api/system/menu/index.ts)
- [apps/web-ele/src/api/system/menu/index.ts](file://apps/web-ele/src/api/system/menu/index.ts)
- [apps/web-naive/src/api/system/menu/index.ts](file://apps/web-naive/src/api/system/menu/index.ts)
- [apps/web-tdesign/src/api/system/menu/index.ts](file://apps/web-tdesign/src/api/system/menu/index.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“核心 API”详细文档，聚焦认证、用户管理与菜单管理等基础能力。内容覆盖登录认证、用户信息获取、权限验证、菜单动态加载等关键接口的 HTTP 方法、URL 路径、请求参数、响应格式与错误处理；并提供请求/响应示例路径、常见错误码说明、集成指南与最佳实践，帮助开发者正确对接系统。

## 项目结构
- 前端多套 UI 框架适配（Ant Design/Vben、Element Plus、Naive UI、TDesign），核心 API 位于各框架的 api 目录下，统一通过请求客户端封装与拦截器处理。
- 认证相关 API 位于 core 子模块；菜单管理 API 位于 system/menu 子模块；路由守卫负责权限校验与动态菜单注入；Pinia Store 负责状态管理与登录流程编排。

```mermaid
graph TB
subgraph "前端应用"
UI_Antd["Ant Design 应用"]
UI_Ele["Element Plus 应用"]
UI_Naive["Naive UI 应用"]
UI_TDesign["TDesign 应用"]
end
subgraph "API 层"
CoreAuth["core/auth.ts<br/>认证相关接口"]
SysMenu["system/menu/index.ts<br/>菜单管理接口"]
ReqClient["request.ts<br/>请求客户端/拦截器"]
end
subgraph "状态与路由"
AuthStore["store/auth.ts<br/>认证状态/登录流程"]
RouterGuard["router/guard.ts<br/>路由守卫/权限校验"]
end
UI_Antd --> CoreAuth
UI_Ele --> CoreAuth
UI_Naive --> CoreAuth
UI_TDesign --> CoreAuth
CoreAuth --> ReqClient
SysMenu --> ReqClient
AuthStore --> CoreAuth
RouterGuard --> AuthStore
RouterGuard --> SysMenu
```

图表来源
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/system/menu/index.ts:1-59](file://apps/web-antd/src/api/system/menu/index.ts#L1-L59)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/store/auth.ts:1-160](file://apps/web-antd/src/store/auth.ts#L1-L160)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)

章节来源
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/system/menu/index.ts:1-59](file://apps/web-antd/src/api/system/menu/index.ts#L1-L59)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/store/auth.ts:1-160](file://apps/web-antd/src/store/auth.ts#L1-L160)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)

## 核心组件
- 认证 API（core/auth.ts）
  - 登录、刷新 Token、退出登录、权限信息、租户信息、验证码、短信登录/注册、社交登录、SSO 登录等。
- 请求客户端与拦截器（request.ts）
  - 统一请求头、租户头、加密/解密、响应格式标准化、自动刷新 Token、错误提示。
- 认证状态与登录流程（store/auth.ts）
  - 登录入口、登出、拉取用户信息与权限菜单、状态写入。
- 路由守卫与权限校验（router/guard.ts）
  - 访问拦截、动态路由生成、菜单注入、OneID 单点登录。
- 菜单管理 API（system/menu/index.ts）
  - 菜单查询、新增、修改、删除、批量删除等。

章节来源
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/store/auth.ts:1-160](file://apps/web-antd/src/store/auth.ts#L1-L160)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/api/system/menu/index.ts:1-59](file://apps/web-antd/src/api/system/menu/index.ts#L1-L59)

## 架构总览
以下序列图展示登录与权限加载的关键流程，包括请求拦截、刷新 Token、路由守卫与菜单注入。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Store as "AuthStore"
participant API as "AuthApi(loginApi)"
participant Req as "RequestClient"
participant Guard as "RouterGuard"
participant Menu as "SystemMenuApi"
Client->>Store : 触发登录(authLogin)
Store->>API : 调用登录接口
API->>Req : 发送请求(/system/auth/*)
Req-->>API : 返回响应(含token)
API-->>Store : 返回登录结果
Store->>Req : 拉取权限信息(getAuthPermissionInfoApi)
Req-->>Store : 返回用户/角色/权限/菜单
Store->>Guard : 完成用户信息写入
Guard->>Menu : 动态生成路由/菜单
Guard-->>Client : 放行并跳转首页
```

图表来源
- [apps/web-antd/src/store/auth.ts:39-109](file://apps/web-antd/src/store/auth.ts#L39-L109)
- [apps/web-antd/src/api/core/auth.ts:69-97](file://apps/web-antd/src/api/core/auth.ts#L69-L97)
- [apps/web-antd/src/api/request.ts:149-184](file://apps/web-antd/src/api/request.ts#L149-L184)
- [apps/web-antd/src/router/guard.ts:133-177](file://apps/web-antd/src/router/guard.ts#L133-L177)
- [apps/web-antd/src/api/system/menu/index.ts:24-59](file://apps/web-antd/src/api/system/menu/index.ts#L24-L59)

## 详细组件分析

### 认证 API（登录、权限、租户、验证码、短信、社交、SSO）
- 登录
  - 方法与路径：POST /system/auth/login
  - 请求参数：用户名、密码、验证码校验串（可选）
  - 响应字段：accessToken、refreshToken、userId、expiresTime
  - 示例路径：[登录请求体示例:15-23](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L15-L23)、[登录响应示例:25-34](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L25-L34)
- 刷新 Token
  - 方法与路径：POST /system/auth/refresh-token?refreshToken={token}
  - 请求头：无（查询参数携带 refreshToken）
  - 响应字段：标准响应结构（code/data/msg）
- 退出登录
  - 方法与路径：POST /system/auth/logout
  - 请求头：Authorization: Bearer {accessToken}
- 获取权限信息（用户+角色+权限+菜单）
  - 方法与路径：GET /system/auth/get-permission-info
  - 响应字段：user、roles、permissions、menus
  - 示例路径：[权限信息响应示例:39-786](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L39-L786)
- 租户相关
  - 获取租户简单列表：GET /system/tenant/simple-list
  - 通过网站域名获取租户：GET /system/tenant/get-by-website?website={url}
- 验证码
  - 获取验证码：POST /system/captcha/get
  - 校验验证码：POST /system/captcha/check
- 短信登录/注册/重置
  - 发送短信验证码：POST /system/auth/send-sms-code
  - 短信验证码登录：POST /system/auth/sms-login
  - 用户注册：POST /system/auth/register
  - 短信重置密码：POST /system/auth/reset-password
- 社交登录
  - 社交授权跳转：GET /system/auth/social-auth-redirect?type={type}&redirectUri={uri}
  - 社交快捷登录：POST /system/auth/social-login
- OneID/SSO 登录
  - OneID 回调换取 accessToken：POST /system/auth/sso-login

请求头约定
- 默认添加：Authorization: Bearer {accessToken}（已登录后）
- 多租户场景：tenant-id、visit-tenant-id（按需）
- 语言：Accept-Language（来自偏好设置）

章节来源
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
- [apps/web-antd/src/api/request.ts:74-112](file://apps/web-antd/src/api/request.ts#L74-L112)
- [apps/web-antd/src/api/mock/login-flow-mock.ts:1-34](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L1-L34)

### 请求客户端与拦截器（统一处理）
- 请求头处理
  - 自动附加 Authorization、Accept-Language、tenant-id、visit-tenant-id
  - GET 请求附加 Cache-Control/Pragma 防缓存
  - 按需请求体加密与响应解密（受 isEncrypt 控制）
- 响应拦截
  - 标准化响应结构（code/data/msg）
  - 自动刷新 Token 与重新认证
  - 通用错误提示（message.error），401 特殊处理避免重复提示

章节来源
- [apps/web-antd/src/api/request.ts:27-208](file://apps/web-antd/src/api/request.ts#L27-L208)

### 认证状态与登录流程（Pinia Store）
- authLogin
  - 支持用户名/手机/注册/社交多种登录方式
  - 成功后写入 accessStore.refreshToken、accessStore.accessToken，并拉取用户信息
- fetchUserInfo
  - 调用权限信息接口，写入 userStore、accessStore
- logout
  - 调用退出登录接口，重置所有 store 并跳转登录页

章节来源
- [apps/web-antd/src/store/auth.ts:25-160](file://apps/web-antd/src/store/auth.ts#L25-L160)

### 路由守卫与权限校验
- 基础守卫：进度条、页面标记
- 访问守卫：
  - 未登录且非忽略访问：根据环境决定跳转登录或 OneID 登录
  - 已登录但未生成动态路由：拉取用户信息并生成菜单/路由
  - 生成后写入 accessStore，重定向至目标页

章节来源
- [apps/web-antd/src/router/guard.ts:53-192](file://apps/web-antd/src/router/guard.ts#L53-L192)

### 菜单管理 API（系统管理）
- 查询菜单（精简）列表：GET /system/menu/simple-list
- 查询菜单列表：GET /system/menu/list（支持分页/筛选参数）
- 获取菜单详情：GET /system/menu/get?id={id}
- 新增菜单：POST /system/menu/create
- 修改菜单：PUT /system/menu/update
- 删除菜单：DELETE /system/menu/delete?id={id}
- 批量删除菜单：DELETE /system/menu/delete-list?ids={id1,id2,...}

章节来源
- [apps/web-antd/src/api/system/menu/index.ts:24-59](file://apps/web-antd/src/api/system/menu/index.ts#L24-L59)
- [apps/web-ele/src/api/system/menu/index.ts:24-59](file://apps/web-ele/src/api/system/menu/index.ts#L24-L59)
- [apps/web-naive/src/api/system/menu/index.ts:24-59](file://apps/web-naive/src/api/system/menu/index.ts#L24-L59)
- [apps/web-tdesign/src/api/system/menu/index.ts:24-59](file://apps/web-tdesign/src/api/system/menu/index.ts#L24-L59)

## 依赖关系分析
- 认证层依赖请求客户端进行统一拦截与 Token 管理
- 认证 Store 在登录成功后依赖权限接口填充用户与菜单
- 路由守卫在首次访问时生成动态路由并注入菜单
- 各 UI 框架共享同一套 API 定义与实现

```mermaid
graph LR
AuthStore["store/auth.ts"] --> AuthApi["api/core/auth.ts"]
AuthApi --> Request["api/request.ts"]
RouterGuard["router/guard.ts"] --> AuthStore
RouterGuard --> MenuAPI["api/system/menu/index.ts"]
Request --> |拦截/刷新| AuthApi
```

图表来源
- [apps/web-antd/src/store/auth.ts:15-24](file://apps/web-antd/src/store/auth.ts#L15-L24)
- [apps/web-antd/src/api/core/auth.ts:1-10](file://apps/web-antd/src/api/core/auth.ts#L1-L10)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/router/guard.ts:1-192](file://apps/web-antd/src/router/guard.ts#L1-L192)
- [apps/web-antd/src/api/system/menu/index.ts:1-59](file://apps/web-antd/src/api/system/menu/index.ts#L1-L59)

## 性能考量
- 防缓存：GET 请求默认添加防缓存头，确保菜单与配置实时性
- 响应解密：仅对字符串响应尝试解密，二进制响应直接透传
- 错误提示：统一错误拦截减少重复提示，提升用户体验
- 动态路由：仅在首次登录后生成，避免重复计算

[本节为通用建议，无需列出章节来源]

## 故障排查指南
- 401 未认证
  - 现象：出现“账号未登录”提示并跳转登录页
  - 处理：检查 accessToken 是否存在与有效；确认刷新策略与拦截器逻辑
- 刷新 Token 失败
  - 现象：刷新接口返回空新 token，触发重新认证
  - 处理：检查 refreshToken 是否过期或无效；确认服务端返回结构
- 响应解密失败
  - 现象：提示“响应数据解密失败”
  - 处理：确认服务端加密开关与响应头；检查本地加密配置
- 菜单为空或未更新
  - 现象：页面无菜单或菜单不完整
  - 处理：确认权限接口返回；检查路由守卫是否已生成动态路由

章节来源
- [apps/web-antd/src/api/request.ts:158-184](file://apps/web-antd/src/api/request.ts#L158-L184)
- [apps/web-antd/src/router/guard.ts:128-177](file://apps/web-antd/src/router/guard.ts#L128-L177)

## 结论
本文档梳理了认证、用户与菜单管理的核心 API，明确了请求/响应规范、拦截器行为与路由守卫机制。建议在集成时：
- 统一使用请求客户端发送请求，遵循拦截器约定
- 登录成功后立即拉取权限信息并写入状态
- 通过路由守卫生成动态菜单，确保权限与导航一致
- 对于多租户与加密场景，按需配置请求头与加密开关

[本节为总结，无需列出章节来源]

## 附录

### 接口清单与示例路径
- 登录
  - 方法与路径：POST /system/auth/login
  - 示例：[请求体:15-23](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L15-L23)、[响应:25-34](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L25-L34)
- 权限信息
  - 方法与路径：GET /system/auth/get-permission-info
  - 示例：[响应:39-786](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L39-L786)
- 退出登录
  - 方法与路径：POST /system/auth/logout
  - 请求头：Authorization: Bearer {accessToken}
- 刷新 Token
  - 方法与路径：POST /system/auth/refresh-token?refreshToken={token}
- 验证码
  - 获取：POST /system/captcha/get
  - 校验：POST /system/captcha/check
- 短信登录/注册/重置
  - 发送验证码：POST /system/auth/send-sms-code
  - 短信登录：POST /system/auth/sms-login
  - 注册：POST /system/auth/register
  - 重置密码：POST /system/auth/reset-password
- 社交登录
  - 授权跳转：GET /system/auth/social-auth-redirect?type={type}&redirectUri={uri}
  - 快捷登录：POST /system/auth/social-login
- OneID/SSO 登录
  - 回调换取 token：POST /system/auth/sso-login

章节来源
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
- [apps/web-antd/src/api/mock/login-flow-mock.ts:1-34](file://apps/web-antd/src/api/mock/login-flow-mock.ts#L1-L34)

### 菜单管理接口
- 精简列表：GET /system/menu/simple-list
- 列表：GET /system/menu/list
- 详情：GET /system/menu/get?id={id}
- 新增：POST /system/menu/create
- 修改：PUT /system/menu/update
- 删除：DELETE /system/menu/delete?id={id}
- 批量删除：DELETE /system/menu/delete-list?ids={id1,id2,...}

章节来源
- [apps/web-antd/src/api/system/menu/index.ts:24-59](file://apps/web-antd/src/api/system/menu/index.ts#L24-L59)

### 常见错误码说明（基于拦截器约定）
- 通用约定
  - code 字段：业务状态码，默认以 0 表示成功
  - data 字段：实际数据
  - msg 字段：提示信息
- 401 未认证
  - 现象：触发重新认证流程，避免重复提示
- 其他错误
  - 通过通用错误拦截器统一提示，可根据业务自定义分支

章节来源
- [apps/web-antd/src/api/request.ts:149-184](file://apps/web-antd/src/api/request.ts#L149-L184)

### 集成指南与最佳实践
- 使用请求客户端发送请求，确保自动附加头与加密/解密逻辑生效
- 登录成功后立即调用权限信息接口，完成用户与菜单初始化
- 在路由守卫中生成动态菜单，避免硬编码
- 多租户场景下，确保 tenant-id 与 visit-tenant-id 正确设置
- 对敏感接口启用加密开关，统一前后端加解密策略

[本节为通用建议，无需列出章节来源]