# Pay 支付 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/pay/app/index.ts](file://apps/web-antd/src/api/pay/app/index.ts)
- [apps/web-antd/src/api/pay/channel/index.ts](file://apps/web-antd/src/api/pay/channel/index.ts)
- [apps/web-antd/src/api/pay/order/index.ts](file://apps/web-antd/src/api/pay/order/index.ts)
- [apps/web-antd/src/api/pay/refund/index.ts](file://apps/web-antd/src/api/pay/refund/index.ts)
- [apps/web-antd/src/api/pay/transfer/index.ts](file://apps/web-antd/src/api/pay/transfer/index.ts)
- [apps/web-antd/src/api/pay/notify/index.ts](file://apps/web-antd/src/api/pay/notify/index.ts)
- [packages/constants/src/biz-pay-enum.ts](file://packages/constants/src/biz-pay-enum.ts)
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
本文件为 Pay 支付模块的 API 文档，覆盖支付渠道、支付订单、退款管理、转账管理、支付通知与对账等能力。文档面向前端与后端开发者，提供接口规范、数据模型、调用流程、错误处理与安全建议，帮助快速集成第三方支付通道并稳定运行。

## 项目结构
Pay 模块在前端以 API 命名空间与函数形式组织，按功能域拆分为应用、渠道、订单、退款、转账、通知等子模块；同时通过常量包提供支付相关枚举定义，统一状态与类型。

```mermaid
graph TB
subgraph "前端 Pay API"
A["应用管理<br/>app/index.ts"]
B["支付渠道<br/>channel/index.ts"]
C["支付订单<br/>order/index.ts"]
D["退款管理<br/>refund/index.ts"]
E["转账管理<br/>transfer/index.ts"]
F["支付通知<br/>notify/index.ts"]
end
subgraph "常量与枚举"
G["业务支付枚举<br/>biz-pay-enum.ts"]
end
A --> G
B --> G
C --> G
D --> G
E --> G
F --> G
```

图表来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)
- [packages/constants/src/biz-pay-enum.ts:1-106](file://packages/constants/src/biz-pay-enum.ts#L1-L106)

章节来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)
- [packages/constants/src/biz-pay-enum.ts:1-106](file://packages/constants/src/biz-pay-enum.ts#L1-L106)

## 核心组件
- 应用管理：负责支付应用的增删改查、状态变更与列表查询，支撑多商户/多应用隔离。
- 支付渠道：负责渠道配置、费率、状态与绑定应用关系的维护。
- 支付订单：负责订单提交、查询、导出与明细获取，支持同步刷新与异步回调。
- 退款管理：负责退款订单的分页、详情、导出与下载。
- 转账管理：负责转账单的分页、详情、导出与下载。
- 支付通知：负责通知任务的分页、详情查询，便于对账与重试。

章节来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)

## 架构总览
下图展示前端 Pay API 的调用关系与数据流，体现各模块之间的职责边界与协作方式。

```mermaid
graph TB
Client["客户端/业务系统"] --> OM["订单模块(order/index.ts)"]
Client --> RM["退款模块(refund/index.ts)"]
Client --> TM["转账模块(transfer/index.ts)"]
Client --> NM["通知模块(notify/index.ts)"]
OM --> CM["渠道模块(channel/index.ts)"]
OM --> AM["应用模块(app/index.ts)"]
RM --> AM
TM --> AM
NM --> AM
AM --> CE["业务枚举(biz-pay-enum.ts)"]
CM --> CE
OM --> CE
RM --> CE
TM --> CE
NM --> CE
```

图表来源
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [packages/constants/src/biz-pay-enum.ts:1-106](file://packages/constants/src/biz-pay-enum.ts#L1-L106)

## 详细组件分析

### 支付应用（App）
- 功能：应用信息维护、状态变更、分页查询、详情获取、列表拉取。
- 关键接口
  - 分页查询：GET /pay/app/page
  - 详情查询：GET /pay/app/get?id=...
  - 创建：POST /pay/app/create
  - 更新：PUT /pay/app/update
  - 更新状态：PUT /pay/app/update-status
  - 删除：DELETE /pay/app/delete?id=...
  - 列表：GET /pay/app/list
- 数据模型要点
  - 字段包含应用标识、密钥、名称、状态、备注、各类回调地址、所属商户与可用渠道集合等。
- 典型用途
  - 多商户隔离与权限控制
  - 统一回调地址配置
  - 渠道可用性开关

章节来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)

### 支付渠道（Channel）
- 功能：渠道配置、状态、费率与绑定应用关系维护。
- 关键接口
  - 获取详情：GET /pay/channel/get?appId=&code=
  - 创建：POST /pay/channel/create
  - 更新：PUT /pay/channel/update
- 数据模型要点
  - 包含渠道编码、配置 JSON、状态、备注、费率、绑定应用 ID 等。

章节来源
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)

### 支付订单（Order）
- 功能：订单提交、查询、明细、导出与分页。
- 关键接口
  - 分页查询：GET /pay/order/page
  - 订单详情：GET /pay/order/get?id=&sync=
  - 明细：GET /pay/order/get-detail?id=...
  - 提交：POST /pay/order/submit
  - 导出：DOWNLOAD /pay/order/export-excel
- 数据模型要点
  - 包含订单号、金额、手续费、状态、过期时间、成功时间、回调时间、退款统计、渠道用户标识、渠道订单号、扩展字段等。
- 流程要点
  - 提交后由后端选择渠道并生成支付参数
  - 支付完成后由渠道回调更新状态
  - 可选同步刷新状态

```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 订单模块 as "订单模块(order/index.ts)"
participant 后端 as "后端服务"
客户端->>订单模块 : "提交订单(POST /pay/order/submit)"
订单模块->>后端 : "提交订单参数"
后端-->>订单模块 : "返回支付参数/跳转信息"
订单模块-->>客户端 : "支付参数/跳转信息"
Note over 客户端,后端 : "渠道完成支付后回调后端"
客户端->>订单模块 : "查询订单(GET /pay/order/get)"
订单模块->>后端 : "查询订单"
后端-->>订单模块 : "返回最新状态"
订单模块-->>客户端 : "订单状态"
```

图表来源
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)

章节来源
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)

### 退款管理（Refund）
- 功能：退款订单的分页、详情、导出与下载。
- 关键接口
  - 分页查询：GET /pay/refund/page
  - 详情查询：GET /pay/refund/get?id=...
  - 导出：DOWNLOAD /pay/refund/export-excel
- 数据模型要点
  - 包含商户与应用标识、渠道信息、订单与交易号、商户退款单号、通知地址与状态、金额与费用、原因、渠道返回码与消息、扩展信息、过期与成功时间、通知时间等。

```mermaid
flowchart TD
Start(["发起退款"]) --> Submit["提交退款请求"]
Submit --> Wait["等待渠道处理"]
Wait --> Status{"渠道返回结果"}
Status --> |成功| Success["更新成功时间/状态"]
Status --> |失败| Fail["记录错误码/消息"]
Success --> Notify["发送退款通知"]
Fail --> Retry["根据策略重试或人工介入"]
Notify --> Export["导出退款记录"]
Retry --> Export
Export --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)

章节来源
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)

### 转账管理（Transfer）
- 功能：转账单的分页、详情、导出与下载。
- 关键接口
  - 分页查询：GET /pay/transfer/page
  - 详情查询：GET /pay/transfer/get?id=...
  - 导出：DOWNLOAD /pay/transfer/export-excel
- 数据模型要点
  - 包含转账单号、应用与渠道信息、商户转账单号、收款人信息、价格、状态、成功时间、通知地址与渠道回调数据等。

章节来源
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)

### 支付通知（Notify）
- 功能：通知任务的分页、详情查询，用于对账与重试。
- 关键接口
  - 分页查询：GET /pay/notify/page
  - 详情查询：GET /pay/notify/get-detail?id=...
- 数据模型要点
  - 包含任务 ID、应用与名称、类型、数据 ID、状态、商户单号、下次通知时间、通知次数与最大次数、创建/更新时间、日志等。

章节来源
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)

### 业务枚举（Biz Pay Enum）
- 功能：统一支付相关枚举，包括渠道类型、展示模式、支付类型与订单状态。
- 主要枚举
  - 支付渠道：微信 JSAPI、小程序、APP、Native、WAP、条码、钱包、模拟支付等
  - 展示模式：URL、IFRAME、FORM、二维码、APP
  - 支付类型：WECHAT、ALIPAY、MOCK
  - 订单状态：未支付、已支付、已关闭

章节来源
- [packages/constants/src/biz-pay-enum.ts:1-106](file://packages/constants/src/biz-pay-enum.ts#L1-L106)

## 依赖关系分析
- 模块内聚：各模块围绕单一职责划分清晰，应用与渠道为订单/退款/转账提供基础配置。
- 模块耦合：订单/退款/转账均依赖应用与渠道配置；通知模块独立于业务操作，但与应用关联。
- 外部依赖：通过统一请求客户端封装 HTTP 调用，便于拦截器、鉴权与错误处理集中管理。

```mermaid
graph LR
AM["应用模块"] --> CM["渠道模块"]
OM["订单模块"] --> AM
OM --> CM
RM["退款模块"] --> AM
TM["转账模块"] --> AM
NM["通知模块"] --> AM
```

图表来源
- [apps/web-antd/src/api/pay/app/index.ts:1-65](file://apps/web-antd/src/api/pay/app/index.ts#L1-L65)
- [apps/web-antd/src/api/pay/channel/index.ts:1-33](file://apps/web-antd/src/api/pay/channel/index.ts#L1-L33)
- [apps/web-antd/src/api/pay/order/index.ts:1-74](file://apps/web-antd/src/api/pay/order/index.ts#L1-L74)
- [apps/web-antd/src/api/pay/refund/index.ts:1-60](file://apps/web-antd/src/api/pay/refund/index.ts#L1-L60)
- [apps/web-antd/src/api/pay/transfer/index.ts:1-53](file://apps/web-antd/src/api/pay/transfer/index.ts#L1-L53)
- [apps/web-antd/src/api/pay/notify/index.ts:1-41](file://apps/web-antd/src/api/pay/notify/index.ts#L1-L41)

## 性能考虑
- 分页查询：优先使用分页接口，避免一次性加载大量数据。
- 导出能力：导出接口采用下载方式，注意并发与文件大小限制。
- 同步刷新：仅在必要时使用同步刷新订单状态，减少不必要的后端压力。
- 缓存策略：对应用与渠道配置可做本地缓存，降低重复请求。

## 故障排查指南
- 订单状态异常
  - 确认回调地址是否正确配置且可达
  - 使用订单详情接口核对渠道订单号与扩展字段
  - 必要时启用同步刷新确认最终状态
- 退款失败
  - 查看退款通知中的渠道错误码与消息
  - 根据错误类型进行重试或人工干预
  - 对异常订单导出记录以便审计
- 通知重试
  - 通过通知模块查看任务状态与日志
  - 调整最大通知次数与重试间隔
- 回调安全
  - 校验签名与来源 IP 白名单
  - 防重放攻击：基于商户单号/渠道单号去重
  - 记录完整回调报文，便于定位问题

## 结论
Pay 支付模块通过清晰的领域划分与统一的枚举体系，提供了从应用配置到订单、退款、转账与通知的全链路能力。结合本文档的接口规范与最佳实践，可高效对接主流第三方支付通道并构建稳健的支付系统。

## 附录

### 接口一览（按模块）
- 应用管理
  - GET /pay/app/page
  - GET /pay/app/get?id=...
  - POST /pay/app/create
  - PUT /pay/app/update
  - PUT /pay/app/update-status
  - DELETE /pay/app/delete?id=...
  - GET /pay/app/list
- 支付渠道
  - GET /pay/channel/get?appId=&code=
  - POST /pay/channel/create
  - PUT /pay/channel/update
- 支付订单
  - GET /pay/order/page
  - GET /pay/order/get?id=&sync=
  - GET /pay/order/get-detail?id=...
  - POST /pay/order/submit
  - DOWNLOAD /pay/order/export-excel
- 退款管理
  - GET /pay/refund/page
  - GET /pay/refund/get?id=...
  - DOWNLOAD /pay/refund/export-excel
- 转账管理
  - GET /pay/transfer/page
  - GET /pay/transfer/get?id=...
  - DOWNLOAD /pay/transfer/export-excel
- 支付通知
  - GET /pay/notify/page
  - GET /pay/notify/get-detail?id=...

### 数据模型速览（关键字段）
- 应用（App）
  - 标识、密钥、名称、状态、备注、回调地址、商户信息、可用渠道
- 渠道（Channel）
  - 编码、配置、状态、费率、绑定应用
- 订单（Order）
  - 订单号、金额、手续费、状态、过期/成功时间、退款统计、渠道信息
- 退款（Refund）
  - 商户与应用标识、渠道信息、订单/交易号、金额、状态、错误码/消息、通知信息
- 转账（Transfer）
  - 单号、收款人信息、价格、状态、成功时间、通知信息
- 通知（Notify）
  - 任务ID、应用信息、类型、数据ID、状态、下次通知时间、通知次数、日志