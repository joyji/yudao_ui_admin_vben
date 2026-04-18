# 回款管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/receivable/index.ts](file://apps/web-antd/src/api/crm/receivable/index.ts)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts](file://apps/web-antd/src/api/crm/receivable/plan/index.ts)
- [apps/web-antd/src/views/crm/receivable/index.vue](file://apps/web-antd/src/views/crm/receivable/index.vue)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue](file://apps/web-antd/src/views/crm/receivable/modules/form.vue)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue)
- [apps/web-antd/src/views/crm/receivable/plan/modules/form.vue](file://apps/web-antd/src/views/crm/receivable/plan/modules/form.vue)
- [apps/web-antd/src/api/erp/finance/payment/index.ts](file://apps/web-antd/src/api/erp/finance/payment/index.ts)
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
本文件为“回款管理”模块的 API 文档，覆盖应收账款的创建、查询、导出、审核、提醒与统计等能力，并结合 ERP 财务侧的付款单接口，给出与财务系统的集成思路与流程建议。文档同时提供回款计划、回款记录、回款状态、逾期管理等字段的 API 操作说明，以及回款提醒、坏账处理、回款统计等高级功能的集成指引。

## 项目结构
回款管理相关前端代码主要位于 CRM 子系统，围绕“回款记录”和“回款计划”两条主线展开；财务侧付款单接口位于 ERP Finance 子系统，可作为回款核销与资金流水对账的参考。

```mermaid
graph TB
subgraph "CRM 回款"
A["回款记录 API<br/>/crm/receivable/*"]
B["回款计划 API<br/>/crm/receivable-plan/*"]
C["回款页面<br/>views/crm/receivable/index.vue"]
D["回款表单<br/>views/crm/receivable/modules/form.vue"]
E["回款计划详情页<br/>views/crm/receivable/plan/detail/index.vue"]
F["回款计划表单<br/>views/crm/receivable/plan/modules/form.vue"]
end
subgraph "ERP 财务"
G["付款单 API<br/>/erp/finance-payment/*"]
end
C --> A
C --> B
D --> A
E --> B
F --> B
A -. 可与财务核销关联 .-> G
```

图表来源
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:1-99](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L1-L99)
- [apps/web-antd/src/views/crm/receivable/index.vue:1-252](file://apps/web-antd/src/views/crm/receivable/index.vue#L1-L252)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:1-103](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L1-L103)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:1-135](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L1-L135)
- [apps/web-antd/src/views/crm/receivable/plan/modules/form.vue:1-89](file://apps/web-antd/src/views/crm/receivable/plan/modules/form.vue#L1-L89)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)

章节来源
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:1-99](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L1-L99)
- [apps/web-antd/src/views/crm/receivable/index.vue:1-252](file://apps/web-antd/src/views/crm/receivable/index.vue#L1-L252)

## 核心组件
- 回款记录（Receivable）
  - 字段要点：编号、计划期次、客户、合同、审核状态、流程实例、回款日期、回款方式、金额、负责人、备注、创建/更新时间等。
  - 支持分页查询、按客户分页、详情查询、新增、修改、删除、导出、提交审核、待审数量统计。
- 回款计划（Receivable Plan）
  - 字段要点：期次、回款金额、到期日、提醒天数、回款方式、提醒时间、客户、合同、负责人、备注、创建/更新时间，以及已回款金额与回款时间的聚合信息。
  - 支持分页查询、按客户分页、详情查询、简单下拉列表、新增、修改、删除、导出、待提醒数量统计。
- 视图与交互
  - 回款列表页支持场景切换（我负责的/我参与的/下属负责的）、导出、创建/编辑/删除、提交审核、跳转详情与关联对象。
  - 表单页支持从计划初始化回款数据，统一 CRUD 流程。
  - 回款计划详情页支持编辑、操作日志、团队成员权限管理。

章节来源
- [apps/web-antd/src/api/crm/receivable/index.ts:5-37](file://apps/web-antd/src/api/crm/receivable/index.ts#L5-L37)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:5-32](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L5-L32)
- [apps/web-antd/src/views/crm/receivable/index.vue:117-146](file://apps/web-antd/src/views/crm/receivable/index.vue#L117-L146)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:1-103](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L1-L103)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:50-81](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L50-L81)

## 架构总览
回款管理从前端 API 层到视图层，再到后端服务，形成清晰的职责边界。前端通过统一请求客户端调用后端接口，视图层负责用户交互与数据展示，后端提供回款记录与计划的完整生命周期管理。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "回款列表页<br/>index.vue"
participant A as "回款 API<br/>receivable/index.ts"
participant S as "后端服务"
U->>V : 打开回款列表
V->>A : 分页查询(getReceivablePage)
A->>S : GET /crm/receivable/page
S-->>A : PageResult<Receivable>
A-->>V : 返回数据
V-->>U : 渲染表格与工具栏
```

图表来源
- [apps/web-antd/src/views/crm/receivable/index.vue:125-136](file://apps/web-antd/src/views/crm/receivable/index.vue#L125-L136)
- [apps/web-antd/src/api/crm/receivable/index.ts:39-45](file://apps/web-antd/src/api/crm/receivable/index.ts#L39-L45)

## 详细组件分析

### 回款记录 API
- 接口清单
  - 分页查询：GET /crm/receivable/page
  - 客户维度分页：GET /crm/receivable/page-by-customer
  - 详情查询：GET /crm/receivable/get
  - 新增：POST /crm/receivable/create
  - 修改：PUT /crm/receivable/update
  - 删除：DELETE /crm/receivable/delete
  - 导出：DOWNLOAD /crm/receivable/export-excel
  - 提交审核：PUT /crm/receivable/submit
  - 待审核数量：GET /crm/receivable/audit-count
- 数据模型要点
  - 关键字段：no、planId、period、customerId、contractId、auditStatus、processInstanceId、returnTime、returnType、price、ownerUserId、remark、creator、createTime、updateTime。
  - 与合同、负责人、流程实例存在关联。
- 典型流程
  - 创建/编辑回款 → 提交审核 → 流程完成后进入可核销状态 → 与付款单进行核销对账。

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "回款表单<br/>modules/form.vue"
participant A as "回款 API"
participant S as "后端服务"
U->>V : 点击“新增/编辑”
V->>A : createReceivable 或 updateReceivable
A->>S : POST/PUT /crm/receivable/{create|update}
S-->>A : 成功/失败
A-->>V : Promise 结果
V-->>U : 成功提示与关闭弹窗
```

图表来源
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:40-59](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L40-L59)
- [apps/web-antd/src/api/crm/receivable/index.ts:62-70](file://apps/web-antd/src/api/crm/receivable/index.ts#L62-L70)

章节来源
- [apps/web-antd/src/api/crm/receivable/index.ts:39-90](file://apps/web-antd/src/api/crm/receivable/index.ts#L39-L90)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:1-103](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L1-L103)

### 回款计划 API
- 接口清单
  - 分页查询：GET /crm/receivable-plan/page
  - 客户维度分页：GET /crm/receivable-plan/page-by-customer
  - 详情查询：GET /crm/receivable-plan/get
  - 简单下拉：GET /crm/receivable-plan/simple-list
  - 新增：POST /crm/receivable-plan/create
  - 修改：PUT /crm/receivable-plan/update
  - 删除：DELETE /crm/receivable-plan/delete
  - 导出：DOWNLOAD /crm/receivable-plan/export-excel
  - 待提醒数量：GET /crm/receivable-plan/remind-count
- 数据模型要点
  - 关键字段：period、receivableId、price、returnTime、remindDays、returnType、remindTime、customerId、contractId、ownerUserId、remark、receivable(price, returnTime) 聚合。
- 典型流程
  - 由计划生成回款 → 回款执行 → 到期前触发提醒 → 超期进入逾期管理。

```mermaid
sequenceDiagram
participant U as "用户"
participant P as "回款计划详情页<br/>plan/detail/index.vue"
participant AP as "回款计划 API"
participant S as "后端服务"
U->>P : 打开计划详情
P->>AP : getReceivablePlan
AP->>S : GET /crm/receivable-plan/get
S-->>AP : Plan
AP-->>P : 返回数据
P-->>U : 渲染详情与日志/权限
```

图表来源
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:50-64](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L50-L64)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:50-56](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L50-L56)

章节来源
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:34-99](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L34-L99)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:1-135](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L1-L135)

### 回款列表与表单交互
- 列表页能力
  - 场景切换（我负责/我参与/下属负责）联动查询参数 sceneType。
  - 导出 Excel：download /crm/receivable/export-excel。
  - 创建/编辑/删除/提交审核/查看审批。
  - 跳转客户/合同/审批详情。
- 表单页能力
  - 从计划初始化回款数据（planId、price、returnType、customerId、contractId）。
  - 统一校验与提交逻辑，成功后触发父级刷新。

```mermaid
flowchart TD
Start(["打开回款列表"]) --> Scene["切换场景类型(sceneType)"]
Scene --> Query["分页查询(getReceivablePage)"]
Query --> Actions{"选择操作"}
Actions --> |创建| OpenCreate["打开创建表单"]
Actions --> |编辑| OpenEdit["打开编辑表单"]
Actions --> |删除| Delete["删除(deleteReceivable)"]
Actions --> |提交审核| Submit["提交审核(submitReceivable)"]
OpenCreate --> SaveCreate["保存(createReceivable)"]
OpenEdit --> SaveUpdate["保存(updateReceivable)"]
SaveCreate --> Refresh["刷新列表"]
SaveUpdate --> Refresh
Delete --> Refresh
Submit --> Refresh
Refresh --> End(["完成"])
```

图表来源
- [apps/web-antd/src/views/crm/receivable/index.vue:33-97](file://apps/web-antd/src/views/crm/receivable/index.vue#L33-L97)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:40-59](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L40-L59)
- [apps/web-antd/src/api/crm/receivable/index.ts:62-90](file://apps/web-antd/src/api/crm/receivable/index.ts#L62-L90)

章节来源
- [apps/web-antd/src/views/crm/receivable/index.vue:1-252](file://apps/web-antd/src/views/crm/receivable/index.vue#L1-L252)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:1-103](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L1-L103)

### 与财务系统的集成（付款单）
- 付款单 API 能力
  - 分页查询、详情查询、新增、修改、更新状态、删除、导出。
  - 明细项包含业务类型/编号/应付/已付/本次付款等，可用于回款核销。
- 集成建议
  - 回款记录与付款单明细建立“业务关联”，通过业务类型/编号实现自动核销。
  - 使用“更新状态”接口推进付款单状态流转，同步至回款核销状态。
  - 对账时以付款单为基准，匹配对应业务单据，确保金额与时间一致。

```mermaid
sequenceDiagram
participant R as "回款记录"
participant FP as "付款单 API"
participant S as "后端服务"
R->>FP : 关联业务数据(业务类型/编号)
FP->>S : 查询/更新付款单
S-->>FP : 返回付款单明细
FP-->>R : 核销结果(状态/金额)
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)

## 依赖关系分析
- 前端依赖
  - 视图层依赖 API 层；API 层依赖统一请求客户端；视图层还依赖 UI 组件库与本地化资源。
- 功能耦合
  - 回款记录与回款计划存在强关联（计划驱动回款），与财务付款单存在弱耦合（核销对账）。
- 外部依赖
  - 后端服务提供 REST 接口；前端通过下载接口导出 Excel；路由跳转关联详情页。

```mermaid
graph LR
V1["回款列表页"] --> A1["回款 API"]
V2["回款表单"] --> A1
V3["回款计划详情"] --> A2["回款计划 API"]
V4["回款计划表单"] --> A2
A1 --> S["后端服务"]
A2 --> S
A1 -. 核销对账 .-> FP["付款单 API"]
FP --> S
```

图表来源
- [apps/web-antd/src/views/crm/receivable/index.vue:117-146](file://apps/web-antd/src/views/crm/receivable/index.vue#L117-L146)
- [apps/web-antd/src/views/crm/receivable/modules/form.vue:10-14](file://apps/web-antd/src/views/crm/receivable/modules/form.vue#L10-L14)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:14-21](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L14-L21)
- [apps/web-antd/src/views/crm/receivable/plan/modules/form.vue:10-14](file://apps/web-antd/src/views/crm/receivable/plan/modules/form.vue#L10-L14)
- [apps/web-antd/src/api/crm/receivable/index.ts:39-90](file://apps/web-antd/src/api/crm/receivable/index.ts#L39-L90)
- [apps/web-antd/src/api/crm/receivable/plan/index.ts:34-99](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L34-L99)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)

## 性能考量
- 列表分页与筛选
  - 使用分页查询接口，避免一次性加载大量数据；在列表页设置合理的分页大小与查询条件。
- 导出优化
  - 导出接口采用下载方式，建议在服务端进行分批导出与压缩，减少前端内存压力。
- 表单与详情
  - 表单打开时按需加载数据，避免重复请求；编辑与创建逻辑合并，减少分支判断。
- 并发控制
  - 弹窗确认与加载提示配合，防止重复提交；对批量删除与状态更新进行防抖处理。

## 故障排查指南
- 常见问题
  - 提交审核失败：检查 auditStatus 与流程实例是否正确；确认权限与流程配置。
  - 导出无数据：检查查询参数 sceneType 与筛选条件；确认后端导出任务是否执行。
  - 核销不生效：检查业务类型/编号是否一致；确认付款单状态与金额匹配。
- 排查步骤
  - 查看网络面板与后端日志，定位具体接口错误码与消息。
  - 在详情页查看操作日志与团队成员权限，确认编辑权限与流程节点。
  - 对照数据模型字段，逐项核对必填与格式要求。

章节来源
- [apps/web-antd/src/views/crm/receivable/index.vue:80-92](file://apps/web-antd/src/views/crm/receivable/index.vue#L80-L92)
- [apps/web-antd/src/views/crm/receivable/plan/detail/index.vue:55-60](file://apps/web-antd/src/views/crm/receivable/plan/detail/index.vue#L55-L60)

## 结论
回款管理模块以“回款记录”和“回款计划”为核心，提供完整的生命周期管理能力，并通过与 ERP 付款单的弱耦合集成，实现核销与对账闭环。建议在实际落地中完善逾期管理、坏账处理与回款统计等高级功能，持续优化性能与用户体验。

## 附录

### API 汇总与字段说明

- 回款记录（Receivable）
  - 接口：分页查询、按客户分页、详情、新增、修改、删除、导出、提交审核、待审数量
  - 关键字段：no、planId、period、customerId、contractId、auditStatus、processInstanceId、returnTime、returnType、price、ownerUserId、remark、creator、createTime、updateTime
  - 参考路径：[apps/web-antd/src/api/crm/receivable/index.ts:5-37](file://apps/web-antd/src/api/crm/receivable/index.ts#L5-L37)

- 回款计划（Receivable Plan）
  - 接口：分页查询、按客户分页、详情、简单下拉、新增、修改、删除、导出、待提醒数量
  - 关键字段：period、receivableId、price、returnTime、remindDays、returnType、remindTime、customerId、contractId、ownerUserId、remark、receivable(price, returnTime)
  - 参考路径：[apps/web-antd/src/api/crm/receivable/plan/index.ts:5-32](file://apps/web-antd/src/api/crm/receivable/plan/index.ts#L5-L32)

- 付款单（Finance Payment）
  - 接口：分页查询、详情、新增、修改、更新状态、删除、导出
  - 关键字段：no、supplierId、paymentTime、totalPrice、discountPrice、paymentPrice、status、items(bizType/bizNo/totalPrice/paidPrice/paymentPrice)
  - 参考路径：[apps/web-antd/src/api/erp/finance/payment/index.ts:5-41](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L5-L41)