# 统计分析 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/mall/statistics/trade.ts](file://apps/web-antd/src/api/mall/statistics/trade.ts)
- [apps/web-antd/src/api/mall/statistics/member.ts](file://apps/web-antd/src/api/mall/statistics/member.ts)
- [apps/web-antd/src/api/mall/statistics/product.ts](file://apps/web-antd/src/api/mall/statistics/product.ts)
- [apps/web-antd/src/api/mall/statistics/pay.ts](file://apps/web-antd/src/api/mall/statistics/pay.ts)
- [apps/web-antd/src/api/mall/statistics/common.ts](file://apps/web-antd/src/api/mall/statistics/common.ts)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts](file://apps/web-antd/src/api/erp/statistics/sale/index.ts)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts)
- [apps/web-antd/src/api/crm/statistics/funnel.ts](file://apps/web-antd/src/api/crm/statistics/funnel.ts)
- [apps/web-antd/src/api/crm/statistics/performance.ts](file://apps/web-antd/src/api/crm/statistics/performance.ts)
- [apps/web-antd/src/api/iot/statistics/index.ts](file://apps/web-antd/src/api/iot/statistics/index.ts)
- [apps/web-antd/src/api/mp/statistics/index.ts](file://apps/web-antd/src/api/mp/statistics/index.ts)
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
本文件系统性梳理与统计分析相关的 API，覆盖以下核心业务指标与能力：
- 商品销售统计：浏览/收藏/下单/支付/售后等多维指标，支持排行榜与导出
- 会员增长分析：注册、访问、充值、消费、性别/地区/终端分布等
- 订单交易统计：支付金额、订单数量、对比趋势、订单状态分布
- 收入利润分析：钱包充值、销售/采购金额、时间段汇总
- 流量来源分析：小程序/公众号侧的消息发送、用户增减、接口分析
- 转化率统计：CRM 销售漏斗、商机转化率、员工业绩对比
- 高级分析能力：时间维度查询、业务指标计算、图表数据生成、报表导出

同时给出接口规范、调用流程、可视化集成建议与常见问题排查。

## 项目结构
统计分析 API 分布在多模块下，按业务域划分清晰：
- 商城（Mall）：商品、会员、交易、支付
- ERP：销售、采购
- CRM：销售漏斗、员工业绩
- 物联网（IoT）：设备消息统计
- 小程序（MP）：消息、用户、接口分析

```mermaid
graph TB
subgraph "商城(Mall)"
M1["商品统计<br/>product.ts"]
M2["会员统计<br/>member.ts"]
M3["交易统计<br/>trade.ts"]
M4["支付统计<br/>pay.ts"]
M5["通用对照模型<br/>common.ts"]
end
subgraph "ERP"
E1["销售统计<br/>sale/index.ts"]
E2["采购统计<br/>purchase/index.ts"]
end
subgraph "CRM"
C1["销售漏斗<br/>crm/statistics/funnel.ts"]
C2["员工业绩<br/>crm/statistics/performance.ts"]
end
subgraph "物联网(IoT)"
I1["设备消息统计<br/>iot/statistics/index.ts"]
end
subgraph "小程序(MP)"
P1["消息/用户/接口分析<br/>mp/statistics/index.ts"]
end
M1 --> M5
M2 --> M5
M3 --> M5
M4 --> M5
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/product.ts:1-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L1-L54)
- [apps/web-antd/src/api/mall/statistics/member.ts:1-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L137)
- [apps/web-antd/src/api/mall/statistics/trade.ts:1-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L1-L114)
- [apps/web-antd/src/api/mall/statistics/pay.ts:1-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L1-L17)
- [apps/web-antd/src/api/mall/statistics/common.ts:1-6](file://apps/web-antd/src/api/mall/statistics/common.ts#L1-L6)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L84)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/product.ts:1-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L1-L54)
- [apps/web-antd/src/api/mall/statistics/member.ts:1-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L137)
- [apps/web-antd/src/api/mall/statistics/trade.ts:1-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L1-L114)
- [apps/web-antd/src/api/mall/statistics/pay.ts:1-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L1-L17)
- [apps/web-antd/src/api/mall/statistics/common.ts:1-6](file://apps/web-antd/src/api/mall/statistics/common.ts#L1-L6)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L84)

## 核心组件
- 数据对照模型：统一“同比/环比”或“对比期”的返回结构，便于前端统一渲染
- 时间维度参数：多数接口支持起止时间、时间粒度等参数，满足日/周/月/年等多周期分析
- 图表数据生成：提供按日期拆解的趋势序列，便于折线/柱状图展示
- 报表导出：提供 Excel 导出接口，支持批量明细下载
- 实时监控与对比：部分接口返回“今日/昨日/本月/本年”等即时指标，便于仪表盘展示

**章节来源**
- [apps/web-antd/src/api/mall/statistics/common.ts:1-6](file://apps/web-antd/src/api/mall/statistics/common.ts#L1-L6)
- [apps/web-antd/src/api/mall/statistics/trade.ts:55-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L55-L114)
- [apps/web-antd/src/api/mall/statistics/member.ts:74-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L74-L137)
- [apps/web-antd/src/api/mall/statistics/product.ts:28-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L28-L54)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L19-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L19-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:28-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L28-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)
- [apps/web-antd/src/api/iot/statistics/index.ts:46-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L46-L62)
- [apps/web-antd/src/api/mp/statistics/index.ts:43-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L84)

## 架构总览
统计分析 API 的调用链路通常为：前端组件 → API 层（命名空间封装 + 请求方法）→ 后端服务 → 数据库/缓存/聚合引擎 → 返回结构化结果。

```mermaid
sequenceDiagram
participant UI as "前端组件"
participant API as "统计API模块"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "调用具体统计方法(传入参数)"
API->>HTTP : "构造请求(含时间/粒度/过滤条件)"
HTTP->>SVC : "GET /statistics/... 或 /erp/... 或 /crm/..."
SVC-->>HTTP : "返回结构化数据(含对比期)"
HTTP-->>API : "响应数据"
API-->>UI : "返回处理后的结果(含图表序列)"
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/trade.ts:55-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L55-L114)
- [apps/web-antd/src/api/mall/statistics/member.ts:74-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L74-L137)
- [apps/web-antd/src/api/mall/statistics/product.ts:28-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L28-L54)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L19-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L19-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:28-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L28-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)
- [apps/web-antd/src/api/iot/statistics/index.ts:46-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L46-L62)
- [apps/web-antd/src/api/mp/statistics/index.ts:43-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L84)

## 详细组件分析

### 商品销售统计
- 接口能力
  - 获取商品统计分析（支持对比期）
  - 获取商品状况明细列表
  - 导出商品明细 Excel
  - 获取商品排行榜分页
- 关键字段
  - 浏览次数、浏览人数、收藏次数、加购次数、下单次数、支付次数、支付金额、售后次数、退款金额、浏览转化率等
- 时间维度
  - 支持按日期聚合的时间序列，便于趋势分析
- 可视化
  - 使用“日期-指标”序列生成折线/柱状图；排行榜用于 TopN 展示

```mermaid
sequenceDiagram
participant UI as "商品统计页面"
participant API as "商品统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getProductStatisticsAnalyse(params)"
API->>HTTP : "GET /statistics/product/analyse"
HTTP->>SVC : "查询商品多维指标(含对比期)"
SVC-->>HTTP : "返回{value, reference}"
HTTP-->>API : "返回分析结果"
API-->>UI : "渲染趋势/对比/排行榜"
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/product.ts:28-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L28-L54)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/product.ts:1-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L1-L54)

### 会员增长分析
- 接口能力
  - 会员统计总览
  - 会员分析（访问/下单/支付等关键指标）
  - 地区/性别/终端分布统计
  - 用户数量对照（访问/注册）
  - 会员注册数量列表（按日期）
- 关键字段
  - 注册用户数、访问用户数、充值用户数、支付用户数、平均客单价（ATV）、充值金额、消费金额等
- 时间维度
  - 支持时间范围参数 times: [开始, 结束]，用于日/周/月趋势
- 可视化
  - 地区/性别/终端可采用饼图/地图；趋势采用折线图；对照采用双轴或多组柱状图

```mermaid
sequenceDiagram
participant UI as "会员分析页面"
participant API as "会员统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getMemberAnalyse({times})"
API->>HTTP : "GET /statistics/member/analyse"
HTTP->>SVC : "查询会员关键指标(按时间范围)"
SVC-->>HTTP : "返回{visitUserCount, orderUserCount, payUserCount, atv, comparison}"
HTTP-->>API : "返回分析结果"
API-->>UI : "渲染趋势/对照/分布"
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/member.ts:74-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L74-L137)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/member.ts:1-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L137)

### 订单交易统计
- 接口能力
  - 交易统计总览（昨日/月度订单数与支付金额）
  - 交易状况统计（按日期拆解的多种收支/退款等指标）
  - 交易状况明细列表
  - 导出交易明细 Excel
  - 订单数量与对比
  - 订单量趋势对比（支持类型+起止时间）
- 关键字段
  - 日/月订单数、支付金额、充值金额、支出金额、钱包支付、佣金结算、售后退款等
- 时间维度
  - 支持按日期序列返回，支持对比期（同比/环比）
- 可视化
  - 多指标叠加折线/面积图；对比采用双轴或多组柱状图

```mermaid
sequenceDiagram
participant UI as "交易统计页面"
participant API as "交易统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getTradeStatisticsAnalyse({times})"
API->>HTTP : "GET /statistics/trade/analyse"
HTTP->>SVC : "查询交易状况(按日期拆解)"
SVC-->>HTTP : "返回{time, turnoverPrice, orderPayPrice,...}"
HTTP-->>API : "返回趋势序列"
API-->>UI : "渲染交易趋势/对比/导出"
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/trade.ts:55-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L55-L114)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/trade.ts:1-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L1-L114)

### 收入利润分析
- 接口能力
  - 钱包充值金额（支付模块）
  - 销售/采购金额总览与时间段统计（ERP）
- 关键字段
  - 今日/昨日/本月/本年销售/采购金额；时间段序列
- 时间维度
  - 支持时间段序列，便于对比分析
- 可视化
  - 销售/采购对比折线图；仪表盘展示“今日/本月”等即时指标

```mermaid
sequenceDiagram
participant UI as "收入利润页面"
participant API as "支付/ERP统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getWalletRechargePrice()"
API->>HTTP : "GET /statistics/pay/summary"
HTTP->>SVC : "查询钱包充值金额"
SVC-->>HTTP : "返回rechargePrice"
HTTP-->>API : "返回充值金额"
API-->>UI : "展示充值指标"
UI->>API : "getSaleSummary()/getPurchaseSummary()"
API->>HTTP : "GET /erp/sale-statistics/summary 或 /erp/purchase-statistics/summary"
HTTP-->>API : "返回{today/yesterday/month/year}"
API-->>UI : "展示销售/采购总览"
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/pay.ts:11-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L11-L17)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L19-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:19-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L19-L32)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/pay.ts:1-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L1-L17)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L32)

### 流量来源分析
- 接口能力
  - 消息发送概况（按日期）
  - 用户增减数据（按日期）
  - 用户累计数据（按日期）
  - 接口分析（按日期）
- 关键字段
  - 消息类型、发送用户数、消息数、新增/取消用户、累计用户、接口回调/失败次数、耗时等
- 时间维度
  - 支持按日期序列返回，便于趋势分析
- 可视化
  - 折线图展示消息/用户趋势；柱状图展示接口分析

```mermaid
sequenceDiagram
participant UI as "流量来源页面"
participant API as "MP统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getUpstreamMessage({accountId, date[]})"
API->>HTTP : "GET /mp/statistics/upstream-message"
HTTP->>SVC : "查询消息发送概况"
SVC-->>HTTP : "返回{refDate, msgType, msgUser, msgCount}"
HTTP-->>API : "返回序列"
API-->>UI : "渲染消息趋势/来源"
```

**图示来源**
- [apps/web-antd/src/api/mp/statistics/index.ts:43-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L84)

**章节来源**
- [apps/web-antd/src/api/mp/statistics/index.ts:1-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L84)

### 转化率统计
- 接口能力
  - 销售漏斗总览（客户数、商机数、赢单数）
  - 商机结束状态统计
  - 新增商机分析（按日期）
  - 商机转化率分析（按日期）
  - 商机列表（按日期）
  - 员工业绩对比（合同金额/回款/签约数量）
- 关键字段
  - 商机创建数、商机总金额、赢单商机数、转化率、员工业绩序列等
- 时间维度
  - 支持按日期序列返回，便于趋势与对比
- 可视化
  - 漏斗图展示转化路径；折线图展示转化率趋势；柱状图展示员工业绩对比

```mermaid
sequenceDiagram
participant UI as "转化率页面"
participant API as "CRM统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getFunnelSummary()/getBusinessInversionRateSummaryByDate()"
API->>HTTP : "GET /crm/statistics-funnel/...漏斗/转化率"
HTTP->>SVC : "查询销售漏斗与转化率(按日期)"
SVC-->>HTTP : "返回{customerCount, businessCount, businessWinCount, time,...}"
HTTP-->>API : "返回序列"
API-->>UI : "渲染漏斗/转化率/列表"
```

**图示来源**
- [apps/web-antd/src/api/crm/statistics/funnel.ts:28-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L28-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)

### 物联网设备消息统计
- 接口能力
  - 统计摘要（设备/品类/消息总数与今日新增）
  - 设备消息统计（按日期：上行/下行）
- 关键字段
  - 品类数量、产品数量、设备数量、在线/离线/待激活设备数、消息上报数量、今日新增等
- 时间维度
  - 支持按日期序列返回，便于趋势分析
- 可视化
  - 柱状图展示设备分布；折线图展示消息趋势

```mermaid
sequenceDiagram
participant UI as "IoT统计页面"
participant API as "IoT统计API"
participant HTTP as "HTTP客户端"
participant SVC as "后端服务"
UI->>API : "getStatisticsSummary()"
API->>HTTP : "GET /iot/statistics/get-summary"
HTTP->>SVC : "查询设备/消息摘要"
SVC-->>HTTP : "返回{deviceCount, deviceOnlineCount,...}"
HTTP-->>API : "返回摘要"
API-->>UI : "渲染摘要/分布"
UI->>API : "getDeviceMessageSummaryByDate({interval, times?})"
API->>HTTP : "GET /iot/statistics/get-device-message-summary-by-date"
HTTP->>SVC : "查询消息趋势(上行/下行)"
SVC-->>HTTP : "返回{time, upstreamCount, downstreamCount}[]"
HTTP-->>API : "返回序列"
API-->>UI : "渲染消息趋势"
```

**图示来源**
- [apps/web-antd/src/api/iot/statistics/index.ts:46-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L46-L62)

**章节来源**
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)

## 依赖关系分析
- 统一的数据对照模型：mall/statistics/common.ts 提供 DataComparisonRespVO<T>，被多个模块复用，保证对比期数据结构一致
- 请求客户端：各模块通过 requestClient 发起 GET 请求，统一处理下载、分页与参数格式化
- 参数格式化：mall/statistics/member.ts、mall/statistics/trade.ts 等对时间参数进行格式化，确保后端解析稳定

```mermaid
graph LR
COMMON["common.ts<br/>DataComparisonRespVO"] --> PRODUCT["product.ts"]
COMMON --> MEMBER["member.ts"]
COMMON --> TRADE["trade.ts"]
COMMON --> PAY["pay.ts"]
COMMON --> SALE["erp/sale/index.ts"]
COMMON --> PURCHASE["erp/purchase/index.ts"]
COMMON --> FUNNEL["crm/statistics/funnel.ts"]
COMMON --> PERF["crm/statistics/performance.ts"]
COMMON --> MP["mp/statistics/index.ts"]
COMMON --> IOT["iot/statistics/index.ts"]
```

**图示来源**
- [apps/web-antd/src/api/mall/statistics/common.ts:1-6](file://apps/web-antd/src/api/mall/statistics/common.ts#L1-L6)
- [apps/web-antd/src/api/mall/statistics/product.ts:1-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L1-L54)
- [apps/web-antd/src/api/mall/statistics/member.ts:1-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L137)
- [apps/web-antd/src/api/mall/statistics/trade.ts:1-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L1-L114)
- [apps/web-antd/src/api/mall/statistics/pay.ts:1-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L1-L17)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L84)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)

**章节来源**
- [apps/web-antd/src/api/mall/statistics/common.ts:1-6](file://apps/web-antd/src/api/mall/statistics/common.ts#L1-L6)
- [apps/web-antd/src/api/mall/statistics/product.ts:1-54](file://apps/web-antd/src/api/mall/statistics/product.ts#L1-L54)
- [apps/web-antd/src/api/mall/statistics/member.ts:1-137](file://apps/web-antd/src/api/mall/statistics/member.ts#L1-L137)
- [apps/web-antd/src/api/mall/statistics/trade.ts:1-114](file://apps/web-antd/src/api/mall/statistics/trade.ts#L1-L114)
- [apps/web-antd/src/api/mall/statistics/pay.ts:1-17](file://apps/web-antd/src/api/mall/statistics/pay.ts#L1-L17)
- [apps/web-antd/src/api/erp/statistics/sale/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/sale/index.ts#L1-L32)
- [apps/web-antd/src/api/erp/statistics/purchase/index.ts:1-32](file://apps/web-antd/src/api/erp/statistics/purchase/index.ts#L1-L32)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/mp/statistics/index.ts:1-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L1-L84)
- [apps/web-antd/src/api/iot/statistics/index.ts:1-62](file://apps/web-antd/src/api/iot/statistics/index.ts#L1-L62)

## 性能考量
- 时间范围优化：合理设置 times 起止时间，避免跨度过大导致数据膨胀
- 对比期策略：优先使用“同比/环比”而非全量对比，减少数据传输
- 分页与导出：明细导出建议分页拉取或服务端异步生成，避免一次性传输大量数据
- 缓存与预聚合：高频指标（如今日/昨日）可在服务端做缓存或预聚合，降低查询压力
- 图表渲染：前端仅渲染必要点位，避免大数据量直接绑定到图表组件

## 故障排查指南
- 参数校验
  - 时间参数格式不正确会导致 400/500，确认 times 是否按要求格式化
  - 缺少必填参数（如 accountId/date[]）会返回参数错误
- 数据为空
  - 起止时间无数据时返回空数组或空对象，需在前端做空态提示
- 导出异常
  - 导出接口可能需要登录态与权限校验，确认已登录且具备导出权限
- 响应结构不一致
  - 对比期接口统一使用 DataComparisonRespVO<T>，若字段缺失需检查后端版本或参数

**章节来源**
- [apps/web-antd/src/api/mall/statistics/member.ts:82-96](file://apps/web-antd/src/api/mall/statistics/member.ts#L82-L96)
- [apps/web-antd/src/api/mall/statistics/trade.ts:79-82](file://apps/web-antd/src/api/mall/statistics/trade.ts#L79-L82)
- [apps/web-antd/src/api/mall/statistics/product.ts:43-46](file://apps/web-antd/src/api/mall/statistics/product.ts#L43-L46)
- [apps/web-antd/src/api/mp/statistics/index.ts:43-84](file://apps/web-antd/src/api/mp/statistics/index.ts#L43-L84)

## 结论
本仓库的统计分析 API 已覆盖商品、会员、交易、支付、ERP、CRM、IoT、MP 等多业务域的关键指标，提供统一的对比期模型与时间维度查询能力，并支持图表数据生成与报表导出。建议在实际集成中：
- 明确时间粒度与对比期策略
- 统一使用 DataComparisonRespVO 进行前后端交互
- 对高频指标做缓存与预聚合
- 在前端做好空态与异常处理

## 附录
- 使用示例（步骤说明）
  - 商品统计：调用“获取商品统计分析”，传入时间范围，得到对比期与趋势序列，渲染图表与排行榜
  - 会员分析：调用“会员分析”，传入 times，得到访问/下单/支付等指标，结合地区/性别/终端分布图
  - 交易统计：调用“交易状况统计”，得到多指标序列，用于趋势分析与对比
  - 收入利润：调用“钱包充值金额”与“销售/采购统计”，得到即时指标与时间段序列
  - 流量来源：调用“消息发送概况/用户增减/用户累计/接口分析”，得到日期序列，绘制趋势图
  - 转化率：调用“销售漏斗/商机转化率”，得到转化序列与列表，绘制漏斗与转化率折线
  - 物联网：调用“统计摘要/设备消息统计”，得到设备分布与消息趋势
- 可视化集成建议
  - 图表库：ECharts/AntV G2Plot/Chart.js
  - 组件：按需加载，避免一次性渲染过多数据
  - 主题：统一配色与字体，保持业务一致性
- 报表导出
  - 使用“导出 Excel”接口，服务端生成 CSV/Excel 文件，前端触发下载