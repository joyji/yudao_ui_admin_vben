# CRM 客户关系 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/business/index.ts](file://apps/web-antd/src/api/crm/business/index.ts)
- [apps/web-antd/src/api/crm/customer/index.ts](file://apps/web-antd/src/api/crm/customer/index.ts)
- [apps/web-antd/src/api/crm/contract/index.ts](file://apps/web-antd/src/api/crm/contract/index.ts)
- [apps/web-antd/src/api/crm/contact/index.ts](file://apps/web-antd/src/api/crm/contact/index.ts)
- [apps/web-antd/src/api/crm/followup/index.ts](file://apps/web-antd/src/api/crm/followup/index.ts)
- [apps/web-antd/src/api/crm/product/index.ts](file://apps/web-antd/src/api/crm/product/index.ts)
- [apps/web-antd/src/api/crm/receivable/index.ts](file://apps/web-antd/src/api/crm/receivable/index.ts)
- [apps/web-antd/src/api/crm/permission/index.ts](file://apps/web-antd/src/api/crm/permission/index.ts)
- [apps/web-antd/src/api/crm/statistics/rank.ts](file://apps/web-antd/src/api/crm/statistics/rank.ts)
- [apps/web-antd/src/api/crm/statistics/customer.ts](file://apps/web-antd/src/api/crm/statistics/customer.ts)
- [apps/web-antd/src/router/routes/modules/crm.ts](file://apps/web-antd/src/router/routes/modules/crm.ts)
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
本文件为 CRM（客户关系管理）模块的 API 文档，覆盖客户管理、商机管理、合同管理、联系人管理、跟进记录、产品管理、回款管理以及统计分析等能力。文档提供各模块的接口规范、数据模型、状态流转与集成建议，帮助前后端协同开发与对接。

## 项目结构
CRM API 位于前端应用的统一 API 层中，采用按功能域划分的组织方式：
- 每个功能域一个 index.ts 文件，导出对应的请求方法与数据模型命名空间
- 统一通过请求客户端封装网络调用与下载上传
- 统计模块提供排行榜与客户维度分析接口
- 权限模块提供数据权限与转移相关接口

```mermaid
graph TB
subgraph "CRM 功能域"
A["客户管理<br/>customer/index.ts"]
B["商机管理<br/>business/index.ts"]
C["合同管理<br/>contract/index.ts"]
D["联系人管理<br/>contact/index.ts"]
E["跟进记录<br/>followup/index.ts"]
F["产品管理<br/>product/index.ts"]
G["回款管理<br/>receivable/index.ts"]
H["统计分析<br/>statistics/*"]
I["数据权限<br/>permission/index.ts"]
end
subgraph "请求层"
R["requestClient<br/>统一请求封装"]
end
A --> R
B --> R
C --> R
D --> R
E --> R
F --> R
G --> R
H --> R
I --> R
```

**图表来源**
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

**章节来源**
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

## 核心组件
- 请求客户端：统一处理 GET/POST/PUT/DELETE/下载/上传等操作，所有 CRM 接口通过该客户端发起
- 数据模型命名空间：每个模块以命名空间定义实体结构，便于类型约束与 IDE 提示
- 统一分页参数：PageParam/PageResult 用于分页查询场景
- 权限与转移：提供数据权限与跨模块转移能力，支持负责人变更与团队协作

**章节来源**
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

## 架构总览
以下序列图展示“创建客户并生成跟进记录”的典型流程，体现前端 API 与后端服务的交互：

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "CRM 客户 API"
participant FU as "跟进记录 API"
participant S as "后端服务"
FE->>API : POST "/crm/customer/create"<br/>提交客户信息
API->>S : 创建客户
S-->>API : 返回客户ID
API-->>FE : 客户对象
FE->>FU : POST "/crm/follow-up-record/create"<br/>提交跟进记录
FU->>S : 创建跟进记录
S-->>FU : 返回跟进记录
FU-->>FE : 跟进记录对象
```

**图表来源**
- [apps/web-antd/src/api/crm/customer/index.ts:64-77](file://apps/web-antd/src/api/crm/customer/index.ts#L64-L77)
- [apps/web-antd/src/api/crm/followup/index.ts:45-53](file://apps/web-antd/src/api/crm/followup/index.ts#L45-L53)

## 详细组件分析

### 客户管理 API
- 功能范围：客户信息维护、导入导出、公海管理、成交状态、统计指标
- 主要接口
  - 列表/详情/新增/修改/删除
  - 导出、导入模板下载、批量导入
  - 精简列表、转移、锁定/解锁、领取/分配/放入公海
  - 成交状态更新、提醒与待跟进统计
- 数据模型要点
  - 客户基础信息、负责人、联系方式、所属行业/等级/来源、备注、创建/更新时间
  - 公海相关字段（如距进入公海天数）

```mermaid
flowchart TD
Start(["开始"]) --> List["分页查询客户列表"]
List --> Detail["查询客户详情"]
Detail --> Create["新增客户"]
Detail --> Update["修改客户"]
Detail --> Delete["删除客户"]
Detail --> Export["导出客户"]
Detail --> Import["导入客户"]
Detail --> Transfer["客户转移"]
Detail --> Lock["锁定/解锁"]
Detail --> Pool["领取/分配/放入公海"]
Detail --> Deal["更新成交状态"]
Detail --> Stats["统计指标查询"]
Stats --> End(["结束"])
```

**图表来源**
- [apps/web-antd/src/api/crm/customer/index.ts:49-155](file://apps/web-antd/src/api/crm/customer/index.ts#L49-L155)

**章节来源**
- [apps/web-antd/src/api/crm/customer/index.ts:1-155](file://apps/web-antd/src/api/crm/customer/index.ts#L1-L155)

### 商机管理 API
- 功能范围：商机全生命周期管理、关联产品、状态更新、导出、转移
- 主要接口
  - 列表/详情/新增/修改/删除
  - 基于客户/联系人的分页查询
  - 状态更新、导出、转移
- 数据模型要点
  - 商机基础信息、负责人、状态分类、成交时间、折扣与总价、备注
  - 关联产品明细（产品ID/名称/单价/数量/小计）

```mermaid
classDiagram
class 商机 {
+id : number
+name : string
+customerId : number
+ownerUserId : number
+statusTypeId : number
+statusId : number
+totalProductPrice : number
+totalPrice : number
+discountPercent : number
+remark : string
+products : 产品[]
}
class 产品 {
+id : number
+productId : number
+productName : string
+productPrice : number
+businessPrice : number
+count : number
+totalPrice : number
}
商机 --> 产品 : "包含"
```

**图表来源**
- [apps/web-antd/src/api/crm/business/index.ts:7-58](file://apps/web-antd/src/api/crm/business/index.ts#L7-L58)

**章节来源**
- [apps/web-antd/src/api/crm/business/index.ts:1-129](file://apps/web-antd/src/api/crm/business/index.ts#L1-L129)

### 合同管理 API
- 功能范围：合同全生命周期、审批流、导出、转移、待审/到期提醒
- 主要接口
  - 列表/详情/新增/修改/删除
  - 基于客户/商机的分页查询
  - 提交审核、转移、导出
  - 待审/到期提醒数量统计
- 数据模型要点
  - 合同基础信息、业务单据、负责人、起止时间、产品明细、回款总额、签署联系人/用户

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "合同 API"
participant S as "后端服务"
FE->>API : POST "/crm/contract/create"<br/>提交合同
API->>S : 创建合同
S-->>API : 返回合同ID
API-->>FE : 合同对象
FE->>API : PUT "/crm/contract/submit?id={id}"<br/>提交审核
API->>S : 提交审批
S-->>API : 审核状态
API-->>FE : 成功/失败
```

**图表来源**
- [apps/web-antd/src/api/crm/contract/index.ts:95-128](file://apps/web-antd/src/api/crm/contract/index.ts#L95-L128)

**章节来源**
- [apps/web-antd/src/api/crm/contract/index.ts:1-134](file://apps/web-antd/src/api/crm/contract/index.ts#L1-L134)

### 联系人管理 API
- 功能范围：联系人 CRUD、关联商机/客户、批量关联/解除、导出、转移
- 主要接口
  - 列表/详情/新增/修改/删除
  - 基于客户/商机的分页查询
  - 批量关联/解除、导出、转移
- 数据模型要点
  - 联系人基础信息、客户关联、性别/职务/主联系人标识、负责人、地址等

```mermaid
flowchart TD
A["查询联系人列表"] --> B["新增联系人"]
A --> C["修改联系人"]
A --> D["删除联系人"]
A --> E["导出联系人"]
A --> F["批量关联商机"]
A --> G["批量解除关联"]
A --> H["联系人转移"]
```

**图表来源**
- [apps/web-antd/src/api/crm/contact/index.ts:53-141](file://apps/web-antd/src/api/crm/contact/index.ts#L53-L141)

**章节来源**
- [apps/web-antd/src/api/crm/contact/index.ts:1-141](file://apps/web-antd/src/api/crm/contact/index.ts#L1-L141)

### 跟进记录 API
- 功能范围：跟进记录 CRUD、关联商机/联系人、图片/附件、下次联系时间
- 主要接口
  - 分页查询、新增、删除
- 数据模型要点
  - 跟进类型、内容、图片/附件URL、关联商机/联系人ID列表

```mermaid
classDiagram
class 跟进记录 {
+id : number
+bizType : number
+bizId : number
+type : number
+content : string
+picUrls : string[]
+fileUrls : string[]
+nextTime : Date
+businessIds : number[]
+contactIds : number[]
}
```

**图表来源**
- [apps/web-antd/src/api/crm/followup/index.ts:5-35](file://apps/web-antd/src/api/crm/followup/index.ts#L5-L35)

**章节来源**
- [apps/web-antd/src/api/crm/followup/index.ts:1-54](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L54)

### 产品管理 API
- 功能范围：产品 CRUD、导出、精简列表
- 主要接口
  - 列表/详情/新增/修改/删除、导出、精简列表
- 数据模型要点
  - 产品名称/编号/单位/价格/状态/分类/描述/负责人

```mermaid
flowchart TD
P1["查询产品列表"] --> P2["查询产品详情"]
P2 --> P3["新增产品"]
P2 --> P4["修改产品"]
P2 --> P5["删除产品"]
P2 --> P6["导出产品"]
P2 --> P7["获取精简列表"]
```

**图表来源**
- [apps/web-antd/src/api/crm/product/index.ts:21-58](file://apps/web-antd/src/api/crm/product/index.ts#L21-L58)

**章节来源**
- [apps/web-antd/src/api/crm/product/index.ts:1-58](file://apps/web-antd/src/api/crm/product/index.ts#L1-L58)

### 回款管理 API
- 功能范围：回款 CRUD、审批流、导出、待审统计
- 主要接口
  - 列表/详情/新增/修改/删除、导出
  - 基于客户分页、提交审核、待审数量统计
- 数据模型要点
  - 回款期次/编号、合同关联、回款时间/方式/金额、负责人、备注

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "回款 API"
participant S as "后端服务"
FE->>API : POST "/crm/receivable/create"<br/>提交回款
API->>S : 创建回款
S-->>API : 返回回款ID
API-->>FE : 回款对象
FE->>API : PUT "/crm/receivable/submit?id={id}"<br/>提交审核
API->>S : 提交审批
S-->>API : 审核状态
API-->>FE : 成功/失败
```

**图表来源**
- [apps/web-antd/src/api/crm/receivable/index.ts:62-90](file://apps/web-antd/src/api/crm/receivable/index.ts#L62-L90)

**章节来源**
- [apps/web-antd/src/api/crm/receivable/index.ts:1-91](file://apps/web-antd/src/api/crm/receivable/index.ts#L1-L91)

### 统计分析 API
- 排行榜
  - 合同金额/数量、回款金额、产品销量、新增客户/联系人、跟进次数/客户数
- 客户分析
  - 客户总量（按日期/用户）、跟进次数（按日期/用户/类型）、合同摘要
  - 客户公海（按日期/用户）、成交周期（按日期/用户/地区/产品）
- 使用方式
  - 通过 activeTabName 选择具体统计维度，传入时间区间、部门/用户筛选条件

```mermaid
flowchart TD
S1["选择统计维度"] --> S2{"维度类型"}
S2 --> |合同/回款/产品/客户/联系人/跟进| S3["调用对应排行榜接口"]
S2 --> |客户总量/跟进/公海/成交周期| S4["调用客户分析接口"]
S3 --> S5["返回排行榜数据"]
S4 --> S6["返回分析图表数据"]
```

**图表来源**
- [apps/web-antd/src/api/crm/statistics/rank.ts:14-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L14-L109)
- [apps/web-antd/src/api/crm/statistics/customer.ts:105-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L105-L278)

**章节来源**
- [apps/web-antd/src/api/crm/statistics/rank.ts:1-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L1-L109)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

### 权限与数据转移 API
- 权限管理
  - 查询团队成员、新增/修改/删除团队成员、退出团队
- 数据转移
  - 支持客户/联系人/商机/合同等模块的数据负责人转移与多模块联动转移

```mermaid
sequenceDiagram
participant FE as "前端应用"
participant API as "权限 API"
participant S as "后端服务"
FE->>API : GET "/crm/permission/list"<br/>查询团队成员
API->>S : 查询权限列表
S-->>API : 返回成员列表
API-->>FE : 成员列表
FE->>API : PUT "/crm/permission/create"<br/>新增团队成员
API->>S : 创建权限
S-->>API : 返回成功
API-->>FE : 成功/失败
```

**图表来源**
- [apps/web-antd/src/api/crm/permission/index.ts:57-85](file://apps/web-antd/src/api/crm/permission/index.ts#L57-L85)

**章节来源**
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

## 依赖分析
- 模块内聚性
  - 每个功能域独立封装请求方法与数据模型，内聚度高、职责清晰
- 模块耦合性
  - 权限模块被客户/联系人/商机/合同等模块复用，形成跨模块依赖
  - 统计模块依赖各业务模块的数据结构进行聚合
- 外部依赖
  - 统一请求客户端封装网络细节，避免重复实现

```mermaid
graph LR
P["权限模块"] --> CUS["客户模块"]
P --> CON["联系人模块"]
P --> BUS["商机模块"]
P --> CONC["合同模块"]
STAT["统计模块"] --> CUS
STAT --> BUS
STAT --> CONC
STAT --> PROD["产品模块"]
STAT --> REC["回款模块"]
```

**图表来源**
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

**章节来源**
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

## 性能考虑
- 分页查询：优先使用分页接口，避免一次性加载大量数据
- 批量操作：对导入/导出/转移等大体量操作，建议后端异步处理并提供进度查询
- 图片/附件：尽量压缩或延迟加载，避免阻塞首屏渲染
- 缓存策略：对精简列表（如客户/联系人/产品）可做本地缓存，减少重复请求
- 并发控制：对高频统计接口，建议合并请求或设置防抖

## 故障排查指南
- 常见问题
  - 无权限访问：检查权限列表与转移是否正确配置
  - 数据不一致：确认跨模块转移是否同步更新关联数据
  - 导入失败：核对模板格式与必填字段，关注后端校验提示
  - 统计异常：确认时间区间、部门/用户筛选参数是否正确
- 排查步骤
  - 查看网络面板，定位失败请求与错误码
  - 核对请求体与响应体结构，确保与数据模型一致
  - 对照权限模块与业务模块的接口文档，确认调用顺序

**章节来源**
- [apps/web-antd/src/api/crm/permission/index.ts:57-85](file://apps/web-antd/src/api/crm/permission/index.ts#L57-L85)
- [apps/web-antd/src/api/crm/statistics/rank.ts:14-109](file://apps/web-antd/src/api/crm/statistics/rank.ts#L14-L109)

## 结论
本 CRM API 文档覆盖了客户、商机、合同、联系人、跟进、产品、回款及统计分析等核心能力，提供了统一的请求封装、明确的数据模型与权限/转移机制。建议在实际集成中遵循分页与批量处理原则，结合权限模块实现安全可控的团队协作。

## 附录
- 路由集成参考
  - CRM 模块路由集中于路由模块文件，便于前端导航与权限控制

**章节来源**
- [apps/web-antd/src/router/routes/modules/crm.ts:20-83](file://apps/web-antd/src/router/routes/modules/crm.ts#L20-L83)