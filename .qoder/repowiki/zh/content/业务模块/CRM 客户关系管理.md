# CRM 客户关系管理

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-antd/src/api/crm/clue/index.ts](file://apps/web-antd/src/api/crm/clue/index.ts)
- [apps/web-antd/src/api/crm/contact/index.ts](file://apps/web-antd/src/api/crm/contact/index.ts)
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/contract/index.ts](file://apps/web-antd/src/api/crm/contract/index.ts)
- [apps/web-antd/src/api/crm/product/index.ts](file://apps/web-antd/src/api/crm/product/index.ts)
- [apps/web-antd/src/api/crm/receivable/index.ts](file://apps/web-antd/src/api/crm/receivable/index.ts)
- [apps/web-antd/src/api/crm/followup/index.ts](file://apps/web-antd/src/api/crm/followup/index.ts)
- [apps/web-antd/src/api/crm/permission/index.ts](file://apps/web-antd/src/api/crm/permission/index.ts)
- [apps/web-antd/src/api/crm/operateLog/index.ts](file://apps/web-antd/src/api/crm/operateLog/index.ts)
- [apps/web-antd/src/api/crm/statistics/customer.ts](file://apps/web-antd/src/api/crm/statistics/customer.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向 CRM 客户关系管理模块，系统性梳理客户管理、商机管理、线索管理、联系人管理、合同管理、产品管理、应收账款、跟进记录与数据权限等核心能力；并结合前端 API 层定义，给出业务流程（客户生命周期、销售漏斗、客户价值评估）、数据模型设计、业务规则实现与报表统计的技术实现思路，辅以使用案例与最佳实践建议。

## 项目结构
CRM 功能位于前端应用的 CRM API 模块中，采用按领域分层的组织方式：每个实体（客户、线索、联系人、商机、合同、产品、回款、跟进记录、权限、操作日志、统计）均提供独立的 API 定义文件，统一通过请求客户端发起 HTTP 请求，返回分页结果或下载导出。

```mermaid
graph TB
subgraph "CRM 前端 API 层"
CUS["客户 API<br/>customer/index.ts"]
CLU["线索 API<br/>clue/index.ts"]
CON["联系人 API<br/>contact/index.ts"]
BUS["商机 API<br/>business/index.ts"]
CONC["合同 API<br/>contract/index.ts"]
PROD["产品 API<br/>product/index.ts"]
REC["回款 API<br/>receivable/index.ts"]
FUP["跟进记录 API<br/>followup/index.ts"]
PERM["数据权限 API<br/>permission/index.ts"]
LOG["操作日志 API<br/>operateLog/index.ts"]
STAT["统计 API<br/>statistics/customer.ts"]
end
CUS --> PERM
CLU --> PERM
CON --> PERM
BUS --> PERM
CONC --> PERM
REC --> PERM
FUP --> LOG
STAT --> CUS
STAT --> BUS
STAT --> CONC
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/clue/index.ts:1-87](file://apps/web-antd/src/api/crm/clue/index.ts#L1-L87)
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)
- [apps/web-antd/src/api/crm/operateLog/index.ts:1-36](file://apps/web-antd/src/api/crm/operateLog/index.ts#L1-L36)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/clue/index.ts:1-87](file://apps/web-antd/src/api/crm/clue/index.ts#L1-L87)
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)
- [apps/web-antd/src/api/crm/operateLog/index.ts:1-36](file://apps/web-antd/src/api/crm/operateLog/index.ts#L1-L36)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

## 核心组件
- 客户管理：支持分页查询、详情、新增/修改/删除、导出、导入模板下载、导入、转移、锁定/解锁、领取公海、分配公海、放入公海、更新成交状态、提醒与计数等。
- 线索管理：支持分页查询、详情、新增/修改/删除、导出、转移、转化为客户、待跟进计数等。
- 联系人管理：支持分页查询（按客户/商机）、详情、新增/修改/删除、导出、精简列表、批量建立联系人与商机关联/解除、转移等。
- 商机管理：支持分页查询（按客户/联系人）、详情、新增/修改/删除、导出、精简列表、状态更新、转移等。
- 合同管理：支持分页查询（按客户/商机）、详情、新增/修改/删除、导出、提交审核、转移、待审与到期提醒计数等。
- 产品管理：支持分页查询、精简列表、详情、新增/修改/删除、导出。
- 应收账款：支持分页查询（按客户）、详情、新增/修改/删除、导出、提交审核、待审计数等。
- 跟进记录：支持分页查询、新增、删除，可关联商机与联系人。
- 数据权限：支持权限列表、创建/编辑/删除权限、退出团队、业务转移、权限级别与业务类型枚举。
- 操作日志：支持按业务类型与业务 ID 查询分页日志。
- 统计分析：支持客户总量、跟进次数、跟进方式、合同摘要、公海分析、成交周期（按日期/用户/地区/产品）等多维度统计接口。

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:49-155](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L155)
- [apps/web-antd/src/api/crm/clue/index.ts:41-87](file://apps/web-antd/src/api/crm/clue/index.ts#L41-L87)
- [apps/web-antd/src/api/crm/contact/index.ts:53-141](file://apps/web-antd/src/api/crm/contact/index.ts#L53-L141)
- [apps/web-antd/src/api/crm/business/index.ts:60-129](file://apps/web-antd/src/api/crm/business/index.ts#L60-L129)
- [apps/web-antd/src/api/crm/contract/index.ts:57-134](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L134)
- [apps/web-antd/src/api/crm/product/index.ts:21-58](file://apps/web-antd/src/api/crm/product/index.ts#L21-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:39-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L39-L91)
- [apps/web-antd/src/api/crm/followup/index.ts:37-54](file://apps/web-antd/src/api/crm/followup/index.ts#L37-L54)
- [apps/web-antd/src/api/crm/permission/index.ts:57-86](file://apps/web-antd/src/api/crm/permission/index.ts#L57-L86)
- [apps/web-antd/src/api/crm/operateLog/index.ts:27-36](file://apps/web-antd/src/api/crm/operateLog/index.ts#L27-L36)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L278)

## 架构总览
前端通过统一请求客户端调用后端接口，各模块 API 文件集中定义了实体模型、分页参数、导出/导入/转移/审核等业务动作，形成清晰的“模型-服务-界面”三层结构。

```mermaid
sequenceDiagram
participant UI as "界面"
participant API as "CRM API 客户端"
participant S as "后端服务"
UI->>API : "调用分页查询/详情/新增/修改/删除"
API->>S : "HTTP 请求GET/POST/PUT/DELETE"
S-->>API : "返回分页结果/单条记录/下载链接"
API-->>UI : "渲染数据/触发下载/提示成功/失败"
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:49-99](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L99)
- [apps/web-antd/src/api/crm/business/index.ts:60-105](file://apps/web-antd/src/api/crm/business/index.ts#L60-L105)
- [apps/web-antd/src/api/crm/contract/index.ts:57-108](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L108)

## 详细组件分析

### 客户管理
- 数据模型要点：包含基础信息、负责人、联系方式、所属行业/地区、等级/来源、跟进状态与时间、成交状态、锁定状态、公海相关字段等。
- 关键接口：分页、详情、新增/修改/删除、导出、导入模板下载、导入、转移、锁定/解锁、领取公海、分配公海、放入公海、更新成交状态、提醒与计数等。
- 业务规则：支持“公海”机制（领取/分配/放入），支持成交状态变更与锁定控制；提供提醒类统计接口辅助运营。

```mermaid
flowchart TD
Start(["开始"]) --> List["分页查询客户"]
List --> Detail["查看详情"]
Detail --> Create["新增/修改/删除"]
Create --> Export["导出/导入"]
Create --> Transfer["转移/锁定/解锁"]
Create --> Pool["领取/分配/放入公海"]
Pool --> Deal["更新成交状态"]
Deal --> Count["提醒与计数"]
Count --> End(["结束"])
```

图表来源
- [apps/web-antd/src/api/crm/customer/index.ts:49-155](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L155)

章节来源
- [apps/web-antd/src/api/crm/customer/index.ts:7-39](file://apps/web-antd/src/api/crm/customer/index.ts#L7-L39)
- [apps/web-antd/src/api/crm/customer/index.ts:49-155](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L155)

### 线索管理
- 数据模型要点：线索与客户关联、转化状态、负责人、联系方式、所属行业/地区、等级/来源、跟进状态与时间等。
- 关键接口：分页、详情、新增/修改/删除、导出、转移、转化为客户、待跟进计数等。
- 业务规则：线索可转化为客户，支持转移与待跟进提醒。

```mermaid
sequenceDiagram
participant UI as "界面"
participant API as "线索 API"
participant S as "后端服务"
UI->>API : "查询线索分页"
API->>S : "GET /crm/clue/page"
S-->>API : "分页结果"
API-->>UI : "展示线索列表"
UI->>API : "线索转化为客户"
API->>S : "PUT /crm/clue/transform"
S-->>API : "成功/失败"
API-->>UI : "刷新列表/提示"
```

图表来源
- [apps/web-antd/src/api/crm/clue/index.ts:41-81](file://apps/web-antd/src/api/crm/clue/index.ts#L41-L81)

章节来源
- [apps/web-antd/src/api/crm/clue/index.ts:7-39](file://apps/web-antd/src/api/crm/clue/index.ts#L7-L39)
- [apps/web-antd/src/api/crm/clue/index.ts:41-87](file://apps/web-antd/src/api/crm/clue/index.ts#L41-L87)

### 联系人管理
- 数据模型要点：联系人与客户关联、性别、主联系人标记、职务、上级联系人、负责人、联系方式、跟进状态与时间等。
- 关键接口：按客户/商机分页、详情、新增/修改/删除、导出、精简列表、批量建立/解除联系人与商机关联、转移等。
- 业务规则：支持联系人与商机双向关联，便于多业务场景下的联系人管理。

```mermaid
flowchart TD
A["联系人分页查询"] --> B{"按客户/商机筛选"}
B --> |客户| C["按客户分页"]
B --> |商机| D["按商机分页"]
C --> E["建立/解除关联"]
D --> E
E --> F["转移/导出/删除"]
```

图表来源
- [apps/web-antd/src/api/crm/contact/index.ts:53-141](file://apps/web-antd/src/api/crm/contact/index.ts#L53-L141)

章节来源
- [apps/web-antd/src/api/crm/contact/index.ts:7-51](file://apps/web-antd/src/api/crm/contact/index.ts#L7-L51)
- [apps/web-antd/src/api/crm/contact/index.ts:53-141](file://apps/web-antd/src/api/crm/contact/index.ts#L53-L141)

### 商机管理
- 数据模型要点：商机与客户关联、状态分类（类型/明细）、负责人、产品明细、金额与折扣、跟进状态与时间、成交时间/备注等。
- 关键接口：按客户/联系人分页、详情、新增/修改/删除、导出、精简列表、状态更新、转移等。
- 业务规则：支持状态更新与转移，便于销售流程推进与责任划分。

```mermaid
sequenceDiagram
participant UI as "界面"
participant API as "商机 API"
participant S as "后端服务"
UI->>API : "更新商机状态"
API->>S : "PUT /crm/business/update-status"
S-->>API : "成功/失败"
API-->>UI : "刷新视图"
```

图表来源
- [apps/web-antd/src/api/crm/business/index.ts:100-105](file://apps/web-antd/src/api/crm/business/index.ts#L100-L105)

章节来源
- [apps/web-antd/src/api/crm/business/index.ts:7-58](file://apps/web-antd/src/api/crm/business/index.ts#L7-L58)
- [apps/web-antd/src/api/crm/business/index.ts:60-129](file://apps/web-antd/src/api/crm/business/index.ts#L60-L129)

### 合同管理
- 数据模型要点：合同与客户/商机关联、签署联系人/用户、流程实例、订单/生效/结束日期、产品明细、金额与折扣、审核状态、备注等。
- 关键接口：按客户/商机分页、详情、新增/修改/删除、导出、提交审核、转移、待审与到期提醒计数等。
- 业务规则：支持流程审批与到期提醒，便于财务与法务协同。

```mermaid
sequenceDiagram
participant UI as "界面"
participant API as "合同 API"
participant S as "后端服务"
UI->>API : "提交合同审核"
API->>S : "PUT /crm/contract/submit"
S-->>API : "成功/失败"
API-->>UI : "刷新待审计数"
```

图表来源
- [apps/web-antd/src/api/crm/contract/index.ts:115-118](file://apps/web-antd/src/api/crm/contract/index.ts#L115-L118)

章节来源
- [apps/web-antd/src/api/crm/contract/index.ts:7-55](file://apps/web-antd/src/api/crm/contract/index.ts#L7-L55)
- [apps/web-antd/src/api/crm/contract/index.ts:57-134](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L134)

### 产品管理
- 数据模型要点：产品名称/编号/单位/单价/状态/分类/描述/负责人等。
- 关键接口：分页、精简列表、详情、新增/修改/删除、导出。
- 业务规则：产品作为合同/商机的基础物料，支持统一维护与复用。

章节来源
- [apps/web-antd/src/api/crm/product/index.ts:5-19](file://apps/web-antd/src/api/crm/product/index.ts#L5-L19)
- [apps/web-antd/src/api/crm/product/index.ts:21-58](file://apps/web-antd/src/api/crm/product/index.ts#L21-L58)

### 应收账款
- 数据模型要点：回款编号/期数、合同关联、审核状态/流程实例、回款时间/类型/金额、负责人、备注等。
- 关键接口：按客户分页、详情、新增/修改/删除、导出、提交审核、待审计数等。
- 业务规则：支持流程审批与待审提醒，便于财务对账与催收。

章节来源
- [apps/web-antd/src/api/crm/receivable/index.ts:5-37](file://apps/web-antd/src/api/crm/receivable/index.ts#L5-L37)
- [apps/web-antd/src/api/crm/receivable/index.ts:39-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L39-L91)

### 跟进记录
- 数据模型要点：关联业务类型/编号、跟进类型、内容、图片/附件、下次联系时间、关联商机/联系人等。
- 关键接口：分页、新增、删除。
- 业务规则：支持多维关联，便于销售过程留痕与复盘。

章节来源
- [apps/web-antd/src/api/crm/followup/index.ts:5-35](file://apps/web-antd/src/api/crm/followup/index.ts#L5-L35)
- [apps/web-antd/src/api/crm/followup/index.ts:37-54](file://apps/web-antd/src/api/crm/followup/index.ts#L37-L54)

### 数据权限与操作日志
- 数据权限：支持权限列表、创建/编辑/删除权限、退出团队、业务转移、权限级别与业务类型枚举。
- 操作日志：支持按业务类型与业务 ID 查询分页日志。
- 业务规则：通过权限控制数据可见性与操作范围，通过日志追踪关键操作。

```mermaid
classDiagram
class 权限 {
+业务类型
+业务ID
+权限级别
+目标业务类型
}
class 日志 {
+业务类型
+业务ID
+操作类型
+内容
}
权限 <.. 日志 : "用于审计与追踪"
```

图表来源
- [apps/web-antd/src/api/crm/permission/index.ts:3-32](file://apps/web-antd/src/api/crm/permission/index.ts#L3-L32)
- [apps/web-antd/src/api/crm/operateLog/index.ts:7-25](file://apps/web-antd/src/api/crm/operateLog/index.ts#L7-L25)

章节来源
- [apps/web-antd/src/api/crm/permission/index.ts:3-86](file://apps/web-antd/src/api/crm/permission/index.ts#L3-L86)
- [apps/web-antd/src/api/crm/operateLog/index.ts:7-36](file://apps/web-antd/src/api/crm/operateLog/index.ts#L7-L36)

### 统计分析
- 统计维度：客户总量（按日期/用户）、客户跟进次数（按日期/用户/方式）、合同摘要、公海分析（按日期/用户）、客户成交周期（按日期/用户/地区/产品）。
- 接口策略：根据激活标签动态路由到不同统计接口，支持图表与表格双形态数据。

```mermaid
flowchart TD
A["选择统计标签"] --> B{"标签类型"}
B --> |总量/跟进/公海| C["按日期/用户聚合"]
B --> |成交周期| D["按日期/用户/地区/产品聚合"]
C --> E["返回图表/表格数据"]
D --> E
```

图表来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)

章节来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:3-103](file://apps/web-antd/src/api/crm/statistics/customer.ts#L3-L103)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L278)

## 依赖分析
- 模块内聚：各实体 API 文件围绕单一职责（CRUD/导出/导入/转移/审核/统计）组织，内聚度高。
- 模块耦合：客户/线索/联系人/商机/合同/产品/回款均依赖数据权限 API 实现业务转移与权限控制；统计模块依赖多个实体的数据。
- 外部依赖：统一通过请求客户端封装 HTTP 调用，便于统一拦截与错误处理。

```mermaid
graph LR
PERM["权限 API"] --> CUS["客户 API"]
PERM --> CLU["线索 API"]
PERM --> CON["联系人 API"]
PERM --> BUS["商机 API"]
PERM --> CONC["合同 API"]
PERM --> REC["回款 API"]
CUS --> STAT["统计 API"]
BUS --> STAT
CONC --> STAT
```

图表来源
- [apps/web-antd/src/api/crm/permission/index.ts:57-86](file://apps/web-antd/src/api/crm/permission/index.ts#L57-L86)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)

章节来源
- [apps/web-antd/src/api/crm/permission/index.ts:57-86](file://apps/web-antd/src/api/crm/permission/index.ts#L57-L86)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)

## 性能考虑
- 分页与导出：优先使用分页接口，避免一次性加载大量数据；导出采用后台异步任务与下载链接模式，降低前端压力。
- 批量操作：转移/导入/导出等批量场景建议限制单次数量，配合进度反馈与错误重试。
- 缓存与去抖：对高频查询（如精简列表、计数接口）可在前端做缓存与去抖处理，减少重复请求。
- 图表渲染：统计接口返回标准化数据，前端按需渲染，避免大对象深拷贝与频繁重绘。

## 故障排查指南
- 常见问题
  - 导出/导入失败：检查模板版本与字段映射，确认上传文件格式与大小限制。
  - 权限不足：确认当前用户是否具备相应业务类型的读写/只读权限，必要时通过权限 API 重新授权。
  - 公海操作异常：确认客户是否已进入公海、是否满足领取/分配条件。
  - 审核流程未更新：确认提交审核后流程实例状态是否正确流转，查看待审计数是否变化。
- 定位手段
  - 使用操作日志接口按业务类型与业务 ID 查询历史记录，定位关键节点。
  - 结合统计接口验证数据一致性（如成交周期、跟进次数）。

章节来源
- [apps/web-antd/src/api/crm/operateLog/index.ts:27-36](file://apps/web-antd/src/api/crm/operateLog/index.ts#L27-L36)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-167](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L167)

## 结论
该 CRM 前端 API 模块以清晰的领域划分与统一的请求封装，覆盖客户生命周期中的关键环节：从线索到客户、从联系人到商机、从合同到回款，配套权限控制与操作日志，辅以多维度统计分析，能够支撑销售漏斗管理与客户价值评估。建议在业务落地时，结合权限策略与流程规范，完善前端交互与后端校验，确保数据质量与用户体验。

## 附录
- 使用案例与最佳实践
  - 线索到客户的转化：建立线索跟进记录，设置下次联系时间，转化后自动同步为新客户并保留历史记录。
  - 商机到合同：在商机中选择产品与数量，生成合同草稿，提交审核后进入执行阶段。
  - 客户生命周期管理：定期导出客户与合同数据，结合统计分析识别高价值客户与潜在流失风险。
  - 销售漏斗分析：按阶段统计商机数量与金额，结合成交周期评估销售效率。
  - 客户价值评估：结合合同金额、回款状态与跟进频次，构建客户分级与预测模型。