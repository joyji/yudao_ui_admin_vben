# 财务管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/erp/finance/payment/index.ts](file://apps/web-antd/src/api/erp/finance/payment/index.ts)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts](file://apps/web-antd/src/api/erp/finance/receipt/index.ts)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)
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
本文件为财务管理模块的 API 文档，聚焦以下核心能力：
- 会计科目与会计凭证（通过业务单据驱动）
- 付款管理：付款单的创建、查询、状态更新、删除与导出
- 收款管理：收款单的创建、查询、状态更新、删除与导出
- 银行账户管理：账户基础信息维护与查询
- 财务报表与对账：基于业务单据的汇总与导出能力
- 资金流水与税务处理：通过业务单据与账户联动实现
- 预算控制、费用报销、应收应付管理：以业务单据形态承载，配合状态机与审批流

本仓库已提供付款单与收款单的前端 API 封装，银行账户 API 亦在多套 UI 框架中存在，可作为统一后端接口的前端适配层。

## 项目结构
财务相关 API 主要位于 ERP 子系统下，按“付款”“收款”“账户”三个维度组织，并在不同 UI 框架（web-antd、web-ele 等）中复用。

```mermaid
graph TB
subgraph "前端应用"
A1["web-antd<br/>apps/web-antd/src/api/erp/finance"]
A2["web-ele<br/>apps/web-ele/src/api/erp/finance"]
end
subgraph "财务模块 API"
P["payment/index.ts<br/>付款单 API"]
R["receipt/index.ts<br/>收款单 API"]
ACC["account/index.ts<br/>银行账户 API"]
end
subgraph "后端服务"
S["ERP 财务服务<br/>/erp/finance-*"]
end
A1 --> P
A1 --> R
A1 --> ACC
A2 --> P
A2 --> R
A2 --> ACC
P --> S
R --> S
ACC --> S
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

## 核心组件
- 付款单 API：提供分页查询、详情查询、新增、修改、状态更新、批量删除、Excel 导出等能力
- 收款单 API：提供分页查询、详情查询、新增、修改、状态更新、批量删除、Excel 导出等能力
- 银行账户 API：提供账户基础信息的维护与查询（多 UI 框架适配）

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L43-L95)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

## 架构总览
前端通过统一请求客户端调用后端 /erp/finance-* 接口，付款单与收款单均采用“单据+明细”的结构，支持状态流转与附件上传；银行账户作为支撑性数据由前端进行本地化展示与选择。

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "财务 API 层"
participant SVC as "后端服务"
FE->>API : "发起请求如分页查询/创建/更新/删除/导出"
API->>SVC : "转发到 /erp/finance-*"
SVC-->>API : "返回数据或错误"
API-->>FE : "封装响应并返回"
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L43-L95)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)

## 详细组件分析

### 付款管理 API
- 数据模型要点
  - 单据主体：包含单号、供应商、付款时间、合计金额、优惠金额、实际付款金额、状态、备注、附件、付款账户、财务人员、创建人、业务单号等
  - 明细项：包含业务 ID/类型/编号、应付金额、已付金额、本次付款、备注等
- 关键接口
  - 分页查询：GET /erp/finance-payment/page
  - 详情查询：GET /erp/finance-payment/get?id={id}
  - 新增：POST /erp/finance-payment/create
  - 修改：PUT /erp/finance-payment/update
  - 状态更新：PUT /erp/finance-payment/update-status
  - 批量删除：DELETE /erp/finance-payment/delete
  - Excel 导出：DOWNLOAD /erp/finance-payment/export-excel

```mermaid
sequenceDiagram
participant U as "用户"
participant FE as "前端页面"
participant API as "付款 API"
participant SVC as "后端服务"
U->>FE : "提交付款单"
FE->>API : "POST /erp/finance-payment/create"
API->>SVC : "创建付款单"
SVC-->>API : "返回创建结果"
API-->>FE : "显示创建成功/失败"
FE->>API : "GET /erp/finance-payment/page"
API->>SVC : "查询分页列表"
SVC-->>API : "返回分页数据"
API-->>FE : "渲染列表"
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:5-41](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L5-L41)
- [apps/web-antd/src/api/erp/finance/payment/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L43-L95)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)

### 收款管理 API
- 数据模型要点
  - 单据主体：包含单号、客户、收款时间、合计金额、优惠金额、实际收款金额、状态、备注、附件、收款账户、财务人员、创建人、业务单号等
  - 明细项：包含业务 ID/类型/编号、应收金额、已收金额、本次收款、备注等
- 关键接口
  - 分页查询：GET /erp/finance-receipt/page
  - 详情查询：GET /erp/finance-receipt/get?id={id}
  - 新增：POST /erp/finance-receipt/create
  - 修改：PUT /erp/finance-receipt/update
  - 状态更新：PUT /erp/finance-receipt/update-status
  - 批量删除：DELETE /erp/finance-receipt/delete
  - Excel 导出：DOWNLOAD /erp/finance-receipt/export-excel

```mermaid
sequenceDiagram
participant U as "用户"
participant FE as "前端页面"
participant API as "收款 API"
participant SVC as "后端服务"
U->>FE : "提交收款单"
FE->>API : "POST /erp/finance-receipt/create"
API->>SVC : "创建收款单"
SVC-->>API : "返回创建结果"
API-->>FE : "显示创建成功/失败"
FE->>API : "GET /erp/finance-receipt/page"
API->>SVC : "查询分页列表"
SVC-->>API : "返回分页数据"
API-->>FE : "渲染列表"
```

图表来源
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L43-L95)

章节来源
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:5-41](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L5-L41)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:43-95](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L43-L95)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)

### 银行账户管理 API
- 功能范围：账户基础信息的维护与查询，支持在付款/收款单中选择对应账户
- 使用方式：在多套 UI 框架中均提供 account/index.ts，前端通过统一请求客户端访问后端 /erp/finance-account-* 接口

```mermaid
flowchart TD
Start(["开始"]) --> List["查询账户列表"]
List --> Select["选择目标账户"]
Select --> Bind["在付款/收款单中绑定账户"]
Bind --> Save["保存单据并提交审核"]
Save --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

章节来源
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

### 会计凭证生成（概念说明）
- 触发时机：付款单/收款单状态更新为“已生效/已完成”时，系统根据单据与明细生成会计凭证
- 凭证要素：摘要、会计科目、借方/贷方金额、辅助核算（部门/项目/客户/供应商）、制单人、日期等
- 流程示意：

```mermaid
flowchart TD
A["单据创建/编辑完成"] --> B["提交审批/确认"]
B --> C{"状态变为已生效"}
C --> D["生成会计凭证草稿"]
D --> E["自动过账或人工复核"]
E --> F["凭证入账并更新总账"]
F --> G["生成资金流水与对账数据"]
```

（本图为概念流程图，不直接映射具体源码文件）

### 付款申请审批（概念说明）
- 流程节点：创建→提交→审批→执行付款→更新状态→生成凭证
- 关键控制点：预算校验、额度冻结/释放、账户余额校验、附件合规性检查

```mermaid
sequenceDiagram
participant U as "申请人"
participant FE as "前端表单"
participant API as "付款 API"
participant BPM as "审批流"
participant ACC as "账户系统"
U->>FE : "填写付款申请"
FE->>API : "POST /erp/finance-payment/create"
API-->>FE : "保存草稿"
U->>FE : "提交审批"
FE->>BPM : "启动审批流程"
BPM-->>FE : "审批通过/驳回"
FE->>API : "PUT /erp/finance-payment/update-status"
API-->>FE : "状态更新"
FE->>ACC : "执行转账"
ACC-->>FE : "转账结果"
```

（本图为概念流程图，不直接映射具体源码文件）

### 收款确认（概念说明）
- 流程节点：登记收款→匹配应收→确认入账→生成凭证
- 关键控制点：到账核对、票据合规、账户匹配、汇率换算（外币）

```mermaid
sequenceDiagram
participant U as "财务人员"
participant FE as "前端页面"
participant API as "收款 API"
participant GL as "总账系统"
U->>FE : "登记收款单"
FE->>API : "POST /erp/finance-receipt/create"
API-->>FE : "保存并待确认"
U->>FE : "确认收款"
FE->>API : "PUT /erp/finance-receipt/update-status"
API-->>FE : "状态更新"
FE->>GL : "生成收款凭证"
GL-->>FE : "凭证已入账"
```

（本图为概念流程图，不直接映射具体源码文件）

### 财务报表与对账（概念说明）
- 报表类型：资产负债表、利润表、现金流量表、科目余额表、明细账、总账
- 对账机制：银行对账单导入→勾对→差异调节→生成调节表
- 数据来源：凭证→总账→报表引擎

```mermaid
flowchart TD
T0["期初余额"] --> T1["期初未达账"]
T1 --> T2["银行对账单导入"]
T2 --> T3["勾对匹配"]
T3 --> T4{"差异？"}
T4 -- 是 --> T5["生成调节表"]
T4 -- 否 --> T6["生成对账报告"]
T5 --> T6
T6 --> T7["期末余额"]
```

（本图为概念流程图，不直接映射具体源码文件）

### 资金流水记录（概念说明）
- 来源：收款单/付款单→凭证→总账→资金流水
- 字段：流水号、交易日期、摘要、账户、收入/支出、余额、凭证号、业务单号、对方科目/客户/供应商等

```mermaid
flowchart TD
A["收款/付款单"] --> B["生成凭证"]
B --> C["记入总账"]
C --> D["生成资金流水"]
D --> E["对账与分析"]
```

（本图为概念流程图，不直接映射具体源码文件）

### 预算控制、费用报销、应收应付管理（概念说明）
- 预算控制：预算科目→额度占用→超支拦截→审批加签
- 费用报销：发票校验→费用归集→预算校验→挂账→冲销
- 应收应付：单据驱动→账龄分析→坏账准备→核销

```mermaid
flowchart TD
X0["预算设定"] --> X1["业务发生"]
X1 --> X2{"预算可用？"}
X2 -- 否 --> X3["阻断/加签"]
X2 -- 是 --> X4["正常入账"]
X4 --> X5["月末结转/摊销"]
```

（本图为概念流程图，不直接映射具体源码文件）

## 依赖关系分析
- 前端 UI 框架（web-antd、web-ele 等）共享同一套财务 API 封装
- 付款单与收款单 API 共享相同的请求客户端与分页/导出模式
- 银行账户 API 在多套 UI 中复用，便于统一账户选择与校验

```mermaid
graph LR
ANTDAPI["web-antd/finance/*"] --> COMMON["统一请求客户端"]
ELEAPI["web-ele/finance/*"] --> COMMON
COMMON --> BACKEND["后端 /erp/finance-*"]
PAY["payment/index.ts"] --> BACKEND
REC["receipt/index.ts"] --> BACKEND
ACC["account/index.ts"] --> BACKEND
```

图表来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)

## 性能考虑
- 分页查询：优先使用分页参数，避免一次性加载大量数据
- 导出能力：建议限制导出范围与条数，后台分批生成并提供下载链接
- 附件上传：控制文件大小与格式，采用分片或断点续传策略
- 缓存策略：对只读数据（如账户列表）进行本地缓存，减少重复请求
- 并发控制：批量操作（如批量删除）应限制并发数量，避免后端压力过大

## 故障排查指南
- 请求失败
  - 检查网络连通性与跨域配置
  - 查看统一请求客户端的日志与错误码
- 权限不足
  - 确认用户角色与菜单权限是否包含财务模块
  - 核对审批流程是否正确配置
- 数据异常
  - 校验必填字段与业务规则（金额、账户、科目等）
  - 对照单据状态机，确认当前操作是否允许
- 导出失败
  - 检查导出范围与数据量
  - 确认后端导出任务是否执行成功

## 结论
本仓库提供了付款单与收款单的核心 API 封装，覆盖了财务日常高频操作；银行账户 API 在多套 UI 中复用，便于统一管理。结合概念性的会计凭证生成、审批流、报表与对账、预算控制、费用报销与应收应付管理，可形成完整的财务数字化闭环。后续可在现有基础上扩展后端接口与前端视图，完善全流程能力。

## 附录
- 统一请求客户端：用于所有财务 API 的请求与响应封装
- 分页参数：适用于付款/收款单的分页查询
- 导出参数：适用于付款/收款单的 Excel 导出

章节来源
- [apps/web-antd/src/api/erp/finance/payment/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/payment/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/receipt/index.ts:1-96](file://apps/web-antd/src/api/erp/finance/receipt/index.ts#L1-L96)
- [apps/web-antd/src/api/erp/finance/account/index.ts](file://apps/web-antd/src/api/erp/finance/account/index.ts)
- [apps/web-ele/src/api/erp/finance/payment/index.ts](file://apps/web-ele/src/api/erp/finance/payment/index.ts)
- [apps/web-ele/src/api/erp/finance/receipt/index.ts](file://apps/web-ele/src/api/erp/finance/receipt/index.ts)
- [apps/web-ele/src/api/erp/finance/account/index.ts](file://apps/web-ele/src/api/erp/finance/account/index.ts)