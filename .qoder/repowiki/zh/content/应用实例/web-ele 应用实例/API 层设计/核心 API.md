# 核心 API

<cite>
**本文引用的文件**
- [apps/web-ele/src/api/core/auth.ts](file://apps/web-ele/src/api/core/auth.ts)
- [apps/web-ele/src/api/request.ts](file://apps/web-ele/src/api/request.ts)
- [apps/web-ele/src/store/auth.ts](file://apps/web-ele/src/store/auth.ts)
- [apps/web-ele/src/router/guard.ts](file://apps/web-ele/src/router/guard.ts)
- [apps/web-ele/src/router/access.ts](file://apps/web-ele/src/router/access.ts)
- [apps/web-ele/src/layouts/auth.vue](file://apps/web-ele/src/layouts/auth.vue)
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
本章节面向 Element Plus 应用中的“核心认证 API”模块，系统性介绍用户登录、登出、权限验证与会话保持机制。内容涵盖：
- 认证流程与 Token 管理
- 动态路由与权限控制
- 错误处理策略与安全注意事项
- 具体 API 调用示例路径与最佳实践

## 项目结构
Element Plus 应用采用分层组织方式：
- API 层：封装系统认证相关接口，统一对外暴露登录、登出、刷新 Token、权限信息等方法
- 请求层：基于统一请求客户端，内置请求/响应拦截器、Token 注入、加解密、错误提示等能力
- 状态层：Pinia Store 管理用户信息、访问令牌、刷新令牌、菜单与权限等
- 路由层：全局守卫在进入受控路由前校验 Token 并按权限生成动态路由
- 布局层：认证页布局组件承载登录页 UI

```mermaid
graph TB
subgraph "应用层"
UI["认证页布局<br/>layouts/auth.vue"]
Router["路由守卫<br/>router/guard.ts"]
Access["权限生成<br/>router/access.ts"]
end
subgraph "状态层"
AuthStore["认证状态<br/>store/auth.ts"]
end
subgraph "请求层"
ReqClient["请求客户端<br/>api/request.ts"]
AuthApi["认证接口<br/>api/core/auth.ts"]
end
UI --> Router
Router --> Access
Router --> AuthStore
AuthStore --> AuthApi
AuthApi --> ReqClient
ReqClient --> AuthApi
```

**图表来源**
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)

**章节来源**
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)

## 核心组件
- 认证接口模块：提供登录、登出、刷新 Token、权限信息、租户信息、验证码、短信登录、注册、社交登录等接口
- 请求客户端：统一封装请求拦截、响应拦截、Token 注入、加解密、错误提示与自动刷新 Token
- 认证状态管理：集中处理登录、登出、获取用户信息、设置用户与权限数据
- 路由守卫：在进入受控路由前校验 Token、加载字典、生成动态路由并重定向
- 权限生成：根据角色与后端菜单生成可访问的路由与菜单

**章节来源**
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)

## 架构总览
下图展示了从用户发起登录到完成权限校验与动态路由生成的整体流程。

```mermaid
sequenceDiagram
participant U as "用户"
participant L as "认证页布局<br/>layouts/auth.vue"
participant S as "认证状态<br/>store/auth.ts"
participant A as "认证接口<br/>api/core/auth.ts"
participant R as "请求客户端<br/>api/request.ts"
participant G as "路由守卫<br/>router/guard.ts"
participant X as "权限生成<br/>router/access.ts"
U->>L : 打开登录页
L->>S : 触发登录动作
S->>A : 调用登录接口
A->>R : 发起网络请求
R-->>A : 返回登录结果(含Token)
A-->>S : 返回登录结果
S->>S : 存储Token并拉取用户信息
S->>G : 完成登录后导航
G->>X : 生成可访问路由与菜单
X-->>G : 返回可访问路由集合
G-->>U : 完成权限校验并渲染页面
```

**图表来源**
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)

## 详细组件分析

### 认证接口模块（api/core/auth.ts）
- 主要职责
  - 封装系统认证相关接口，包括用户名密码登录、刷新 Token、登出、获取权限信息、租户信息、验证码、短信登录、注册、社交登录等
  - 对外暴露强类型的参数与返回值定义，便于调用方正确传参与接收数据
- 关键点
  - 登录接口返回包含访问令牌、刷新令牌、用户 ID、过期时间等字段
  - 登出接口通过请求头携带 Bearer Token 完成服务端注销
  - 刷新 Token 接口支持在 Token 过期时自动续期
  - 验证码与短信登录接口支持图形验证码与短信验证码两种登录方式
  - 社交登录接口支持第三方授权跳转与快捷登录
- 调用示例路径
  - 登录：[apps/web-ele/src/store/auth.ts:62-66](file://apps/web-ele/src/store/auth.ts#L62-L66)
  - 刷新 Token：[apps/web-ele/src/api/request.ts:75-79](file://apps/web-ele/src/api/request.ts#L75-L79)
  - 登出：[apps/web-ele/src/store/auth.ts:110-119](file://apps/web-ele/src/store/auth.ts#L110-L119)
  - 获取权限信息：[apps/web-ele/src/store/auth.ts:133-144](file://apps/web-ele/src/store/auth.ts#L133-L144)

**章节来源**
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

### 请求客户端（api/request.ts）
- 主要职责
  - 创建统一请求客户端，注入请求头（Authorization、语言、租户等）、加解密、响应格式化与错误处理
  - 在响应拦截中实现自动刷新 Token 与重新认证逻辑
- 关键点
  - 请求拦截：自动注入 Authorization 头；根据配置添加租户头；对特定接口启用请求数据加密
  - 响应拦截：统一响应格式化；错误消息拦截；自动刷新 Token 与重新认证
  - 刷新 Token：从本地存储读取刷新令牌，调用刷新接口，更新本地访问令牌
  - 重新认证：当 Token 无效或过期时，清空状态并触发登出或弹窗提示
- 调用示例路径
  - 刷新 Token 流程：[apps/web-ele/src/api/request.ts:54-68](file://apps/web-ele/src/api/request.ts#L54-L68)
  - 重新认证流程：[apps/web-ele/src/api/request.ts:36-49](file://apps/web-ele/src/api/request.ts#L36-L49)

```mermaid
flowchart TD
Start(["请求发起"]) --> Inject["注入请求头<br/>Authorization/租户/语言"]
Inject --> Encrypt{"是否加密请求?"}
Encrypt --> |是| DoEncrypt["加密请求数据并设置加密头"]
Encrypt --> |否| SendReq["发送请求"]
DoEncrypt --> SendReq
SendReq --> Resp["收到响应"]
Resp --> Decrypt{"是否加密响应?"}
Decrypt --> |是| DoDecrypt["解密响应数据"]
Decrypt --> |否| Format["格式化响应"]
DoDecrypt --> Format
Format --> AuthCheck{"是否需要刷新Token?"}
AuthCheck --> |是| Refresh["刷新Token并重试"]
AuthCheck --> |否| ErrorCheck{"是否错误?"}
Refresh --> ErrorCheck
ErrorCheck --> |是| Reauth["重新认证(登出/弹窗)"]
ErrorCheck --> |否| Done(["返回结果"])
```

**图表来源**
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

**章节来源**
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

### 认证状态管理（store/auth.ts）
- 主要职责
  - 统一处理登录、登出、获取用户信息等业务逻辑
  - 根据登录类型（用户名、手机、注册、社交）选择对应接口
  - 登录成功后拉取用户信息并写入用户与访问状态
- 关键点
  - 支持多种登录类型，内部根据类型分发到不同接口
  - 登录成功后设置访问令牌与刷新令牌，并拉取用户信息
  - 登出时尝试调用服务端登出接口，随后重置所有状态并跳转登录页
  - 登录成功后根据用户首页或默认首页进行路由跳转
- 调用示例路径
  - 登录入口：[apps/web-ele/src/store/auth.ts:39-108](file://apps/web-ele/src/store/auth.ts#L39-L108)
  - 登出入口：[apps/web-ele/src/store/auth.ts:110-131](file://apps/web-ele/src/store/auth.ts#L110-L131)
  - 获取用户信息：[apps/web-ele/src/store/auth.ts:133-144](file://apps/web-ele/src/store/auth.ts#L133-L144)

```mermaid
classDiagram
class AuthStore {
+loginLoading
+authLogin(type, params, onSuccess)
+logout(redirect)
+fetchUserInfo()
+$reset()
}
class AuthApi {
+loginApi(data)
+refreshTokenApi(refreshToken)
+logoutApi(accessToken)
+getAuthPermissionInfoApi()
}
class RequestClient {
+addRequestInterceptor()
+addResponseInterceptor()
}
AuthStore --> AuthApi : "调用"
AuthApi --> RequestClient : "使用"
```

**图表来源**
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

**章节来源**
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)

### 路由守卫与权限生成（router/guard.ts、router/access.ts）
- 主要职责
  - 在进入受控路由前校验访问令牌，若无则重定向至登录页
  - 若已登录但尚未生成动态路由，则拉取用户信息并生成可访问路由与菜单
  - 支持忽略权限访问的路由与字典数据预加载
- 关键点
  - 基础路由（如登录页）不受权限拦截
  - 未登录且非基础路由将被重定向至登录页并携带回跳地址
  - 已登录但未生成动态路由时，先拉取用户信息再生成路由
  - 生成路由后保存到访问状态，并根据回跳地址进行重定向
- 调用示例路径
  - 路由守卫逻辑：[apps/web-ele/src/router/guard.ts:51-144](file://apps/web-ele/src/router/guard.ts#L51-L144)
  - 权限生成逻辑：[apps/web-ele/src/router/access.ts:16-39](file://apps/web-ele/src/router/access.ts#L16-L39)

```mermaid
flowchart TD
Enter(["进入受控路由"]) --> IsBasic{"是否基础路由?"}
IsBasic --> |是| Allow1["放行"]
IsBasic --> |否| HasToken{"是否存在访问令牌?"}
HasToken --> |否| Redirect["重定向至登录页(携带回跳地址)"]
HasToken --> |是| Generated{"是否已生成动态路由?"}
Generated --> |是| Allow2["放行"]
Generated --> |否| LoadUser["拉取用户信息并生成路由"]
LoadUser --> Save["保存路由与菜单"]
Save --> RedirectBack["根据回跳地址重定向"]
```

**图表来源**
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)

**章节来源**
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)

### 认证页布局（layouts/auth.vue）
- 主要职责
  - 提供认证页的统一布局容器，绑定应用名称、Logo、标题与描述文案
- 关键点
  - 通过偏好设置注入应用名称与 Logo
  - 作为登录页的基础容器，承载认证相关视图
- 调用示例路径
  - 布局绑定与渲染：[apps/web-ele/src/layouts/auth.vue:14-25](file://apps/web-ele/src/layouts/auth.vue#L14-L25)

**章节来源**
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)

## 依赖关系分析
- 组件耦合
  - 认证状态管理依赖认证接口模块与请求客户端
  - 路由守卫依赖认证状态管理与权限生成模块
  - 请求客户端依赖认证接口模块用于刷新 Token
- 外部依赖
  - Element Plus 的消息与通知组件用于错误提示与成功提示
  - Vue Router 的导航守卫机制用于权限拦截与动态路由生成
  - Pinia 用于状态持久化与跨组件共享

```mermaid
graph LR
AuthStore["store/auth.ts"] --> AuthApi["api/core/auth.ts"]
AuthApi --> ReqClient["api/request.ts"]
Guard["router/guard.ts"] --> AuthStore
Guard --> Access["router/access.ts"]
Layout["layouts/auth.vue"] --> Guard
```

**图表来源**
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)

**章节来源**
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)
- [apps/web-ele/src/api/core/auth.ts:1-162](file://apps/web-ele/src/api/core/auth.ts#L1-L162)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/router/access.ts:1-42](file://apps/web-ele/src/router/access.ts#L1-L42)
- [apps/web-ele/src/layouts/auth.vue:1-26](file://apps/web-ele/src/layouts/auth.vue#L1-L26)

## 性能考量
- 请求加解密
  - 仅对明确标记加密的请求进行加解密，避免不必要的性能损耗
- 动态路由生成
  - 仅在首次登录或权限变更时生成，避免重复计算
- 字典数据预加载
  - 在权限拦截阶段异步加载字典数据，不阻塞主流程
- 进度条与提示
  - 合理使用进度条与消息提示，减少 UI 抖动与重复提示

## 故障排查指南
- 登录后无法进入受控页面
  - 检查访问令牌是否正确注入与保存
  - 确认是否已生成动态路由并写入访问状态
  - 查看路由守卫是否正确重定向
  - 参考路径：[apps/web-ele/src/router/guard.ts:51-144](file://apps/web-ele/src/router/guard.ts#L51-L144)
- Token 过期或无效
  - 检查自动刷新逻辑是否正常工作
  - 确认刷新令牌是否有效且未被服务端回收
  - 参考路径：[apps/web-ele/src/api/request.ts:54-68](file://apps/web-ele/src/api/request.ts#L54-L68)
- 登出后仍可访问受控页面
  - 确认服务端登出接口调用成功
  - 检查本地状态是否正确重置
  - 参考路径：[apps/web-ele/src/store/auth.ts:110-131](file://apps/web-ele/src/store/auth.ts#L110-L131)
- 错误提示过多或重复
  - 检查错误拦截器逻辑，避免 401 重复提示
  - 参考路径：[apps/web-ele/src/api/request.ts:152-166](file://apps/web-ele/src/api/request.ts#L152-L166)

**章节来源**
- [apps/web-ele/src/router/guard.ts:1-159](file://apps/web-ele/src/router/guard.ts#L1-L159)
- [apps/web-ele/src/api/request.ts:1-190](file://apps/web-ele/src/api/request.ts#L1-L190)
- [apps/web-ele/src/store/auth.ts:1-158](file://apps/web-ele/src/store/auth.ts#L1-L158)

## 结论
本模块通过“接口层 + 请求层 + 状态层 + 路由层”的清晰分工，实现了完整的认证与权限体系：
- 用户登录、登出、刷新 Token、权限获取与动态路由生成流程完整
- 请求层内置加解密、错误处理与自动刷新 Token，提升安全性与可用性
- 路由层在进入受控页面前进行严格校验，保障页面访问安全
建议在实际使用中结合业务场景进一步完善错误码映射与国际化提示，持续优化用户体验与安全性。

## 附录
- API 调用示例路径
  - 登录：[apps/web-ele/src/store/auth.ts:62-66](file://apps/web-ele/src/store/auth.ts#L62-L66)
  - 刷新 Token：[apps/web-ele/src/api/request.ts:75-79](file://apps/web-ele/src/api/request.ts#L75-L79)
  - 登出：[apps/web-ele/src/store/auth.ts:110-119](file://apps/web-ele/src/store/auth.ts#L110-L119)
  - 获取权限信息：[apps/web-ele/src/store/auth.ts:133-144](file://apps/web-ele/src/store/auth.ts#L133-L144)
- 安全与最佳实践
  - 严格区分加密与非加密接口，避免泄露敏感数据
  - 在路由守卫中优先检查基础路由，减少不必要的拦截
  - 登出后务必重置所有状态并清除本地 Token
  - 对于频繁失败的刷新 Token 请求，增加退避策略与告警