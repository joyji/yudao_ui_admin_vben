# 合同管理 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/contract/index.ts](file://apps/web-antd/src/api/crm/contract/index.ts)
- [apps/web-antd/src/api/crm/contract/config/index.ts](file://apps/web-antd/src/api/crm/contract/config/index.ts)
- [apps/web-antd/src/views/crm/contract/data.ts](file://apps/web-antd/src/views/crm/contract/data.ts)
- [apps/web-antd/src/views/crm/contract/detail/data.ts](file://apps/web-antd/src/views/crm/contract/detail/data.ts)
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-antd/src/api/system/user/index.ts](file://apps/web-antd/src/api/system/user/index.ts)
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
本文件为合同管理模块的 API 文档，覆盖合同全生命周期管理：创建、审批、签署、执行、归档等环节；同时涵盖合同模板管理、合同变更、合同续签、合同终止等扩展能力，并给出合同履行监控、回款计划、合同风险评估等业务集成指引。文档面向前后端开发者与产品/运营人员，既提供接口定义，也提供数据模型与调用流程说明。

## 项目结构
合同管理 API 主要位于 CRM 子系统中，前端通过统一请求客户端封装调用后端接口。核心文件组织如下：
- 合同 API：apps/web-antd/src/api/crm/contract/index.ts
- 合同配置 API：apps/web-antd/src/api/crm/contract/config/index.ts
- 合同视图与表单配置：apps/web-antd/src/views/crm/contract/data.ts、apps/web-antd/src/views/crm/contract/detail/data.ts
- 相关依赖 API：商机、客户、用户

```mermaid
graph TB
subgraph "前端"
CAPI["合同 API<br/>contract/index.ts"]
CCfg["合同配置 API<br/>contract/config/index.ts"]
VData["合同视图表单/列配置<br/>views/crm/contract/data.ts"]
VDetail["合同详情配置<br/>views/crm/contract/detail/data.ts"]
Biz["商机 API<br/>business/index.ts"]
Cust["客户 API<br/>customer/index.ts"]
User["用户 API<br/>system/user/index.ts"]
end
subgraph "后端"
SAPI["合同服务接口"]
SCfg["合同配置服务接口"]
end
CAPI --> SAPI
CCfg --> SCfg
VData --> CAPI
VDetail --> CAPI
VData --> Biz
VData --> Cust
VData --> User
```

**图表来源**
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/contract/config/index.ts:1-22](file://apps/web-antd/src/api/crm/contract/config/index.ts#L1-L22)
- [apps/web-antd/src/views/crm/contract/data.ts:1-416](file://apps/web-antd/src/views/crm/contract/data.ts#L1-L416)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:1-101](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L1-L101)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/contract/config/index.ts:1-22](file://apps/web-antd/src/api/crm/contract/config/index.ts#L1-L22)
- [apps/web-antd/src/views/crm/contract/data.ts:1-416](file://apps/web-antd/src/views/crm/contract/data.ts#L1-L416)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:1-101](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L1-L101)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)

## 核心组件
- 合同数据模型：合同基础信息、产品明细、金额与期限、审批状态、签署人等
- 合同配置模型：通知开关与提醒天数
- 合同视图与表单：新增/编辑表单、列表查询表单、表格列、详情页描述项
- 相关依赖：商机、客户、用户

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:7-55](file://apps/web-antd/src/api/crm/contract/index.ts#L7-L55)
- [apps/web-antd/src/api/crm/contract/config/index.ts:3-9](file://apps/web-antd/src/api/crm/contract/config/index.ts#L3-L9)
- [apps/web-antd/src/views/crm/contract/data.ts:14-243](file://apps/web-antd/src/views/crm/contract/data.ts#L14-L243)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:10-100](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L10-L100)

## 架构总览
合同管理从前端 API 到后端服务的交互路径如下：

```mermaid
sequenceDiagram
participant FE as "前端页面"
participant API as "合同 API"
participant CFG as "合同配置 API"
participant SVC as "后端合同服务"
FE->>API : "查询合同列表/详情/创建/更新/删除/导出/提交审核/转移"
API->>SVC : "HTTP 请求"
SVC-->>API : "返回数据/结果"
API-->>FE : "响应数据"
FE->>CFG : "获取/保存合同配置"
CFG->>SVC : "HTTP 请求"
SVC-->>CFG : "返回配置"
CFG-->>FE : "响应配置"
```

**图表来源**
- [apps/web-antd/src/api/crm/contract/index.ts:57-133](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L133)
- [apps/web-antd/src/api/crm/contract/config/index.ts:11-21](file://apps/web-antd/src/api/crm/contract/config/index.ts#L11-L21)

## 详细组件分析

### 合同 API 组件
- 接口职责
  - 列表分页与筛选：按客户、按商机、通用分页
  - 详情查询与简单列表
  - 新增、修改、删除
  - 导出 Excel
  - 提交审核、合同转移
  - 待审核数量、即将到期提醒数量

- 关键接口一览
  - 列表分页：getContractPage
  - 按客户分页：getContractPageByCustomer
  - 按商机分页：getContractPageByBusiness
  - 详情：getContract
  - 简单列表：getContractSimpleList
  - 新增：createContract
  - 修改：updateContract
  - 删除：deleteContract
  - 导出：exportContract
  - 提交审核：submitContract
  - 转移：transferContract
  - 待审核数量：getAuditContractCount
  - 即将到期提醒数量：getRemindContractCount

- 数据模型要点
  - 合同基础信息：编号、名称、客户、商机、下单时间、起止时间、负责人、审批状态、备注等
  - 金额相关：产品总金额、整单折扣、折扣后金额、应收金额、已回款金额
  - 签署信息：公司签约人、客户签约人
  - 产品明细：产品 ID、名称、单价、数量、合同价、小计等

```mermaid
classDiagram
class Contract {
+number id
+string name
+string no
+number customerId
+string customerName
+number businessId
+string businessName
+date orderDate
+date startTime
+date endTime
+number totalProductPrice
+number discountPercent
+number totalPrice
+number totalReceivablePrice
+number signContactId
+string signContactName
+number signUserId
+string signUserName
+string remark
+date createTime
+string creator
+string creatorName
+date updateTime
}
class ContractProduct {
+number id
+number productId
+string productName
+string productNo
+number productUnit
+number productPrice
+number contractPrice
+number count
+number totalPrice
}
Contract "1" o-- "*" ContractProduct : "包含"
```

**图表来源**
- [apps/web-antd/src/api/crm/contract/index.ts:9-54](file://apps/web-antd/src/api/crm/contract/index.ts#L9-L54)

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:57-133](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L133)

### 合同配置 API 组件
- 接口职责
  - 获取合同配置：通知开关、提醒天数
  - 保存合同配置

- 数据模型要点
  - Config：notifyEnabled、notifyDays

```mermaid
flowchart TD
Start(["获取/保存合同配置"]) --> Get["获取配置"]
Get --> Save["保存配置"]
Save --> Done(["完成"])
```

**图表来源**
- [apps/web-antd/src/api/crm/contract/config/index.ts:11-21](file://apps/web-antd/src/api/crm/contract/config/index.ts#L11-L21)

**章节来源**
- [apps/web-antd/src/api/crm/contract/config/index.ts:1-22](file://apps/web-antd/src/api/crm/contract/config/index.ts#L1-L22)

### 合同视图与表单组件
- 表单与校验
  - 新增/编辑表单字段：合同编号（生成）、名称、负责人、客户、商机、下单日期、起止时间、公司/客户签约人、备注、产品清单、产品总金额、整单折扣、折扣后金额
  - 校验规则：必填、数值范围、联动计算折扣后金额
- 列表与详情
  - 列表列：编号、名称、客户、商机、合同金额、下单时间、起止时间、签约人、回款金额、负责人、部门、更新/创建时间、状态、操作
  - 详情页描述项：客户、合同金额、下单时间、回款金额、负责人等

```mermaid
flowchart TD
FormInit["初始化表单"] --> Fields["渲染字段与依赖"]
Fields --> Validate["字段校验"]
Validate --> Compute["联动计算折扣后金额"]
Compute --> Submit["提交新增/更新"]
```

**图表来源**
- [apps/web-antd/src/views/crm/contract/data.ts:14-243](file://apps/web-antd/src/views/crm/contract/data.ts#L14-L243)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:10-100](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L10-L100)

**章节来源**
- [apps/web-antd/src/views/crm/contract/data.ts:1-416](file://apps/web-antd/src/views/crm/contract/data.ts#L1-L416)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:1-101](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L1-L101)

### 相关依赖 API 组件
- 商机 API
  - 列表、详情、新增、修改、删除、导出、状态更新、转移、按客户/联系人查询
- 客户 API
  - 列表、详情、新增、修改、删除、导出、导入模板、导入、转移、锁定/解锁、公海相关、成交状态、提醒数量
- 用户 API
  - 列表、详情、新增、修改、删除、导出、导入模板、导入、重置密码、状态变更、简单列表

这些 API 在合同表单中被用于选择客户、商机、负责人、客户签约人等。

**章节来源**
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/system/user/index.ts:1-89](file://apps/web-antd/src/api/system/user/index.ts#L1-L89)

## 依赖关系分析
- 前端层
  - 视图层依赖合同 API 与相关依赖 API（商机、客户、用户）
  - 合同 API 依赖统一请求客户端
- 后端层
  - 合同服务与合同配置服务对外暴露 REST 接口
- 耦合与内聚
  - 合同 API 与视图层解耦，便于复用
  - 相关依赖 API 独立维护，降低跨模块耦合

```mermaid
graph LR
V["视图层<br/>views/crm/contract/*"] --> A["合同 API<br/>contract/index.ts"]
V --> BZ["商机 API<br/>business/index.ts"]
V --> CU["客户 API<br/>customer/index.ts"]
V --> U["用户 API<br/>system/user/index.ts"]
A --> R["请求客户端"]
BZ --> R
CU --> R
U --> R
```

**图表来源**
- [apps/web-antd/src/views/crm/contract/data.ts:8-12](file://apps/web-antd/src/views/crm/contract/data.ts#L8-L12)
- [apps/web-antd/src/api/crm/contract/index.ts:5-5](file://apps/web-antd/src/api/crm/contract/index.ts#L5-L5)
- [apps/web-antd/src/api/crm/business/index.ts:1-5](file://apps/web-antd/src/api/crm/business/index.ts#L1-L5)
- [apps/web-antd/src/api/crm/customer/index.ts:1-5](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L5)
- [apps/web-antd/src/api/system/user/index.ts:1-3](file://apps/web-antd/src/api/system/user/index.ts#L1-L3)

**章节来源**
- [apps/web-antd/src/views/crm/contract/data.ts:8-12](file://apps/web-antd/src/views/crm/contract/data.ts#L8-L12)
- [apps/web-antd/src/api/crm/contract/index.ts:5-5](file://apps/web-antd/src/api/crm/contract/index.ts#L5-L5)
- [apps/web-antd/src/api/crm/business/index.ts:1-5](file://apps/web-antd/src/api/crm/business/index.ts#L1-L5)
- [apps/web-antd/src/api/crm/customer/index.ts:1-5](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L5)
- [apps/web-antd/src/api/system/user/index.ts:1-3](file://apps/web-antd/src/api/system/user/index.ts#L1-L3)

## 性能考量
- 列表分页与筛选
  - 使用分页参数避免一次性加载大量数据
  - 对常用筛选字段（如客户、合同名称、编号）建立索引可提升查询性能
- 计算与格式化
  - 折扣后金额在前端联动计算，减少后端重复计算
  - 金额与日期格式化统一处理，避免重复逻辑
- 导出与上传
  - 导出采用下载方式，建议后端分批输出或流式输出
  - 导入采用上传方式，建议限制文件大小与类型

## 故障排查指南
- 常见问题
  - 无法获取客户/商机/用户下拉列表：检查相关 API 是否可用、网络是否正常
  - 提交审核失败：确认合同状态与权限、流程实例是否存在
  - 导出失败：检查后端导出接口权限与文件路径
- 建议排查步骤
  - 查看浏览器网络面板与后端日志
  - 核对请求参数与数据模型字段映射
  - 验证权限与流程状态

## 结论
合同管理 API 已具备完整的 CRUD、审批、导出、配置与统计能力，配合视图层的表单与列配置，能够满足合同全生命周期管理需求。建议后续完善合同模板、变更、续签、终止等扩展接口，并在后端实现相应的业务规则与流程控制。

## 附录

### 合同 API 接口定义
- 查询合同列表
  - 方法：GET
  - 路径：/crm/contract/page
  - 参数：分页参数
  - 返回：分页结果
- 查询合同列表（按客户）
  - 方法：GET
  - 路径：/crm/contract/page-by-customer
  - 参数：分页参数
  - 返回：分页结果
- 查询合同列表（按商机）
  - 方法：GET
  - 路径：/crm/contract/page-by-business
  - 参数：分页参数
  - 返回：分页结果
- 查询合同详情
  - 方法：GET
  - 路径：/crm/contract/get
  - 参数：id
  - 返回：合同详情
- 查询合同简单列表
  - 方法：GET
  - 路径：/crm/contract/simple-list
  - 参数：customerId
  - 返回：合同列表
- 新增合同
  - 方法：POST
  - 路径：/crm/contract/create
  - 参数：合同对象
  - 返回：结果
- 修改合同
  - 方法：PUT
  - 路径：/crm/contract/update
  - 参数：合同对象
  - 返回：结果
- 删除合同
  - 方法：DELETE
  - 路径：/crm/contract/delete
  - 参数：id
  - 返回：结果
- 导出合同
  - 方法：GET
  - 路径：/crm/contract/export-excel
  - 参数：导出参数
  - 返回：Excel 文件
- 提交审核
  - 方法：PUT
  - 路径：/crm/contract/submit
  - 参数：id
  - 返回：结果
- 合同转移
  - 方法：PUT
  - 路径：/crm/contract/transfer
  - 参数：转移请求
  - 返回：结果
- 待审核合同数量
  - 方法：GET
  - 路径：/crm/contract/audit-count
  - 返回：数量
- 即将到期提醒合同数量
  - 方法：GET
  - 路径：/crm/contract/remind-count
  - 返回：数量

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:57-133](file://apps/web-antd/src/api/crm/contract/index.ts#L57-L133)

### 合同配置 API 接口定义
- 获取合同配置
  - 方法：GET
  - 路径：/crm/contract-config/get
  - 返回：配置对象
- 保存合同配置
  - 方法：PUT
  - 路径：/crm/contract-config/save
  - 参数：配置对象
  - 返回：结果

**章节来源**
- [apps/web-antd/src/api/crm/contract/config/index.ts:11-21](file://apps/web-antd/src/api/crm/contract/config/index.ts#L11-L21)

### 合同数据模型字段说明
- 合同基础信息
  - 编号、名称、客户、商机、下单时间、起止时间、负责人、审批状态、备注
- 金额与回款
  - 产品总金额、整单折扣、折扣后金额、应收金额、已回款金额、未回款金额
- 签署信息
  - 公司签约人、客户签约人
- 产品明细
  - 产品 ID、名称、单价、数量、合同价、小计

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:9-54](file://apps/web-antd/src/api/crm/contract/index.ts#L9-L54)
- [apps/web-antd/src/views/crm/contract/data.ts:197-241](file://apps/web-antd/src/views/crm/contract/data.ts#L197-L241)
- [apps/web-antd/src/views/crm/contract/detail/data.ts:40-99](file://apps/web-antd/src/views/crm/contract/detail/data.ts#L40-L99)

### 合同模板管理、变更、续签、终止集成指引
- 模板管理
  - 建议在后端提供“合同模板”资源，支持模板创建、应用到合同、版本管理
  - 前端提供模板选择与预览
- 合同变更
  - 建议引入“变更申请”流程，支持金额、期限、条款调整
  - 变更审批通过后同步更新合同主数据
- 合同续签
  - 建议在合同到期前触发续签流程，支持自动提醒与续签申请
- 合同终止
  - 支持提前终止与到期终止，终止后冻结相关权限与流程

[本节为概念性集成指引，不直接分析具体文件，故无章节来源]