# CRM 统计分析 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/statistics/customer.ts](file://apps/web-antd/src/api/crm/statistics/customer.ts)
- [apps/web-antd/src/api/crm/statistics/funnel.ts](file://apps/web-antd/src/api/crm/statistics/funnel.ts)
- [apps/web-antd/src/api/crm/statistics/performance.ts](file://apps/web-antd/src/api/crm/statistics/performance.ts)
- [apps/web-antd/src/api/crm/statistics/portrait.ts](file://apps/web-antd/src/api/crm/statistics/portrait.ts)
- [apps/web-antd/src/api/crm/statistics/rank.ts](file://apps/web-antd/src/api/crm/statistics/rank.ts)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 CRM 统计分析模块的前端 API 设计与使用，覆盖客户分析、销售漏斗、业绩统计、客户画像、排名统计等分析功能。文档提供接口规范、数据模型、图表配置、实时更新策略、自定义报表与数据导出建议、统计维度设置、数据权限控制以及性能优化实践，帮助开发者快速集成与扩展。

## 项目结构
统计分析模块位于前端应用的 CRM 子系统下，采用“按功能域分层”的组织方式：
- API 层：各分析域的请求封装与数据模型定义
- 视图层：图表配置与渲染逻辑
- 请求层：统一的请求客户端与拦截器

```mermaid
graph TB
subgraph "前端应用"
A["API 层<br/>apps/web-antd/src/api/crm/statistics/*"]
V["视图层图表配置<br/>apps/web-antd/src/views/crm/statistics/*/chartOptions.ts"]
R["请求客户端<br/>apps/web-antd/src/api/request.ts"]
end
A --> R
V --> A
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/crm/statistics/portrait.ts:1-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L1-L90)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:1-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L1-L491)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:1-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L1-L280)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:1-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L1-L396)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/crm/statistics/portrait.ts:1-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L1-L90)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:1-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L1-L491)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:1-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L1-L280)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:1-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L1-L396)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

## 核心组件
- 客户分析（客户总量、跟进次数、跟进方式、公海分析、成交周期）
- 销售漏斗（漏斗汇总、商机按结束状态、按日期统计、转化率）
- 业绩统计（合同金额、回款金额、合同数量）
- 客户画像（行业、来源、级别、地区）
- 排行统计（客户数、联系人、跟进次数、合同金额、回款、产品销量）

每个域均提供：
- 请求参数模型（VO）
- 响应数据模型（RespVO）
- 具体查询函数（按维度/时间粒度）
- 图表配置函数（基于 ECharts 的选项生成）

**章节来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/crm/statistics/portrait.ts:1-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L1-L90)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)

## 架构总览
前端通过统一请求客户端发起统计类 API 请求，后端返回标准结构的数据，视图层根据当前 Tab 动态选择数据与图表配置，最终渲染可视化结果。

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant API as "统计 API 封装"
participant REQ as "请求客户端"
participant SVC as "后端服务"
UI->>API : 传入 activeTabName 与 params
API->>REQ : 发起 GET 请求带参数
REQ->>SVC : 携带鉴权与租户头
SVC-->>REQ : 返回标准化响应
REQ-->>API : 解密/拦截处理后的数据
API-->>UI : 返回具体统计结果
UI->>UI : 根据 activeTabName 生成图表配置并渲染
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:169-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L169-L278)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:62-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L62-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)
- [apps/web-antd/src/api/crm/statistics/portrait.ts:59-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L59-L90)
- [apps/web-antd/src/api/crm/statistics/rank.ts:46-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L46-L109)
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)

## 详细组件分析

### 客户分析（Customer Statistics）
- 请求参数：时间范围、时间间隔、部门/用户筛选
- 关键接口：
  - 按日期/用户/地区/产品维度的客户总量与成交情况
  - 跟进次数与跟进方式统计
  - 公海客户流入流出统计
  - 成交周期（按日期/用户/地区/产品）
- 图表支持：折线/柱状/双轴/饼图等

```mermaid
flowchart TD
Start(["调用 getDatas/getChartDatas"]) --> Switch{"activeTabName"}
Switch --> |conversionStat| Conv["获取合同摘要转化率"]
Switch --> |customerSummary| CustSum["按日期/用户汇总客户数"]
Switch --> |followUpSummary| FUPDate["按日期汇总跟进次数"]
Switch --> |followUpType| FUPType["按类型汇总跟进方式"]
Switch --> |poolSummary| Pool["按日期/用户汇总公海"]
Switch --> |dealCycleByArea| DC_Area["按地区成交周期"]
Switch --> |dealCycleByProduct| DC_Prod["按产品成交周期"]
Switch --> |dealCycleByUser| DC_User["按用户成交周期"]
Conv --> End(["返回数据"])
CustSum --> End
FUPDate --> End
FUPType --> End
Pool --> End
DC_Area --> End
DC_Prod --> End
DC_User --> End
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:25-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L25-L491)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:1-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L1-L491)

### 销售漏斗（Funnel Statistics）
- 汇总指标：客户数、商机数、赢单数
- 按日期：新增商机数量与金额
- 转化率：按日期计算赢单转化率
- 结束状态分布：按结束状态统计商机数量
- 图表支持：漏斗图、折线+柱组合图

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant API as "漏斗 API"
participant REQ as "请求客户端"
participant SVC as "后端服务"
UI->>API : getFunnelSummary / getBusinessSummaryByEndStatus
API->>REQ : GET /crm/statistics-funnel/get-funnel-summary
REQ->>SVC : 发送请求
SVC-->>REQ : 返回漏斗汇总
REQ-->>API : 返回数据
API-->>UI : 渲染漏斗图
UI->>API : getBusinessSummaryByDate / getBusinessInversionRateSummaryByDate
API->>REQ : GET /crm/statistics-funnel/get-business-summary-by-date
REQ->>SVC : 发送请求
SVC-->>REQ : 返回按日期统计
REQ-->>API : 返回数据
API-->>UI : 渲染折线/柱状图
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/funnel.ts:62-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L62-L101)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:24-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L24-L280)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:1-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L1-L280)

### 业绩统计（Performance Statistics）
- 请求参数：时间范围、部门/用户筛选
- 指标：当月/上月/去年同期的合同金额、回款金额、合同数量
- 图表支持：多系列折线/柱状+双Y轴，含环比/同比

```mermaid
flowchart TD
PStart["调用 getContractPricePerformance / getReceivablePricePerformance / getContractCountPerformance"] --> PGet["请求按日期维度的业绩数据"]
PGet --> PChart["生成多系列图表含环比/同比"]
PChart --> PEnd["渲染并展示"]
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:22-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L22-L396)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:1-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L1-L396)

### 客户画像（Portrait Statistics）
- 维度：行业、来源、级别、地区
- 返回：基础统计与占比，支持分页查询
- 图表支持：条形/环形图（占比展示）

```mermaid
flowchart TD
PSel{"activeTabName"} --> |industry| Ind["行业统计"]
PSel --> |source| Src["来源统计"]
PSel --> |level| Lvl["级别统计"]
PSel --> |area| Area["地区统计"]
Ind --> PRes["返回占比与数值"]
Src --> PRes
Lvl --> PRes
Area --> PRes
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/portrait.ts:39-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L39-L90)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/portrait.ts:1-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L1-L90)

### 排行统计（Rank Statistics）
- 指标：客户数、联系人、跟进次数、跟进客户数、合同金额、回款金额、产品销量、合同数量
- 返回：排名条目（数量、昵称、部门）
- 图表支持：列表/条形图

```mermaid
flowchart TD
RStart["调用 getDatas"] --> RSel{"activeTabName"}
RSel --> |customerCountRank| RCust["客户数排行"]
RSel --> |contactsCountRank| RCon["联系人排行"]
RSel --> |followCountRank| RFol["跟进次数排行"]
RSel --> |followCustomerCountRank| RFolC["跟进客户数排行"]
RSel --> |contractPriceRank| RConP["合同金额排行"]
RSel --> |receivablePriceRank| RRcv["回款金额排行"]
RSel --> |productSalesRank| RProd["产品销量排行"]
RSel --> |contractCountRank| RConC["合同数量排行"]
RCust --> REnd["返回排名列表"]
RCon --> REnd
RFol --> REnd
RFolC --> REnd
RConP --> REnd
RRcv --> REnd
RProd --> REnd
RConC --> REnd
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/rank.ts:14-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L14-L109)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)

## 依赖关系分析
- 统一请求客户端负责：
  - 注入鉴权头、语言、租户头
  - GET 请求防缓存
  - 响应数据标准化与解密
  - Token 刷新与失效处理
- 视图层依赖 API 层提供的数据与图表配置函数，按 Tab 切换动态渲染

```mermaid
graph LR
API_Customer["customer.ts"] --> REQ["request.ts"]
API_Funnel["funnel.ts"] --> REQ
API_Perf["performance.ts"] --> REQ
API_Portrait["portrait.ts"] --> REQ
API_Rank["rank.ts"] --> REQ
Chart_Customer["customer/chartOptions.ts"] --> API_Customer
Chart_Funnel["funnel/chartOptions.ts"] --> API_Funnel
Chart_Perf["performance/chartOptions.ts"] --> API_Perf
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/statistics/funnel.ts:1-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L1-L101)
- [apps/web-antd/src/api/crm/statistics/performance.ts:1-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L1-L49)
- [apps/web-antd/src/api/crm/statistics/portrait.ts:1-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L1-L90)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:1-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L1-L491)
- [apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:1-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L1-L280)
- [apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:1-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L1-L396)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)

**章节来源**
- [apps/web-antd/src/api/request.ts:74-187](file://apps/web-antd/src/api/request.ts#L74-L187)

## 性能与优化
- 请求缓存控制：GET 请求显式添加防缓存头，避免浏览器缓存导致数据陈旧
- 响应解密：仅在响应为字符串且携带加密头时进行解密，二进制导出场景直接透传
- 分页与维度：画像与排行接口采用分页参数，降低单次传输量
- 图表渲染：按 Tab 动态生成配置，避免不必要的全量渲染
- 实时更新：建议前端轮询或结合 WebSocket 在关键指标变化时推送增量更新
- 自定义报表：建议在前端维护用户偏好维度与时间范围，后端按需返回聚合数据
- 数据导出：建议使用二进制流（Blob）下载，前端统一处理文件名与格式

[本节为通用性能建议，无需特定文件引用]

## 故障排查指南
- 鉴权失败（401）：检查访问令牌与刷新令牌流程，确认刷新回调与弹窗过期模式配置
- 响应解密异常：确认后端响应头是否携带加密标识，前端解密逻辑是否正确
- 请求头缺失：确认租户头、语言头、鉴权头是否注入成功
- 数据为空：核对时间范围、部门/用户筛选条件；确认后端默认值与空集处理

**章节来源**
- [apps/web-antd/src/api/request.ts:159-187](file://apps/web-antd/src/api/request.ts#L159-L187)

## 结论
本统计分析 API 以清晰的域划分与统一的请求客户端为基础，覆盖客户、销售、业绩、画像与排行等核心分析维度，并通过视图层灵活生成多种图表。建议在实际落地中结合前端轮询/推送机制实现数据实时更新，配合自定义维度与导出能力提升用户体验。

[本节为总结性内容，无需特定文件引用]

## 附录

### 接口一览（按域）
- 客户分析
  - 按日期/用户/地区/产品汇总客户与成交
  - 跟进次数与方式统计
  - 公海流入流出
  - 成交周期分析
  - 参考路径：[apps/web-antd/src/api/crm/statistics/customer.ts:169-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L169-L278)

- 销售漏斗
  - 漏斗汇总、结束状态分布、按日期统计、转化率
  - 参考路径：[apps/web-antd/src/api/crm/statistics/funnel.ts:62-101](file://apps/web-antd/src/api/crm/statistics/funnel.ts#L62-L101)

- 业绩统计
  - 合同金额/回款金额/合同数量（多期对比）
  - 参考路径：[apps/web-antd/src/api/crm/statistics/performance.ts:20-49](file://apps/web-antd/src/api/crm/statistics/performance.ts#L20-L49)

- 客户画像
  - 行业/来源/级别/地区占比与数量
  - 参考路径：[apps/web-antd/src/api/crm/statistics/portrait.ts:59-90](file://apps/web-antd/src/api/crm/statistics/portrait.ts#L59-L90)

- 排行统计
  - 多类指标排行榜
  - 参考路径：[apps/web-antd/src/api/crm/statistics/rank.ts:46-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L46-L109)

### 图表配置入口
- 客户分析图表：[apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts:25-491](file://apps/web-antd/src/views/crm/statistics/customer/chartOptions.ts#L25-L491)
- 销售漏斗图表：[apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts:24-280](file://apps/web-antd/src/views/crm/statistics/funnel/chartOptions.ts#L24-L280)
- 业绩统计图表：[apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts:22-396](file://apps/web-antd/src/views/crm/statistics/performance/chartOptions.ts#L22-L396)