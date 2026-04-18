# 跟进记录 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/crm/followup/index.ts](file://apps/web-antd/src/api/crm/followup/index.ts)
- [apps/web-ele/src/api/crm/followup/index.ts](file://apps/web-ele/src/api/crm/followup/index.ts)
- [apps/web-antd/src/views/crm/followup/data.ts](file://apps/web-antd/src/views/crm/followup/data.ts)
- [apps/web-antd/src/api/crm/statistics/customer.ts](file://apps/web-antd/src/api/crm/statistics/customer.ts)
- [apps/web-ele/src/api/crm/statistics/customer.ts](file://apps/web-ele/src/api/crm/statistics/customer.ts)
- [apps/web-antd/src/api/crm/permission/index.ts](file://apps/web-antd/src/api/crm/permission/index.ts)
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
本文件为“跟进记录”模块的 API 文档，覆盖以下能力范围：
- 跟进记录的创建、查询、删除等基础操作接口
- 跟进方式、跟进内容、跟进结果、下次联系时间等字段规范
- 跟进提醒、跟进统计、跟进分析等高级能力的接口说明
- 跟进模板、跟进计划、跟进报告等高级功能的集成指引

说明：当前仓库中已实现的基础接口与统计分析接口如下所示；若需扩展“编辑”接口或“跟进模板/计划/报告”高级功能，请在后端服务完善后再行对接。

## 项目结构
围绕 CRM 跟进记录模块，前端侧主要涉及以下文件：
- API 层：提供跟进记录的分页查询、新增、删除等接口封装
- 视图层：提供跟进记录的表单、表格列、详情字段等 UI 配置
- 统计层：提供客户跟进次数、跟进方式等统计分析接口
- 权限层：提供业务类型枚举，用于区分跟进记录所属业务对象（如客户、线索等）

```mermaid
graph TB
subgraph "前端"
A["apps/web-antd/src/api/crm/followup/index.ts"]
B["apps/web-ele/src/api/crm/followup/index.ts"]
C["apps/web-antd/src/views/crm/followup/data.ts"]
D["apps/web-antd/src/api/crm/statistics/customer.ts"]
E["apps/web-ele/src/api/crm/statistics/customer.ts"]
F["apps/web-antd/src/api/crm/permission/index.ts"]
end
subgraph "后端服务"
S1["/crm/follow-up-record/page"]
S2["/crm/follow-up-record/create"]
S3["/crm/follow-up-record/delete"]
S4["/crm/statistics-customer/*"]
end
A --> S1
A --> S2
A --> S3
B --> S1
B --> S2
B --> S3
C --> A
C --> F
D --> S4
E --> S4
```

图表来源
- [apps/web-antd/src/api/crm/followup/index.ts:1-53](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L53)
- [apps/web-ele/src/api/crm/followup/index.ts:1-53](file://apps/web-ele/src/api/crm/followup/index.ts#L1-L53)
- [apps/web-antd/src/views/crm/followup/data.ts:1-195](file://apps/web-antd/src/views/crm/followup/data.ts#L1-L195)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-ele/src/api/crm/statistics/customer.ts:1-278](file://apps/web-ele/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

章节来源
- [apps/web-antd/src/api/crm/followup/index.ts:1-53](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L53)
- [apps/web-ele/src/api/crm/followup/index.ts:1-53](file://apps/web-ele/src/api/crm/followup/index.ts#L1-L53)
- [apps/web-antd/src/views/crm/followup/data.ts:1-195](file://apps/web-antd/src/views/crm/followup/data.ts#L1-L195)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-ele/src/api/crm/statistics/customer.ts:1-278](file://apps/web-ele/src/api/crm/statistics/customer.ts#L1-L278)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)

## 核心组件
- 跟进记录模型与接口
  - 跟进记录实体包含：编号、业务类型、业务编号、跟进类型、跟进内容、图片、附件、下次联系时间、关联商机、关联联系人、创建人、创建人名称等字段
  - 分页查询、新增、删除等接口已实现
- 表单与表格配置
  - 表单字段涵盖：跟进类型、下次联系时间、跟进内容、图片、附件、关联联系人、关联商机
  - 表格列涵盖：创建时间、跟进人、跟进类型、跟进内容、下次联系时间、关联联系人、关联商机、操作
- 统计与分析
  - 提供按日期、按用户的客户跟进次数统计，以及跟进方式统计等接口
- 权限与业务类型
  - 提供业务类型枚举，用于区分跟进记录所属业务对象（如客户、线索、联系人、商机、合同等）

章节来源
- [apps/web-antd/src/api/crm/followup/index.ts:5-35](file://apps/web-antd/src/api/crm/followup/index.ts#L5-L35)
- [apps/web-antd/src/views/crm/followup/data.ts:15-116](file://apps/web-antd/src/views/crm/followup/data.ts#L15-L116)
- [apps/web-antd/src/views/crm/followup/data.ts:118-161](file://apps/web-antd/src/views/crm/followup/data.ts#L118-L161)
- [apps/web-antd/src/api/crm/statistics/customer.ts:29-47](file://apps/web-antd/src/api/crm/statistics/customer.ts#L29-L47)
- [apps/web-antd/src/api/crm/permission/index.ts:37-46](file://apps/web-antd/src/api/crm/permission/index.ts#L37-L46)

## 架构总览
前端通过统一的请求客户端调用后端接口，完成跟进记录的增删改查与统计分析。UI 层根据业务类型动态加载关联联系人与商机，并通过字典渲染跟进类型。

```mermaid
sequenceDiagram
participant UI as "前端界面"
participant API as "跟进记录API"
participant STAT as "统计分析API"
participant PERM as "权限/业务类型API"
UI->>PERM : 获取业务类型枚举
UI->>API : 查询跟进记录分页
API-->>UI : 返回分页数据
UI->>API : 新增跟进记录
API-->>UI : 返回新增结果
UI->>API : 删除跟进记录
API-->>UI : 返回删除结果
UI->>STAT : 获取跟进统计/分析
STAT-->>UI : 返回统计/分析数据
```

图表来源
- [apps/web-antd/src/api/crm/followup/index.ts:37-53](file://apps/web-antd/src/api/crm/followup/index.ts#L37-L53)
- [apps/web-antd/src/api/crm/statistics/customer.ts:187-212](file://apps/web-antd/src/api/crm/statistics/customer.ts#L187-L212)
- [apps/web-antd/src/api/crm/permission/index.ts:37-46](file://apps/web-antd/src/api/crm/permission/index.ts#L37-L46)

## 详细组件分析

### 接口定义与字段规范
- 跟进记录实体字段
  - 编号、业务类型、业务编号、跟进类型、跟进内容、图片、附件、下次联系时间、关联商机编号数组、关联商机、关联联系人编号数组、关联联系人、创建人、创建人名称
- 分页查询
  - 请求方法：GET
  - 路径：/crm/follow-up-record/page
  - 参数：分页参数（由 PageParam 提供）
  - 响应：分页结果（由 PageResult 包裹跟进记录列表）
- 新增跟进记录
  - 请求方法：POST
  - 路径：/crm/follow-up-record/create
  - 请求体：跟进记录实体
  - 响应：新增结果
- 删除跟进记录
  - 请求方法：DELETE
  - 路径：/crm/follow-up-record/delete
  - 查询参数：id
  - 响应：删除结果

章节来源
- [apps/web-antd/src/api/crm/followup/index.ts:5-35](file://apps/web-antd/src/api/crm/followup/index.ts#L5-L35)
- [apps/web-antd/src/api/crm/followup/index.ts:37-53](file://apps/web-antd/src/api/crm/followup/index.ts#L37-L53)

### 表单与表格配置
- 表单字段
  - 跟进类型：下拉选择（字典项 CRM_FOLLOW_UP_TYPE）
  - 下次联系时间：日期时间选择器
  - 跟进内容：多行文本
  - 图片：图片上传
  - 附件：文件上传
  - 关联联系人：远程获取客户下的联系人列表
  - 关联商机：远程获取客户下的商机列表
- 表格列
  - 创建时间、跟进人、跟进类型、跟进内容、下次联系时间
  - 关联联系人、关联商机（按业务类型显示）
  - 操作列（含删除等）

章节来源
- [apps/web-antd/src/views/crm/followup/data.ts:15-116](file://apps/web-antd/src/views/crm/followup/data.ts#L15-L116)
- [apps/web-antd/src/views/crm/followup/data.ts:118-161](file://apps/web-antd/src/views/crm/followup/data.ts#L118-L161)

### 统计与分析接口
- 按日期统计客户跟进次数
  - 路径：/crm/statistics-customer/get-follow-up-summary-by-date
  - 请求参数：时间范围、间隔、部门/用户筛选等
  - 响应：按日期聚合的跟进记录数、跟进客户数
- 按用户统计客户跟进次数
  - 路径：/crm/statistics-customer/get-follow-up-summary-by-user
  - 请求参数：同上
  - 响应：按用户聚合的跟进记录数、跟进客户数
- 跟进方式统计
  - 路径：/crm/statistics-customer/get-follow-up-summary-by-type
  - 请求参数：同上
  - 响应：按跟进方式的记录数

章节来源
- [apps/web-antd/src/api/crm/statistics/customer.ts:187-212](file://apps/web-antd/src/api/crm/statistics/customer.ts#L187-L212)
- [apps/web-ele/src/api/crm/statistics/customer.ts:187-212](file://apps/web-ele/src/api/crm/statistics/customer.ts#L187-L212)

### 权限与业务类型
- 业务类型枚举
  - CRM_CLUE、CRM_CUSTOMER、CRM_CONTACT、CRM_BUSINESS、CRM_CONTRACT、CRM_PRODUCT、CRM_RECEIVABLE、CRM_RECEIVABLE_PLAN
- 用途
  - 用于区分跟进记录所属业务对象，控制 UI 中关联联系人/商机的展示与加载

章节来源
- [apps/web-antd/src/api/crm/permission/index.ts:37-46](file://apps/web-antd/src/api/crm/permission/index.ts#L37-L46)

### API 调用流程（序列图）
```mermaid
sequenceDiagram
participant 客户端 as "客户端"
participant 跟进API as "跟进记录API"
participant 统计API as "统计分析API"
participant 权限API as "权限/业务类型API"
客户端->>权限API : 获取业务类型枚举
客户端->>跟进API : GET /crm/follow-up-record/page
进度API-->>客户端 : 返回分页数据
客户端->>跟进API : POST /crm/follow-up-record/create
进度API-->>客户端 : 返回新增结果
客户端->>跟进API : DELETE /crm/follow-up-record/delete?id=...
进度API-->>客户端 : 返回删除结果
客户端->>统计API : GET /crm/statistics-customer/get-follow-up-summary-by-date
统计API-->>客户端 : 返回统计结果
```

图表来源
- [apps/web-antd/src/api/crm/followup/index.ts:37-53](file://apps/web-antd/src/api/crm/followup/index.ts#L37-L53)
- [apps/web-antd/src/api/crm/statistics/customer.ts:187-194](file://apps/web-antd/src/api/crm/statistics/customer.ts#L187-L194)
- [apps/web-antd/src/api/crm/permission/index.ts:37-46](file://apps/web-antd/src/api/crm/permission/index.ts#L37-L46)

## 依赖关系分析
- 跟进记录 API 依赖统一请求客户端
- 表单与表格配置依赖权限/业务类型枚举，以决定 UI 行为
- 统计分析 API 与跟进记录 API 解耦，通过公共参数进行数据联动

```mermaid
graph LR
UI["视图层配置<br/>apps/web-antd/src/views/crm/followup/data.ts"] --> API["跟进记录API<br/>apps/web-antd/src/api/crm/followup/index.ts"]
UI --> PERM["权限/业务类型API<br/>apps/web-antd/src/api/crm/permission/index.ts"]
STAT["统计分析API<br/>apps/web-antd/src/api/crm/statistics/customer.ts"] --> API
API --> S1["后端接口<br/>/crm/follow-up-record/*"]
STAT --> S2["后端接口<br/>/crm/statistics-customer/*"]
```

图表来源
- [apps/web-antd/src/views/crm/followup/data.ts:1-195](file://apps/web-antd/src/views/crm/followup/data.ts#L1-L195)
- [apps/web-antd/src/api/crm/followup/index.ts:1-53](file://apps/web-antd/src/api/crm/followup/index.ts#L1-L53)
- [apps/web-antd/src/api/crm/permission/index.ts:1-86](file://apps/web-antd/src/api/crm/permission/index.ts#L1-L86)
- [apps/web-antd/src/api/crm/statistics/customer.ts:1-278](file://apps/web-antd/src/api/crm/statistics/customer.ts#L1-L278)

## 性能考量
- 分页查询建议设置合理的分页大小，避免一次性返回过多数据
- 图片与附件上传建议限制文件数量与大小，提升上传与渲染性能
- 统计分析接口建议结合时间范围与用户维度进行筛选，减少数据量
- 表单中的关联联系人/商机采用远程加载，避免一次性拉取全量数据

## 故障排查指南
- 接口 404 或跨域问题
  - 检查后端服务是否正确暴露 /crm/follow-up-record/* 与 /crm/statistics-customer/* 路由
- 字典值不显示
  - 检查 CRM_FOLLOW_UP_TYPE 字典是否正确注册与加载
- 关联数据为空
  - 检查业务类型与业务编号是否正确传入，确认权限/业务类型枚举一致
- 统计结果异常
  - 检查时间范围、用户筛选参数是否符合后端要求

## 结论
本文件梳理了 CRM 跟进记录模块的现有 API 与 UI 配置，明确了基础增删改查与统计分析能力。若需扩展“编辑”接口或“跟进模板/计划/报告”等高级功能，可在后端完善相应接口后，前端按现有模式进行集成。

## 附录

### 字段对照表
- 跟进记录字段
  - 编号：唯一标识
  - 业务类型：业务对象类型（如客户、线索等）
  - 业务编号：业务对象编号
  - 跟进类型：字典项 CRM_FOLLOW_UP_TYPE
  - 跟进内容：文本描述
  - 图片：图片 URL 数组
  - 附件：文件 URL 数组
  - 下次联系时间：时间戳
  - 关联商机编号数组：商机编号集合
  - 关联联系人编号数组：联系人编号集合
  - 创建人：创建人标识
  - 创建人名称：创建人姓名

章节来源
- [apps/web-antd/src/api/crm/followup/index.ts:5-35](file://apps/web-antd/src/api/crm/followup/index.ts#L5-L35)