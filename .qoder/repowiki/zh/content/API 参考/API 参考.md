# API 参考

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
- [apps/web-antd/src/api/core/index.ts](file://apps/web-antd/src/api/core/index.ts)
- [apps/web-antd/src/api/index.ts](file://apps/web-antd/src/api/index.ts)
- [apps/web-antd/package.json](file://apps/web-antd/package.json)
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
本文件为 yudao-ui-admin-vben 前端应用的 API 参考文档，聚焦于基于 @vben/request 的统一请求客户端与核心认证相关接口。内容覆盖：
- RESTful API 的 HTTP 方法、URL 模式、请求/响应结构与认证方式
- 请求拦截器与响应拦截器的行为（含加密/解密、租户头、缓存控制等）
- 错误处理策略与常见错误码说明
- 实际使用示例与集成建议

注意：当前仓库前端仅暴露了认证相关的 API 定义与请求封装，其他业务模块（如 CRM、ERP、系统管理等）在前端以目录形式存在，但未在本参考中展开具体接口清单。

## 项目结构
前端采用多框架适配的应用形态，核心 API 封装位于 web-antd 应用中，统一通过 request.ts 创建请求客户端，并在 core/auth.ts 中导出认证相关接口。

```mermaid
graph TB
subgraph "web-antd 应用"
A["apps/web-antd/src/api/request.ts<br/>创建请求客户端与拦截器"]
B["apps/web-antd/src/api/core/auth.ts<br/>认证接口定义与实现"]
C["apps/web-antd/src/api/core/index.ts<br/>导出认证模块"]
D["apps/web-antd/src/api/index.ts<br/>聚合导出"]
end
A --> B
C --> B
D --> C
```

图表来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)

## 核心组件
- 请求客户端与拦截器
  - 基于 @vben/request 的 RequestClient 实例，支持请求头注入、租户头、缓存控制、请求/响应加解密、统一响应结构与认证刷新等能力
  - 默认响应结构约定：code 字段表示业务状态码，data 字段承载业务数据，successCode 为 0 表示成功
- 认证模块
  - 提供登录、刷新令牌、登出、权限信息、租户查询、验证码、短信登录/注册/重置密码、社交登录、SSO 登录等接口
  - 所有接口均通过 requestClient/baseRequestClient 发起请求

章节来源
- [apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)

## 架构总览
下图展示请求从发起到响应的整体流程，包括认证刷新、错误处理与加解密环节。

```mermaid
sequenceDiagram
participant Client as "调用方"
participant Req as "requestClient/baseRequestClient"
participant Inter1 as "请求拦截器"
participant Inter2 as "响应拦截器(默认)"
participant Inter3 as "响应拦截器(认证刷新)"
participant Inter4 as "响应拦截器(错误提示)"
Client->>Req : 发送请求
Req->>Inter1 : 请求前拦截<br/>注入Authorization/租户头/缓存控制/加密
Inter1-->>Req : 返回配置
Req-->>Client : 响应
Client->>Inter2 : 响应后拦截<br/>统一响应结构(code/data)
Inter2-->>Client : 标准化响应
Client->>Inter3 : 认证刷新拦截<br/>token过期时尝试刷新
Inter3-->>Client : 成功则更新token或触发重新认证
Client->>Inter4 : 错误提示拦截<br/>非401错误统一提示
Inter4-->>Client : 展示错误消息
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 详细组件分析

### 请求客户端与拦截器
- 请求拦截器
  - 注入 Authorization: Bearer <access-token>
  - 注入 Accept-Language 与租户相关头（tenant-id、visit-tenant-id）
  - 对 GET 请求添加 Cache-Control: no-cache 与 Pragma: no-cache
  - 若请求头标记 isEncrypt，则对请求体进行加密并设置加密标识头
- 响应拦截器
  - 对二进制响应（blob/arraybuffer）直接透传（排除 JSON 类型）
  - 若响应头携带加密标识，则对字符串响应体进行解密
  - 统一响应结构：code/data，successCode=0
  - 认证刷新拦截：当响应指示 token 过期时，自动调用刷新接口并更新本地 token
  - 错误提示拦截：提取后端错误信息，避免重复提示 401；其余错误统一弹窗提示

章节来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

### 认证接口一览
以下接口均通过 requestClient/baseRequestClient 发起请求，遵循统一响应结构与认证机制。

- 登录
  - 方法与路径：POST /system/auth/login
  - 请求参数：用户名、密码、验证码校验串（可选：社交登录参数）
  - 响应数据：accessToken、refreshToken、userId、expiresTime
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:69-72](file://apps/web-antd/src/api/core/auth.ts#L69-L72)

- 刷新访问令牌
  - 方法与路径：POST /system/auth/refresh-token?refreshToken={refreshToken}
  - 请求头：无（refreshToken 作为查询参数）
  - 响应数据：新的 accessToken
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:74-79](file://apps/web-antd/src/api/core/auth.ts#L74-L79)

- 退出登录
  - 方法与路径：POST /system/auth/logout
  - 请求头：Authorization: Bearer <accessToken>
  - 响应数据：无（或统一响应结构）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:81-92](file://apps/web-antd/src/api/core/auth.ts#L81-L92)

- 获取权限信息
  - 方法与路径：GET /system/auth/permission-info
  - 响应数据：权限信息对象（类型：AuthPermissionInfo）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:94-97](file://apps/web-antd/src/api/core/auth.ts#L94-L97)

- 获取租户列表
  - 方法与路径：GET /system/tenant/simple-list
  - 响应数据：租户数组（元素包含 id、name）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:99-104](file://apps/web-antd/src/api/core/auth.ts#L99-L104)

- 通过网站域名获取租户
  - 方法与路径：GET /system/tenant/get-by-website?website={website}
  - 响应数据：租户对象（id、name）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:106-111](file://apps/web-antd/src/api/core/auth.ts#L106-L111)

- 获取验证码
  - 方法与路径：POST /system/captcha/get
  - 请求参数：验证码相关参数
  - 响应数据：验证码图片或标识
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:113-116](file://apps/web-antd/src/api/core/auth.ts#L113-L116)

- 校验验证码
  - 方法与路径：POST /system/captcha/check
  - 请求参数：验证码相关参数
  - 响应数据：校验结果
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:118-121](file://apps/web-antd/src/api/core/auth.ts#L118-L121)

- 发送短信验证码
  - 方法与路径：POST /system/auth/send-sms-code
  - 请求参数：手机号、场景
  - 响应数据：发送结果
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:123-126](file://apps/web-antd/src/api/core/auth.ts#L123-L126)

- 短信验证码登录
  - 方法与路径：POST /system/auth/sms-login
  - 请求参数：手机号、验证码
  - 响应数据：登录结果（同登录接口）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:128-131](file://apps/web-antd/src/api/core/auth.ts#L128-L131)

- 注册
  - 方法与路径：POST /system/auth/register
  - 请求参数：用户名、密码、验证码校验串
  - 响应数据：注册结果
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:133-136](file://apps/web-antd/src/api/core/auth.ts#L133-L136)

- 通过短信重置密码
  - 方法与路径：POST /system/auth/reset-password
  - 请求参数：新密码、手机号、验证码
  - 响应数据：重置结果
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:138-141](file://apps/web-antd/src/api/core/auth.ts#L138-L141)

- 社交授权跳转
  - 方法与路径：GET /system/auth/social-auth-redirect?type={type}&redirectUri={redirectUri}
  - 响应数据：重定向地址或授权链接
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:143-151](file://apps/web-antd/src/api/core/auth.ts#L143-L151)

- 社交快捷登录
  - 方法与路径：POST /system/auth/social-login
  - 请求参数：type、code、state
  - 响应数据：登录结果（同登录接口）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:153-159](file://apps/web-antd/src/api/core/auth.ts#L153-L159)

- OneID SSO 登录
  - 方法与路径：POST /system/auth/sso-login
  - 请求参数：clientId、code、redirectUri
  - 响应数据：登录结果（同登录接口）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:161-172](file://apps/web-antd/src/api/core/auth.ts#L161-L172)

章节来源
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)

### 数据模型与参数说明
- 登录参数（LoginParams）
  - 字段：username、password、captchaVerification（可选）、socialType/socialCode/socialState（绑定社交登录时使用）
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:10-19](file://apps/web-antd/src/api/core/auth.ts#L10-L19)

- 登录结果（LoginResult）
  - 字段：accessToken、refreshToken、userId、expiresTime
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:21-27](file://apps/web-antd/src/api/core/auth.ts#L21-L27)

- 租户结果（TenantResult）
  - 字段：id、name
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:29-33](file://apps/web-antd/src/api/core/auth.ts#L29-L33)

- 短信验证码参数（SmsCodeParams）
  - 字段：mobile、scene
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:35-39](file://apps/web-antd/src/api/core/auth.ts#L35-L39)

- 短信登录参数（SmsLoginParams）
  - 字段：mobile、code
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:41-45](file://apps/web-antd/src/api/core/auth.ts#L41-L45)

- 注册参数（RegisterParams）
  - 字段：username、password、captchaVerification
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:47-52](file://apps/web-antd/src/api/core/auth.ts#L47-L52)

- 重置密码参数（ResetPasswordParams）
  - 字段：password、mobile、code
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:54-59](file://apps/web-antd/src/api/core/auth.ts#L54-L59)

- 社交登录参数（SocialLoginParams）
  - 字段：type、code、state
  - 示例路径：[apps/web-antd/src/api/core/auth.ts:61-66](file://apps/web-antd/src/api/core/auth.ts#L61-L66)

章节来源
- [apps/web-antd/src/api/core/auth.ts:10-66](file://apps/web-antd/src/api/core/auth.ts#L10-L66)

### 错误码与错误处理
- 统一响应结构
  - code：业务状态码，successCode=0 表示成功
  - data：业务数据
- 常见错误场景
  - 401 未认证：拦截器避免重复提示，通常触发重新认证流程
  - 其他错误：从响应体提取 error/message/msg 字段进行统一提示
- 认证刷新
  - 当响应指示 token 过期时，自动调用刷新接口并更新本地 token；若刷新失败则触发重新认证（清空 token 并引导登录）

章节来源
- [apps/web-antd/src/api/request.ts:150-184](file://apps/web-antd/src/api/request.ts#L150-L184)

### 请求/响应示例与集成指南
- 基本集成步骤
  - 引入 requestClient/baseRequestClient
  - 在调用认证接口前确保已注入必要的请求头（如 Authorization、租户头）
  - 使用统一响应结构处理返回数据
- 示例路径
  - 登录：[apps/web-antd/src/api/core/auth.ts:69-72](file://apps/web-antd/src/api/core/auth.ts#L69-L72)
  - 刷新令牌：[apps/web-antd/src/api/core/auth.ts:74-79](file://apps/web-antd/src/api/core/auth.ts#L74-L79)
  - 退出登录：[apps/web-antd/src/api/core/auth.ts:81-92](file://apps/web-antd/src/api/core/auth.ts#L81-L92)
  - 获取权限信息：[apps/web-antd/src/api/core/auth.ts:94-97](file://apps/web-antd/src/api/core/auth.ts#L94-L97)
  - 获取租户列表：[apps/web-antd/src/api/core/auth.ts:99-104](file://apps/web-antd/src/api/core/auth.ts#L99-L104)
  - 获取验证码：[apps/web-antd/src/api/core/auth.ts:113-116](file://apps/web-antd/src/api/core/auth.ts#L113-L116)
  - 校验验证码：[apps/web-antd/src/api/core/auth.ts:118-121](file://apps/web-antd/src/api/core/auth.ts#L118-L121)
  - 发送短信验证码：[apps/web-antd/src/api/core/auth.ts:123-126](file://apps/web-antd/src/api/core/auth.ts#L123-L126)
  - 短信登录：[apps/web-antd/src/api/core/auth.ts:128-131](file://apps/web-antd/src/api/core/auth.ts#L128-L131)
  - 注册：[apps/web-antd/src/api/core/auth.ts:133-136](file://apps/web-antd/src/api/core/auth.ts#L133-L136)
  - 重置密码：[apps/web-antd/src/api/core/auth.ts:138-141](file://apps/web-antd/src/api/core/auth.ts#L138-L141)
  - 社交授权跳转：[apps/web-antd/src/api/core/auth.ts:143-151](file://apps/web-antd/src/api/core/auth.ts#L143-L151)
  - 社交登录：[apps/web-antd/src/api/core/auth.ts:153-159](file://apps/web-antd/src/api/core/auth.ts#L153-L159)
  - SSO 登录：[apps/web-antd/src/api/core/auth.ts:161-172](file://apps/web-antd/src/api/core/auth.ts#L161-L172)

## 依赖关系分析
- 模块导出
  - apps/web-antd/src/api/index.ts 聚合导出 core 模块
  - apps/web-antd/src/api/core/index.ts 导出认证模块
- 外部依赖
  - @vben/request：提供 RequestClient 与拦截器扩展点
  - @vben/preferences、@vben/hooks、@vben/stores、@vben/utils：用于配置读取、国际化、权限存储与加解密工具
- 应用依赖
  - apps/web-antd/package.json 中声明了 @vben/request 等工作区依赖

```mermaid
graph LR
A["@vben/request<br/>RequestClient/拦截器"] --> B["apps/web-antd/src/api/request.ts"]
C["@vben/preferences"] --> B
D["@vben/hooks"] --> B
E["@vben/stores"] --> B
F["@vben/utils"] --> B
G["apps/web-antd/src/api/core/auth.ts"] --> B
H["apps/web-antd/src/api/core/index.ts"] --> G
I["apps/web-antd/src/api/index.ts"] --> H
```

图表来源
- [apps/web-antd/src/api/request.ts:4-15](file://apps/web-antd/src/api/request.ts#L4-L15)
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/package.json:28-45](file://apps/web-antd/package.json#L28-L45)

章节来源
- [apps/web-antd/src/api/request.ts:4-15](file://apps/web-antd/src/api/request.ts#L4-L15)
- [apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
- [apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2)
- [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
- [apps/web-antd/package.json:28-45](file://apps/web-antd/package.json#L28-L45)

## 性能考量
- 缓存控制：对 GET 请求强制禁用缓存，避免陈旧数据
- 二进制响应：对 blob/arraybuffer 类型直接透传，减少不必要的解析开销
- 加解密：仅在明确标记 isEncrypt 时进行加解密，避免对常规文本请求引入额外 CPU 开销
- 统一响应结构：简化前端分支判断，提升处理效率

## 故障排查指南
- 401 未认证
  - 现象：出现“账号未登录”提示且自动跳转登录页
  - 处理：确认本地 token 是否存在且有效；若启用刷新，检查刷新流程是否成功
  - 参考路径：[apps/web-antd/src/api/request.ts:178-182](file://apps/web-antd/src/api/request.ts#L178-L182)
- 刷新失败
  - 现象：刷新 token 后仍报错
  - 处理：检查 refreshToken 是否正确；确认刷新接口返回的新 token 是否可用；必要时触发重新认证
  - 参考路径：[apps/web-antd/src/api/request.ts:54-68](file://apps/web-antd/src/api/request.ts#L54-L68)
- 加解密异常
  - 现象：请求加密失败或响应解密失败
  - 处理：检查 isEncrypt 标记与加密头；确认服务端与客户端加密配置一致
  - 参考路径：[apps/web-antd/src/api/request.ts:97-109](file://apps/web-antd/src/api/request.ts#L97-L109), [apps/web-antd/src/api/request.ts:134-144](file://apps/web-antd/src/api/request.ts#L134-L144)
- 错误提示不一致
  - 现象：后端返回字段不统一导致提示缺失
  - 处理：确保后端返回 error/message/msg 之一；前端已按优先级提取
  - 参考路径：[apps/web-antd/src/api/request.ts:174-182](file://apps/web-antd/src/api/request.ts#L174-L182)

章节来源
- [apps/web-antd/src/api/request.ts:54-68](file://apps/web-antd/src/api/request.ts#L54-L68)
- [apps/web-antd/src/api/request.ts:97-109](file://apps/web-antd/src/api/request.ts#L97-L109)
- [apps/web-antd/src/api/request.ts:134-144](file://apps/web-antd/src/api/request.ts#L134-L144)
- [apps/web-antd/src/api/request.ts:174-182](file://apps/web-antd/src/api/request.ts#L174-L182)

## 结论
本参考文档梳理了 yudao-ui-admin-vben 前端认证相关 API 的设计与使用要点，明确了请求/响应规范、认证刷新机制与错误处理策略。建议在集成时严格遵循统一响应结构与请求拦截器行为，确保跨模块的一致性与可维护性。

## 附录
- 快速索引
  - 认证接口定义：[apps/web-antd/src/api/core/auth.ts:69-173](file://apps/web-antd/src/api/core/auth.ts#L69-L173)
  - 请求客户端与拦截器：[apps/web-antd/src/api/request.ts:27-187](file://apps/web-antd/src/api/request.ts#L27-L187)
  - 模块导出入口：[apps/web-antd/src/api/core/index.ts:1-2](file://apps/web-antd/src/api/core/index.ts#L1-L2), [apps/web-antd/src/api/index.ts:1-2](file://apps/web-antd/src/api/index.ts#L1-L2)
  - 应用依赖：[apps/web-antd/package.json:28-45](file://apps/web-antd/package.json#L28-L45)
