# 告警管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/iot/alert/config/index.ts](file://apps/web-antd/src/api/iot/alert/config/index.ts)
- [apps/web-antd/src/api/iot/alert/record/index.ts](file://apps/web-antd/src/api/iot/alert/record/index.ts)
- [apps/web-antd/src/api/iot/device/device/index.ts](file://apps/web-antd/src/api/iot/device/device/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/api/core/auth.ts](file://apps/web-antd/src/api/core/auth.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向物联网场景下的告警管理 API，系统性梳理告警规则配置、告警触发、告警处理、历史告警记录查询等能力，并结合设备维度的阈值与通知配置，提供统一的接口规范说明。文档同时给出告警自动化处理、告警升级机制与统计分析的扩展建议，帮助开发者快速集成与落地。

## 项目结构
告警管理 API 主要位于前端应用的 IoT 子模块中，采用按功能域划分的组织方式：
- 告警配置：负责告警规则的增删改查、启停与简单列表查询
- 告警记录：负责历史告警的分页查询、详情、处理与批量处理
- 设备：提供设备分页、详情、属性、消息等能力，支撑告警上下文与阈值设置
- 请求封装：统一的请求客户端与拦截器，负责鉴权、加密、响应格式化与错误处理
- 认证：提供登录、刷新 Token、登出等基础能力

```mermaid
graph TB
subgraph "前端应用"
AC["告警配置 API<br/>/iot/alert-config/*"]
AR["告警记录 API<br/>/iot/alert-record/*"]
DEV["设备 API<br/>/iot/device/*"]
REQ["请求客户端<br/>封装与拦截器"]
AUTH["认证 API<br/>/system/*"]
end
AC --> REQ
AR --> REQ
DEV --> REQ
AUTH --> REQ
```

图表来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:38-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L38-L94)
- [apps/web-antd/src/api/iot/alert/record/index.ts:42-82](file://apps/web-antd/src/api/iot/alert/record/index.ts#L42-L82)
- [apps/web-antd/src/api/iot/device/device/index.ts:77-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L77-L234)
- [apps/web-antd/src/api/request.ts:27-191](file://apps/web-antd/src/api/request.ts#L27-L191)
- [apps/web-antd/src/api/core/auth.ts:75-91](file://apps/web-antd/src/api/core/auth.ts#L75-L91)

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 核心组件
- 告警配置 API：提供告警规则的分页查询、详情、新增、修改、删除、批量删除、启停与简单列表等能力
- 告警记录 API：提供历史告警的分页查询、详情、处理、批量处理、删除与批量删除等能力
- 设备 API：提供设备分页、详情、属性、消息、导入导出、认证信息等能力，为告警提供上下文与阈值载体
- 请求客户端：统一封装请求与响应拦截器，支持鉴权头注入、租户头、响应解密、错误提示等
- 认证 API：提供登录、刷新 Token、登出等基础能力，保障请求客户端的访问令牌有效性

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:38-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L38-L94)
- [apps/web-antd/src/api/iot/alert/record/index.ts:42-82](file://apps/web-antd/src/api/iot/alert/record/index.ts#L42-L82)
- [apps/web-antd/src/api/iot/device/device/index.ts:77-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L77-L234)
- [apps/web-antd/src/api/request.ts:27-191](file://apps/web-antd/src/api/request.ts#L27-L191)
- [apps/web-antd/src/api/core/auth.ts:75-91](file://apps/web-antd/src/api/core/auth.ts#L75-L91)

## 架构总览
告警管理 API 的调用链路遵循“前端组件 -> API 封装 -> 请求客户端 -> 后端服务”的模式。请求客户端在请求阶段注入鉴权与租户信息，在响应阶段进行统一解密与错误处理，确保调用的一致性与安全性。

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "告警/设备 API"
participant Req as "请求客户端"
participant Auth as "认证 API"
participant Srv as "后端服务"
UI->>API : 调用告警/设备接口
API->>Req : 发起 HTTP 请求
Req->>Auth : 刷新/校验 Token必要时
Auth-->>Req : 返回新的访问令牌
Req->>Srv : 带鉴权与租户头的请求
Srv-->>Req : 返回响应可能含加密数据
Req-->>API : 解密并标准化响应
API-->>UI : 返回业务结果
```

图表来源
- [apps/web-antd/src/api/request.ts:75-191](file://apps/web-antd/src/api/request.ts#L75-L191)
- [apps/web-antd/src/api/core/auth.ts:75-91](file://apps/web-antd/src/api/core/auth.ts#L75-L91)

## 详细组件分析

### 告警配置 API
- 功能范围
  - 分页查询告警规则
  - 查询告警规则详情
  - 新增告警规则
  - 修改告警规则
  - 删除单条告警规则
  - 批量删除告警规则
  - 启用/禁用告警规则
  - 获取告警规则简单列表
- 关键接口
  - 分页查询：GET /iot/alert-config/page
  - 详情查询：GET /iot/alert-config/get?id={id}
  - 新增：POST /iot/alert-config/create
  - 修改：PUT /iot/alert-config/update
  - 删除：DELETE /iot/alert-config/delete?id={id}
  - 批量删除：DELETE /iot/alert-config/delete-list
  - 启停：PUT /iot/alert-config/toggle
  - 简单列表：GET /iot/alert-config/simple-list
- 数据模型要点
  - 规则名称、描述、级别、状态、关联场景规则、接收人与接收方式等
  - 支持启用/禁用控制与简单列表用于下拉选择

```mermaid
flowchart TD
Start(["开始"]) --> List["分页查询规则"]
List --> Detail["详情查询"]
Detail --> Create["新增规则"]
Detail --> Update["修改规则"]
Detail --> Delete["删除规则"]
Detail --> Toggle["启停规则"]
Detail --> Simple["简单列表"]
Create --> End(["结束"])
Update --> End
Delete --> End
Toggle --> End
Simple --> End
```

图表来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:38-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L38-L94)

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)

### 告警记录 API
- 功能范围
  - 分页查询历史告警
  - 查询告警记录详情
  - 处理单条告警记录
  - 批量处理告警记录
  - 删除单条告警记录
  - 批量删除告警记录
- 关键接口
  - 分页查询：GET /iot/alert-record/page
  - 详情查询：GET /iot/alert-record/get?id={id}
  - 处理：PUT /iot/alert-record/process
  - 批量处理：PUT /iot/alert-record/batch-process
  - 删除：DELETE /iot/alert-record/delete?id={id}
  - 批量删除：DELETE /iot/alert-record/delete-list
- 数据模型要点
  - 包含规则 ID/名称/级别、设备 ID/名称、产品 ID/名称、告警消息、处理状态/备注/时间、创建时间等

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "告警记录 API"
participant Req as "请求客户端"
participant Srv as "后端服务"
UI->>API : 调用分页查询
API->>Req : GET /iot/alert-record/page
Req->>Srv : 发送请求
Srv-->>Req : 返回分页数据
Req-->>API : 标准化响应
API-->>UI : 渲染列表
UI->>API : 调用处理接口
API->>Req : PUT /iot/alert-record/process
Req->>Srv : 发送请求
Srv-->>Req : 返回处理结果
Req-->>API : 标准化响应
API-->>UI : 更新状态
```

图表来源
- [apps/web-antd/src/api/iot/alert/record/index.ts:42-82](file://apps/web-antd/src/api/iot/alert/record/index.ts#L42-L82)
- [apps/web-antd/src/api/request.ts:150-184](file://apps/web-antd/src/api/request.ts#L150-L184)

章节来源
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)

### 设备 API（支撑告警上下文）
- 功能范围
  - 设备分页、详情、新增、修改、删除、批量删除
  - 设备导入模板下载、导入、导出
  - 设备属性最新值与历史值查询
  - 设备消息分页、配对分页与消息发送
  - 设备认证信息查询
  - 网关与子设备绑定/解绑、子设备列表查询
- 关键接口
  - 分页：GET /iot/device/page
  - 详情：GET /iot/device/get?id={id}
  - 新增：POST /iot/device/create
  - 修改：PUT /iot/device/update
  - 删除：DELETE /iot/device/delete?id={id}
  - 批量删除：DELETE /iot/device/delete-list
  - 属性最新值：GET /iot/device/property/get-latest
  - 属性历史值：GET /iot/device/property/history-list
  - 消息分页：GET /iot/device/message/page
  - 消息发送：POST /iot/device/message/send
  - 认证信息：GET /iot/device/get-auth-info
  - 绑定网关：PUT /iot/device/bind-gateway
  - 解绑网关：PUT /iot/device/unbind-gateway
  - 子设备列表：GET /iot/device/sub-device-list
  - 未绑定子设备分页：GET /iot/device/unbound-sub-device-page
- 数据模型要点
  - 设备基本信息、分组、产品、在线状态、经纬度、配置等
  - 属性包含标识符、值、更新时间、数据类型与规格等

```mermaid
classDiagram
class 设备 {
+id
+设备名称
+产品编号
+设备状态
+在线时间
+离线时间
+激活时间
+经纬度
+配置
}
class 设备属性 {
+标识符
+值
+更新时间
+数据类型
+数据规格
}
class 设备消息 {
+设备编号
+方法
+参数
}
设备 "1" --> "*" 设备属性 : "拥有"
设备 "1" --> "*" 设备消息 : "产生"
```

图表来源
- [apps/web-antd/src/api/iot/device/device/index.ts:5-74](file://apps/web-antd/src/api/iot/device/device/index.ts#L5-L74)
- [apps/web-antd/src/api/iot/device/device/index.ts:162-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L162-L234)

章节来源
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)

### 请求客户端与认证
- 请求客户端
  - 注入鉴权头（Bearer Token）、语言头、租户头与访问租户头
  - 对 GET 请求添加防缓存头
  - 支持请求/响应加解密（按需）
- 响应拦截器
  - 统一响应格式化（code/data 字段映射）
  - 自动刷新 Token 并处理过期
  - 错误提示与 401 特殊处理
- 认证 API
  - 刷新访问令牌：POST /system/auth/refresh-token
  - 登出：POST /system/auth/logout
  - 其他登录、验证码、社交登录等能力

```mermaid
flowchart TD
ReqStart["请求发起"] --> AddHeaders["注入鉴权/租户/语言头"]
AddHeaders --> EncryptCheck{"是否加密请求?"}
EncryptCheck --> |是| Encrypt["加密请求体并设置加密头"]
EncryptCheck --> |否| Send["发送请求"]
Encrypt --> Send
Send --> Resp["收到响应"]
Resp --> DecryptCheck{"响应是否加密?"}
DecryptCheck --> |是| Decrypt["解密响应"]
DecryptCheck --> |否| Format["格式化响应"]
Decrypt --> Format
Format --> AuthCheck["鉴权/错误处理"]
AuthCheck --> ReqEnd["返回给调用方"]
```

图表来源
- [apps/web-antd/src/api/request.ts:75-191](file://apps/web-antd/src/api/request.ts#L75-L191)
- [apps/web-antd/src/api/core/auth.ts:75-91](file://apps/web-antd/src/api/core/auth.ts#L75-L91)

章节来源
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 依赖关系分析
- 告警配置与告警记录均依赖请求客户端进行网络通信与统一拦截处理
- 设备 API 为告警提供上下文（设备、属性、消息），支撑阈值设置与告警触发
- 认证 API 为请求客户端提供 Token 刷新与登出能力，保证访问安全

```mermaid
graph LR
AC["告警配置 API"] --> REQ["请求客户端"]
AR["告警记录 API"] --> REQ
DEV["设备 API"] --> REQ
AUTH["认证 API"] --> REQ
REQ --> Srv["后端服务"]
```

图表来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:38-94](file://apps/web-antd/src/api/iot/alert/config/index.ts#L38-L94)
- [apps/web-antd/src/api/iot/alert/record/index.ts:42-82](file://apps/web-antd/src/api/iot/alert/record/index.ts#L42-L82)
- [apps/web-antd/src/api/iot/device/device/index.ts:77-234](file://apps/web-antd/src/api/iot/device/device/index.ts#L77-L234)
- [apps/web-antd/src/api/request.ts:27-191](file://apps/web-antd/src/api/request.ts#L27-L191)
- [apps/web-antd/src/api/core/auth.ts:75-91](file://apps/web-antd/src/api/core/auth.ts#L75-L91)

章节来源
- [apps/web-antd/src/api/iot/alert/config/index.ts:1-95](file://apps/web-antd/src/api/iot/alert/config/index.ts#L1-L95)
- [apps/web-antd/src/api/iot/alert/record/index.ts:1-83](file://apps/web-antd/src/api/iot/alert/record/index.ts#L1-L83)
- [apps/web-antd/src/api/iot/device/device/index.ts:1-235](file://apps/web-antd/src/api/iot/device/device/index.ts#L1-L235)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [apps/web-antd/src/api/core/auth.ts:1-173](file://apps/web-antd/src/api/core/auth.ts#L1-L173)

## 性能考虑
- 分页查询：优先使用分页接口，避免一次性加载大量历史告警或设备数据
- 批量操作：批量删除与批量处理可显著降低请求次数，提升交互效率
- 防缓存策略：GET 请求已自动添加防缓存头，确保数据一致性
- 加解密：仅在必要时开启请求/响应加解密，避免额外开销
- 错误处理：统一错误提示与 401 特例处理，减少重复提示与无意义重试

## 故障排查指南
- 401 未授权
  - 现象：接口返回 401，前端可能弹出登录窗口
  - 处理：检查 Token 是否过期；若启用刷新机制，确认刷新流程是否成功
- 响应解密失败
  - 现象：响应为加密字符串且解密报错
  - 处理：确认服务端加密开关与客户端解密配置一致；检查加密头是否正确传递
- 导出/上传异常
  - 现象：导出 Excel 或上传文件失败
  - 处理：确认请求头中是否包含正确的租户信息；检查文件大小与格式限制
- 批量操作参数
  - 现象：批量删除或批量处理无效
  - 处理：确认 ids 参数是否正确拼接为逗号分隔的字符串

章节来源
- [apps/web-antd/src/api/request.ts:169-184](file://apps/web-antd/src/api/request.ts#L169-L184)
- [apps/web-antd/src/api/request.ts:129-146](file://apps/web-antd/src/api/request.ts#L129-L146)
- [apps/web-antd/src/api/iot/alert/record/index.ts:78-82](file://apps/web-antd/src/api/iot/alert/record/index.ts#L78-L82)

## 结论
本文档基于现有前端 API 文件，系统梳理了物联网告警管理的关键接口与调用链路，明确了告警配置、告警记录与设备支撑能力的边界与协作关系。建议在实际后端实现中补充告警升级、自动化处理与统计分析等扩展能力，并完善接口文档与错误码规范，以进一步提升系统的可观测性与可维护性。

## 附录
- 常用接口清单
  - 告警配置
    - 分页查询：GET /iot/alert-config/page
    - 详情查询：GET /iot/alert-config/get?id={id}
    - 新增：POST /iot/alert-config/create
    - 修改：PUT /iot/alert-config/update
    - 删除：DELETE /iot/alert-config/delete?id={id}
    - 批量删除：DELETE /iot/alert-config/delete-list
    - 启停：PUT /iot/alert-config/toggle
    - 简单列表：GET /iot/alert-config/simple-list
  - 历史告警
    - 分页查询：GET /iot/alert-record/page
    - 详情查询：GET /iot/alert-record/get?id={id}
    - 处理：PUT /iot/alert-record/process
    - 批量处理：PUT /iot/alert-record/batch-process
    - 删除：DELETE /iot/alert-record/delete?id={id}
    - 批量删除：DELETE /iot/alert-record/delete-list
  - 设备
    - 分页：GET /iot/device/page
    - 详情：GET /iot/device/get?id={id}
    - 新增：POST /iot/device/create
    - 修改：PUT /iot/device/update
    - 删除：DELETE /iot/device/delete?id={id}
    - 批量删除：DELETE /iot/device/delete-list
    - 属性最新值：GET /iot/device/property/get-latest
    - 属性历史值：GET /iot/device/property/history-list
    - 消息分页：GET /iot/device/message/page
    - 消息发送：POST /iot/device/message/send
    - 认证信息：GET /iot/device/get-auth-info
    - 绑定网关：PUT /iot/device/bind-gateway
    - 解绑网关：PUT /iot/device/unbind-gateway
    - 子设备列表：GET /iot/device/sub-device-list
    - 未绑定子设备分页：GET /iot/device/unbound-sub-device-page
  - 认证
    - 刷新 Token：POST /system/auth/refresh-token
    - 登出：POST /system/auth/logout