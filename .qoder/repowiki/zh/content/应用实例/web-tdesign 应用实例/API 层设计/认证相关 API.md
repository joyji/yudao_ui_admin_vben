# 认证相关 API

<cite>
**本文引用的文件**
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/api/core/auth.ts](file://apps/web-tdesign/src/api/core/auth.ts)
- [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
- [apps/web-tdesign/src/router/guard.ts](file://apps/web-tdesign/src/router/guard.ts)
- [apps/web-tdesign/src/router/access.ts](file://apps/web-tdesign/src/router/access.ts)
- [apps/web-tdesign/src/layouts/auth.vue](file://apps/web-tdesign/src/layouts/auth.vue)
- [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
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
本文件聚焦于 web-tdesign 应用的认证相关 API 与状态管理，系统性梳理以下内容：
- 用户登录、登出、获取用户信息等认证接口的实现与调用链路
- Token 管理机制、自动刷新策略与权限验证流程
- TDesign 组件生态下的认证状态管理，包括登录表单布局、用户信息展示与权限控制组件的使用
- 完整认证流程示例：从登录到权限验证的端到端过程

## 项目结构
围绕认证主题的关键目录与文件：
- 应用入口与引导
  - [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
  - [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- 认证状态与权限
  - [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
  - [apps/web-tdesign/src/router/guard.ts](file://apps/web-tdesign/src/router/guard.ts)
  - [apps/web-tdesign/src/router/access.ts](file://apps/web-tdesign/src/router/access.ts)
- 请求与拦截器
  - [apps/web-tdesign/src/api/request.ts](file://apps/web-tdesign/src/api/request.ts)
  - [apps/web-tdesign/src/api/core/auth.ts](file://apps/web-tdesign/src/api/core/auth.ts)
- 登录页布局
  - [apps/web-tdesign/src/layouts/auth.vue](file://apps/web-tdesign/src/layouts/auth.vue)

```mermaid
graph TB
subgraph "应用启动"
M["main.ts<br/>初始化偏好设置与引导"]
B["bootstrap.ts<br/>初始化组件适配器/国际化/路由/权限指令"]
end
subgraph "认证与权限"
S["store/auth.ts<br/>认证状态与登录/登出/获取用户信息"]
G["router/guard.ts<br/>路由守卫与权限校验"]
A["router/access.ts<br/>生成可访问菜单与路由"]
end
subgraph "请求层"
R["api/request.ts<br/>请求客户端/拦截器/自动刷新/重新认证"]
C["api/core/auth.ts<br/>认证相关 API 封装"]
end
subgraph "UI 布局"
L["layouts/auth.vue<br/>登录页布局"]
end
M --> B --> S
B --> G
G --> A
S --> C
C --> R
G --> R
L -. 展示 .-> B
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)
- [apps/web-tdesign/src/api/core/auth.ts:1-162](file://apps/web-tdesign/src/api/core/auth.ts#L1-L162)
- [apps/web-tdesign/src/layouts/auth.vue:1-24](file://apps/web-tdesign/src/layouts/auth.vue#L1-L24)

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)

## 核心组件
- 认证 Store（Pinia）
  - 负责登录、登出、获取用户信息、Token 存储与刷新、登录状态反馈
  - 关键方法：authLogin、logout、fetchUserInfo、loginLoading
- 认证 API 封装
  - 提供登录、刷新 Token、登出、获取权限信息、短信验证码、社交登录等接口
- 请求客户端与拦截器
  - 统一注入 Authorization 头、租户头、加解密、响应格式化、自动刷新与重新认证
- 路由守卫与权限生成
  - 校验 accessToken、生成动态路由、注入菜单与权限、处理重定向
- 登录页布局
  - 基于统一布局组件，支持应用名、Logo、标题与描述国际化

章节来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/api/core/auth.ts:1-162](file://apps/web-tdesign/src/api/core/auth.ts#L1-L162)
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)
- [apps/web-tdesign/src/layouts/auth.vue:1-24](file://apps/web-tdesign/src/layouts/auth.vue#L1-L24)

## 架构总览
认证与权限的整体交互流程如下：

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "Vue 应用"
participant S as "认证 Store"
participant R as "请求客户端"
participant API as "认证接口"
participant G as "路由守卫"
participant A as "权限生成"
U->>V : 访问受保护路由
V->>G : 进入路由守卫
G->>S : 检查 accessToken
alt 无 accessToken
G-->>U : 重定向至登录页(携带 redirect)
else 有 accessToken
G->>S : fetchUserInfo()
S->>API : 获取权限信息
API-->>S : 返回用户/角色/菜单/权限
S-->>G : 用户信息已就绪
G->>A : 生成可访问菜单与路由
A-->>G : 返回可访问路由集合
G-->>U : 放行并重定向到目标页
end
U->>V : 触发登录
V->>S : authLogin(用户名/手机/社交/注册)
S->>API : 登录/短信/社交/注册
API-->>S : 返回 accessToken/refreshToken
S->>R : 写入 Authorization 头
S->>V : 跳转首页或回调
```

图表来源
- [apps/web-tdesign/src/router/guard.ts:50-142](file://apps/web-tdesign/src/router/guard.ts#L50-L142)
- [apps/web-tdesign/src/store/auth.ts:39-147](file://apps/web-tdesign/src/store/auth.ts#L39-L147)
- [apps/web-tdesign/src/api/core/auth.ts:66-161](file://apps/web-tdesign/src/api/core/auth.ts#L66-L161)
- [apps/web-tdesign/src/api/request.ts:140-148](file://apps/web-tdesign/src/api/request.ts#L140-L148)

## 详细组件分析

### 认证 Store（登录/登出/获取用户信息）
- 登录流程
  - 支持多种登录类型：用户名密码、短信验证码、社交登录、注册
  - 成功后写入 accessToken/refreshToken，拉取用户信息并更新用户与权限缓存
  - 登录成功通知与自动跳转（优先 homePath，否则默认首页）
- 登出流程
  - 若存在 accessToken，调用后端登出接口
  - 清空所有状态与缓存，重置登录过期标记
  - 带上当前路径作为 redirect 参数回退到登录页
- 获取用户信息
  - 调用权限信息接口，填充用户信息、角色、菜单、权限码
  - 为路由守卫生成动态路由提供数据基础

```mermaid
flowchart TD
Start(["开始"]) --> Type{"登录类型"}
Type --> |用户名| Login["调用登录接口"]
Type --> |短信| Sms["调用短信登录接口"]
Type --> |社交| Social["调用社交登录接口"]
Type --> |注册| Register["调用注册接口"]
Login --> GotToken["获取 accessToken/refreshToken"]
Sms --> GotToken
Social --> GotToken
Register --> GotToken
GotToken --> SaveToken["写入 accessStore"]
SaveToken --> FetchInfo["获取权限信息"]
FetchInfo --> FillStore["填充用户/角色/菜单/权限"]
FillStore --> Redirect{"是否已登录过期?"}
Redirect --> |是| ResetFlag["清除登录过期标记"]
Redirect --> |否| Jump["跳转首页或回调"]
ResetFlag --> Jump
Jump --> Notify["登录成功通知"]
Notify --> End(["结束"])
```

图表来源
- [apps/web-tdesign/src/store/auth.ts:39-110](file://apps/web-tdesign/src/store/auth.ts#L39-L110)
- [apps/web-tdesign/src/store/auth.ts:135-147](file://apps/web-tdesign/src/store/auth.ts#L135-L147)

章节来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)

### 认证 API 封装
- 接口清单
  - 登录、刷新 Token、登出、获取权限信息、获取租户列表/按网站查询租户、验证码发送/校验、短信验证码登录/注册/重置密码、社交授权跳转与登录
- 请求特性
  - 统一通过 requestClient/baseRequestClient 发起请求
  - 登录/刷新/登出等接口在请求头中携带 Authorization 或查询参数
  - 验证码与短信类接口支持可选加密开关

章节来源
- [apps/web-tdesign/src/api/core/auth.ts:1-162](file://apps/web-tdesign/src/api/core/auth.ts#L1-L162)

### 请求客户端与拦截器（Token 管理与自动刷新）
- 请求头注入
  - 自动附加 Authorization: Bearer <accessToken>
  - 根据偏好设置注入 Accept-Language、tenant-id、visit-tenant-id
- 响应拦截
  - 默认响应格式化（code/data/成功码）
  - 错误消息统一处理（非 401 场景提示）
  - 加解密响应数据（基于加密头判断）
- 自动刷新与重新认证
  - 认证拦截器监听鉴权失败场景
  - 若启用刷新：调用刷新接口获取新 accessToken 并重试
  - 若刷新失败或未启用：触发重新认证（设置登录过期或直接登出）

```mermaid
flowchart TD
Req["发起请求"] --> AddHeaders["注入 Authorization/语言/租户头"]
AddHeaders --> Send["发送请求"]
Send --> Resp{"响应状态"}
Resp --> |成功| Decrypt["解密响应数据"]
Decrypt --> Format["格式化响应"]
Format --> Done["完成"]
Resp --> |401/失效| ReAuth["重新认证"]
ReAuth --> Refresh{"启用刷新?"}
Refresh --> |是| DoRefresh["调用刷新接口"]
DoRefresh --> NewToken{"返回新 token?"}
NewToken --> |是| Retry["写入新 token 并重试请求"]
Retry --> Done
NewToken --> |否| Logout["登出并清空状态"]
Refresh --> |否| Logout
Logout --> Done
```

图表来源
- [apps/web-tdesign/src/api/request.ts:74-105](file://apps/web-tdesign/src/api/request.ts#L74-L105)
- [apps/web-tdesign/src/api/request.ts:108-128](file://apps/web-tdesign/src/api/request.ts#L108-L128)
- [apps/web-tdesign/src/api/request.ts:131-148](file://apps/web-tdesign/src/api/request.ts#L131-L148)
- [apps/web-tdesign/src/api/core/auth.ts:74-79](file://apps/web-tdesign/src/api/core/auth.ts#L74-L79)

章节来源
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)

### 路由守卫与权限验证
- 核心逻辑
  - 忽略基础路由（如登录页）与显式忽略访问的路由
  - 无 accessToken 且未忽略访问：重定向至登录页并携带 redirect
  - 已有 accessToken 但未生成动态路由：加载用户信息并生成可访问菜单/路由
  - 字典数据异步预加载，避免阻塞主流程
- 重定向策略
  - 登录成功后优先跳转原目标页，其次用户 homePath，最后默认首页

```mermaid
flowchart TD
Enter["进入路由守卫"] --> Core{"是否基础路由?"}
Core --> |是| CheckLogin{"是否已登录?"}
CheckLogin --> |是| ToHome["跳转首页"]
CheckLogin --> |否| Allow["放行"]
Core --> |否| HasToken{"是否存在 accessToken?"}
HasToken --> |否| Ignore{"是否忽略访问?"}
Ignore --> |是| Allow
Ignore --> |否| Redirect["重定向到登录页(携带 redirect)"]
HasToken --> |是| Checked{"是否已生成动态路由?"}
Checked --> |是| Allow
Checked --> |否| LoadUser["加载用户信息并生成路由"]
LoadUser --> Allow
```

图表来源
- [apps/web-tdesign/src/router/guard.ts:50-142](file://apps/web-tdesign/src/router/guard.ts#L50-L142)
- [apps/web-tdesign/src/router/access.ts:16-39](file://apps/web-tdesign/src/router/access.ts#L16-L39)

章节来源
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)

### 登录页布局与国际化
- 登录页布局组件
  - 使用统一的 AuthPageLayout，支持应用名、Logo、标题与描述
  - 标题与描述来自国际化资源
- 与认证状态的衔接
  - 登录页通常无需登录即可访问；登录成功后根据用户 homePath 或默认首页跳转

章节来源
- [apps/web-tdesign/src/layouts/auth.vue:1-24](file://apps/web-tdesign/src/layouts/auth.vue#L1-L24)

### 应用引导与权限指令
- 应用启动
  - 初始化偏好设置、国际化、组件适配器、表单组件、路由、权限指令、动态标题等
- 权限指令
  - 注册访问指令，结合路由守卫与权限生成，实现 UI 级别的权限控制

章节来源
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)

## 依赖关系分析
- 认证 Store 依赖
  - 认证 API 封装（登录/登出/刷新/权限信息）
  - 访问/用户 Store（写入用户信息、角色、菜单、权限）
  - 路由与通知（登录成功提示、跳转）
- 请求客户端依赖
  - 认证拦截器（自动刷新/重新认证）
  - 加解密工具（响应数据解密）
- 路由守卫依赖
  - 认证 Store（获取用户信息）
  - 权限生成模块（生成可访问菜单与路由）
  - 字典数据（异步加载）

```mermaid
graph LR
AuthStore["store/auth.ts"] --> AuthAPI["api/core/auth.ts"]
AuthStore --> AccessStore["@vben/stores<br/>accessStore"]
AuthStore --> UserStore["@vben/stores<br/>userStore"]
AuthStore --> Router["vue-router"]
AuthStore --> Notify["tdesign 通知"]
RequestClient["api/request.ts"] --> AuthAPI
RequestClient --> AuthInter["authenticateResponseInterceptor"]
RequestClient --> Encrypt["API 加解密"]
Guard["router/guard.ts"] --> AuthStore
Guard --> AccessGen["router/access.ts"]
Guard --> Dict["system/dict/data"]
Layout["layouts/auth.vue"] --> I18n["locales/$t"]
```

图表来源
- [apps/web-tdesign/src/store/auth.ts:14-23](file://apps/web-tdesign/src/store/auth.ts#L14-L23)
- [apps/web-tdesign/src/api/request.ts:140-148](file://apps/web-tdesign/src/api/request.ts#L140-L148)
- [apps/web-tdesign/src/router/guard.ts:10-14](file://apps/web-tdesign/src/router/guard.ts#L10-L14)
- [apps/web-tdesign/src/router/access.ts:7-10](file://apps/web-tdesign/src/router/access.ts#L7-L10)

章节来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/api/request.ts:1-190](file://apps/web-tdesign/src/api/request.ts#L1-L190)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/access.ts:1-42](file://apps/web-tdesign/src/router/access.ts#L1-L42)

## 性能考量
- 异步加载与缓存
  - 字典数据异步预加载，避免阻塞路由生成
  - 用户信息仅在首次缺失时拉取，减少重复请求
- 路由生成优化
  - 仅在首次登录或权限变更后生成动态路由，后续复用
- 请求层优化
  - 统一注入头与加解密，减少重复逻辑
  - 自动刷新仅在必要时触发，避免频繁轮询

## 故障排查指南
- 登录后仍被重定向到登录页
  - 检查 accessToken 是否正确写入与携带
  - 确认路由守卫是否正确识别基础路由与忽略访问标记
- 登录成功但菜单为空
  - 确认权限信息接口返回用户/角色/菜单/权限
  - 检查权限生成模块是否正确转换服务端菜单为路由记录
- Token 过期导致频繁弹窗
  - 检查自动刷新策略与刷新接口返回
  - 确认登录过期模式配置（模态弹窗或直接登出）
- 错误提示重复或缺失
  - 检查错误拦截器对 401 的特殊处理与通用错误提示逻辑

章节来源
- [apps/web-tdesign/src/router/guard.ts:50-142](file://apps/web-tdesign/src/router/guard.ts#L50-L142)
- [apps/web-tdesign/src/api/request.ts:150-166](file://apps/web-tdesign/src/api/request.ts#L150-L166)

## 结论
web-tdesign 应用的认证体系以 Pinia Store 为核心，结合统一请求客户端与路由守卫，实现了：
- 多样化的登录方式与完善的用户信息拉取
- 健壮的 Token 管理与自动刷新策略
- 基于角色的动态路由与菜单生成
- TDesign 生态下的认证状态展示与权限控制组件配合

该设计在保证安全性的同时，兼顾了开发体验与运行效率。

## 附录
- 完整认证流程示例（从登录到权限验证）
  1) 用户访问受保护路由
  2) 路由守卫检查 accessToken，若缺失则重定向至登录页并携带 redirect
  3) 用户提交登录表单，调用 authLogin
  4) 成功后写入 accessToken/refreshToken，拉取权限信息并生成动态路由
  5) 重定向到原目标页或默认首页，完成认证与权限验证

章节来源
- [apps/web-tdesign/src/store/auth.ts:39-147](file://apps/web-tdesign/src/store/auth.ts#L39-L147)
- [apps/web-tdesign/src/router/guard.ts:50-142](file://apps/web-tdesign/src/router/guard.ts#L50-L142)
- [apps/web-tdesign/src/api/core/auth.ts:66-161](file://apps/web-tdesign/src/api/core/auth.ts#L66-L161)