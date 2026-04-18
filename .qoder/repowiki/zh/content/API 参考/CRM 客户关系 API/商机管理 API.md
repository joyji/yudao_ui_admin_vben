# 商机管理 API

<cite>
**本文引用的文件**
- [apps/web-ele/src/api/crm/business/index.ts](file://apps/web-ele/src/api/crm/business/index.ts)
- [apps/web-ele/src/views/crm/business/index.vue](file://apps/web-ele/src/views/crm/business/index.vue)
- [apps/web-ele/src/views/crm/business/detail/index.vue](file://apps/web-ele/src/views/crm/business/detail/index.vue)
- [apps/web-ele/src/views/crm/business/modules/form.vue](file://apps/web-ele/src/views/crm/business/modules/form.vue)
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue)
- [apps/web-ele/src/views/crm/business/detail/modules/info.vue](file://apps/web-ele/src/views/crm/business/detail/modules/info.vue)
- [apps/web-ele/src/views/crm/business/detail/data.ts](file://apps/web-ele/src/views/crm/business/detail/data.ts)
- [apps/web-ele/src/api/crm/business/status/index.ts](file://apps/web-ele/src/api/crm/business/status/index.ts)
- [apps/web-ele/src/api/crm/statistics/funnel.ts](file://apps/web-ele/src/api/crm/statistics/funnel.ts)
- [apps/web-ele/src/views/crm/statistics/funnel/index.vue](file://apps/web-ele/src/views/crm/statistics/funnel/index.vue)
- [apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts](file://apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“商机管理”模块的 API 文档，覆盖商机全生命周期管理能力，包括：
- 基础信息：商机名称、客户、负责人、备注、创建/更新时间等
- 商机阶段与状态：阶段列表、状态更新、结束状态标记
- 金额与折扣：产品明细、产品小计、整单折扣、最终金额
- 时间维度：最近联系时间、下次联系时间、预计成交时间
- 权限与协作：商机转移、团队成员、操作日志
- 高级分析：销售漏斗统计、商机按日期汇总、转化率分析

本 API 以 Element Plus 前端工程中的业务视图与 API 封装为基础，统一通过请求客户端发起 HTTP 请求。

## 项目结构
围绕“商机管理”的前端结构主要由以下部分组成：
- API 层：封装了商机 CRUD、状态更新、导出、转移等接口
- 视图层：列表页、详情页、编辑表单、状态变更弹窗、信息展示卡片
- 统计分析：销售漏斗图表与数据聚合

```mermaid
graph TB
subgraph "前端应用"
A["商机列表页<br/>index.vue"]
B["商机详情页<br/>detail/index.vue"]
C["商机编辑表单<br/>modules/form.vue"]
D["状态变更弹窗<br/>detail/modules/status-form.vue"]
E["信息展示卡片<br/>detail/modules/info.vue"]
F["商机状态 API<br/>api/crm/business/status/index.ts"]
G["商机统计 API<br/>api/crm/statistics/funnel.ts"]
H["统计图表页<br/>views/crm/statistics/funnel/index.vue"]
end
subgraph "API 封装"
I["商机 API<br/>api/crm/business/index.ts"]
end
A --> I
B --> I
C --> I
D --> I
E --> B
F --> D
G --> H
```

**图表来源**
- [apps/web-ele/src/views/crm/business/index.vue:125-209](file://apps/web-ele/src/views/crm/business/index.vue#L125-L209)
- [apps/web-ele/src/views/crm/business/detail/index.vue:107-192](file://apps/web-ele/src/views/crm/business/detail/index.vue#L107-L192)
- [apps/web-ele/src/views/crm/business/modules/form.vue:107-122](file://apps/web-ele/src/views/crm/business/modules/form.vue#L107-L122)
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:81-86](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L81-L86)
- [apps/web-ele/src/views/crm/business/detail/modules/info.vue:30-37](file://apps/web-ele/src/views/crm/business/detail/modules/info.vue#L30-L37)
- [apps/web-ele/src/api/crm/business/status/index.ts:70-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L95)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
- [apps/web-ele/src/views/crm/statistics/funnel/index.vue:1-34](file://apps/web-ele/src/views/crm/statistics/funnel/index.vue#L1-L34)

**章节来源**
- [apps/web-ele/src/views/crm/business/index.vue:125-209](file://apps/web-ele/src/views/crm/business/index.vue#L125-L209)
- [apps/web-ele/src/views/crm/business/detail/index.vue:107-192](file://apps/web-ele/src/views/crm/business/detail/index.vue#L107-L192)

## 核心组件
- 商机 API 封装：提供分页查询、详情查询、新增、修改、状态更新、删除、导出、联系人/客户关联查询、商机转移等方法
- 商机状态 API：提供状态类型与阶段列表查询
- 商机统计 API：提供销售漏斗、按日期汇总、转化率分析等数据聚合
- 视图组件：列表页、详情页、编辑表单、状态变更弹窗、信息卡片、统计图表页

**章节来源**
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)
- [apps/web-ele/src/api/crm/business/status/index.ts:70-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L95)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)

## 架构总览
前端通过统一的请求客户端调用后端接口，视图组件根据业务需要组合使用 API 方法，并在状态变更、编辑、导出等场景中进行数据联动。

```mermaid
sequenceDiagram
participant U as "用户"
participant L as "商机列表页<br/>index.vue"
participant D as "商机详情页<br/>detail/index.vue"
participant F as "编辑表单<br/>modules/form.vue"
participant S as "状态变更弹窗<br/>status-form.vue"
participant A as "商机 API<br/>business/index.ts"
U->>L : 打开列表页
L->>A : 查询商机分页数据
A-->>L : 返回分页结果
U->>L : 点击“查看详情”
L->>D : 跳转详情页
D->>A : 获取商机详情
A-->>D : 返回详情数据
U->>D : 点击“编辑”
D->>F : 打开编辑弹窗
F->>A : 新增/更新商机
A-->>F : 返回成功
U->>D : 点击“变更商机状态”
D->>S : 打开状态变更弹窗
S->>A : 更新商机状态
A-->>S : 返回成功
```

**图表来源**
- [apps/web-ele/src/views/crm/business/index.vue:93-122](file://apps/web-ele/src/views/crm/business/index.vue#L93-L122)
- [apps/web-ele/src/views/crm/business/detail/index.vue:63-104](file://apps/web-ele/src/views/crm/business/detail/index.vue#L63-L104)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)

## 详细组件分析

### 商机 API 接口定义
- 查询商机分页列表
- 基于客户查询商机分页列表
- 查询商机详情
- 获取精简商机列表
- 新增商机
- 修改商机
- 修改商机状态
- 删除商机
- 导出商机 Excel
- 基于联系人查询商机分页列表
- 商机转移

```mermaid
classDiagram
class 商机API {
+查询商机分页列表(params)
+基于客户查询商机分页列表(params)
+查询商机详情(id)
+获取精简商机列表()
+新增商机(data)
+修改商机(data)
+修改商机状态(req)
+删除商机(id)
+导出商机Excel(params)
+基于联系人查询商机分页列表(params)
+商机转移(req)
}
```

**图表来源**
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)

**章节来源**
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)

### 商机状态 API 接口定义
- 查询商机状态详情
- 删除商机状态
- 获取商机状态类型列表
- 获取商机阶段列表（按状态类型）

```mermaid
classDiagram
class 商机状态API {
+查询商机状态详情(id)
+删除商机状态(id)
+获取商机状态类型列表()
+获取商机阶段列表(typeId)
}
```

**图表来源**
- [apps/web-ele/src/api/crm/business/status/index.ts:70-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L95)

**章节来源**
- [apps/web-ele/src/api/crm/business/status/index.ts:70-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L95)

### 商机统计 API 接口定义
- 数据聚合入口：根据当前标签页选择不同统计维度
- 销售漏斗：按结束状态汇总客户、商机、赢单数量
- 商机按日期汇总：按日期统计创建数与金额
- 转化率分析：按日期统计商机数与赢单数

```mermaid
classDiagram
class 商机统计API {
+数据聚合入口(activeTabName, params)
+销售漏斗汇总(params)
+按日期汇总(params)
+转化率分析(params)
}
```

**图表来源**
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)

**章节来源**
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)

### 商机状态变更流程
状态变更支持两种模式：
- 进入下一阶段：传入阶段 ID（statusId）
- 直接结束：传入结束状态 ID（endStatus），并标记为结束

```mermaid
flowchart TD
Start(["打开状态变更弹窗"]) --> Load["加载商机数据"]
Load --> Validate{"校验表单"}
Validate --> |不通过| End["关闭弹窗"]
Validate --> |通过| Decide{"选择状态类型"}
Decide --> |进入下一阶段| Call1["调用更新状态接口<br/>传入 statusId"]
Decide --> |直接结束| Call2["调用更新状态接口<br/>传入 endStatus"]
Call1 --> Success["提示成功并刷新详情"]
Call2 --> Success
Success --> End
```

**图表来源**
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)
- [apps/web-ele/src/api/crm/business/index.ts:100-105](file://apps/web-ele/src/api/crm/business/index.ts#L100-L105)

**章节来源**
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)

### 商机编辑与金额计算
编辑表单支持产品明细维护，自动计算产品小计、折扣金额与最终金额，并在提交时写回表单值。

```mermaid
sequenceDiagram
participant U as "用户"
participant M as "编辑表单<br/>modules/form.vue"
participant P as "产品编辑表格"
participant A as "商机 API"
U->>M : 打开编辑弹窗
M->>A : 加载商机详情
A-->>M : 返回详情数据
U->>P : 编辑产品明细
P-->>M : 触发更新事件
M->>M : 计算产品小计/折扣/最终金额
U->>M : 点击确认
M->>A : 新增/更新商机
A-->>M : 返回成功
```

**图表来源**
- [apps/web-ele/src/views/crm/business/modules/form.vue:31-50](file://apps/web-ele/src/views/crm/business/modules/form.vue#L31-L50)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)
- [apps/web-ele/src/api/crm/business/index.ts:90-105](file://apps/web-ele/src/api/crm/business/index.ts#L90-L105)

**章节来源**
- [apps/web-ele/src/views/crm/business/modules/form.vue:31-50](file://apps/web-ele/src/views/crm/business/modules/form.vue#L31-L50)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)

### 商机详情页与信息卡片
详情页包含基础信息与系统信息卡片，支持跟进记录、联系人、产品、合同、操作日志、团队成员等标签页。

```mermaid
graph LR
D["详情页<br/>detail/index.vue"] --> I["信息卡片<br/>detail/modules/info.vue"]
D --> F["跟进记录"]
D --> C["联系人"]
D --> P["产品"]
D --> H["合同"]
D --> L["操作日志"]
D --> T["团队成员"]
```

**图表来源**
- [apps/web-ele/src/views/crm/business/detail/index.vue:147-189](file://apps/web-ele/src/views/crm/business/detail/index.vue#L147-L189)
- [apps/web-ele/src/views/crm/business/detail/modules/info.vue:30-37](file://apps/web-ele/src/views/crm/business/detail/modules/info.vue#L30-L37)

**章节来源**
- [apps/web-ele/src/views/crm/business/detail/index.vue:147-189](file://apps/web-ele/src/views/crm/business/detail/index.vue#L147-L189)
- [apps/web-ele/src/views/crm/business/detail/modules/info.vue:30-37](file://apps/web-ele/src/views/crm/business/detail/modules/info.vue#L30-L37)

### 销售漏斗统计集成
统计页根据当前标签页动态选择数据源，渲染销售漏斗图表，并提供工具栏与图例配置。

```mermaid
sequenceDiagram
participant U as "用户"
participant S as "统计页<br/>views/crm/statistics/funnel/index.vue"
participant A as "统计 API<br/>api/crm/statistics/funnel.ts"
participant C as "图表选项<br/>chartOptions.ts"
U->>S : 切换标签页
S->>A : 调用数据聚合函数
A-->>S : 返回统计结果
S->>C : 生成图表配置
C-->>S : 返回配置并渲染
```

**图表来源**
- [apps/web-ele/src/views/crm/statistics/funnel/index.vue:1-34](file://apps/web-ele/src/views/crm/statistics/funnel/index.vue#L1-L34)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
- [apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts:205-258](file://apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts#L205-L258)

**章节来源**
- [apps/web-ele/src/views/crm/statistics/funnel/index.vue:1-34](file://apps/web-ele/src/views/crm/statistics/funnel/index.vue#L1-L34)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
- [apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts:205-258](file://apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts#L205-L258)

## 依赖关系分析
- 列表页依赖商机 API 进行分页查询与导出
- 详情页依赖商机 API 获取详情与操作日志
- 编辑表单依赖商机 API 进行新增/更新
- 状态变更弹窗依赖商机 API 进行状态更新
- 统计页依赖统计 API 进行数据聚合与图表渲染

```mermaid
graph TB
L["列表页 index.vue"] --> BA["商机 API business/index.ts"]
D["详情页 detail/index.vue"] --> BA
F["编辑表单 modules/form.vue"] --> BA
SF["状态变更弹窗 status-form.vue"] --> BA
ST["统计页 funnel/index.vue"] --> SA["统计 API funnel.ts"]
SA --> CO["图表选项 chartOptions.ts"]
```

**图表来源**
- [apps/web-ele/src/views/crm/business/index.vue:93-122](file://apps/web-ele/src/views/crm/business/index.vue#L93-L122)
- [apps/web-ele/src/views/crm/business/detail/index.vue:63-104](file://apps/web-ele/src/views/crm/business/detail/index.vue#L63-L104)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
- [apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts:205-258](file://apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts#L205-L258)

**章节来源**
- [apps/web-ele/src/views/crm/business/index.vue:93-122](file://apps/web-ele/src/views/crm/business/index.vue#L93-L122)
- [apps/web-ele/src/views/crm/business/detail/index.vue:63-104](file://apps/web-ele/src/views/crm/business/detail/index.vue#L63-L104)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
- [apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts:205-258](file://apps/web-ele/src/views/crm/statistics/funnel/chartOptions.ts#L205-L258)

## 性能考虑
- 列表分页查询：建议合理设置分页大小，避免一次性加载过多数据
- 图表渲染：统计页采用 ECharts 渲染，建议在数据量较大时启用懒加载与节流
- 表单联动：产品明细计算在前端完成，建议减少不必要的重渲染，使用响应式优化
- 导出功能：导出为 Excel 时注意服务端分批处理与前端下载进度提示

## 故障排除指南
- 状态变更失败：检查状态参数是否正确传入（阶段 ID 或结束状态 ID），并确认用户权限
- 编辑保存失败：检查表单校验是否通过，确认产品明细与金额计算逻辑
- 列表无数据：确认分页参数与筛选条件，检查网络请求是否成功
- 统计图表空白：确认统计数据返回格式与图表配置一致

**章节来源**
- [apps/web-ele/src/views/crm/business/detail/modules/status-form.vue:33-78](file://apps/web-ele/src/views/crm/business/detail/modules/status-form.vue#L33-L78)
- [apps/web-ele/src/views/crm/business/modules/form.vue:65-104](file://apps/web-ele/src/views/crm/business/modules/form.vue#L65-L104)
- [apps/web-ele/src/views/crm/business/index.vue:93-122](file://apps/web-ele/src/views/crm/business/index.vue#L93-L122)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)

## 结论
本文档梳理了商机管理模块的 API 使用方式与关键流程，涵盖商机全生命周期管理与高级分析能力。通过统一的 API 封装与视图组件配合，可高效实现商机的创建、跟踪、转化与关闭，并支持销售漏斗等可视化分析。

## 附录

### API 一览（按功能分类）
- 商机基础操作
  - 查询商机分页列表：[getBusinessPage:60-66](file://apps/web-ele/src/api/crm/business/index.ts#L60-L66)
  - 基于客户查询商机分页列表：[getBusinessPageByCustomer:68-74](file://apps/web-ele/src/api/crm/business/index.ts#L68-L74)
  - 查询商机详情：[getBusiness:76-81](file://apps/web-ele/src/api/crm/business/index.ts#L76-L81)
  - 获取精简商机列表：[getSimpleBusinessList:83-88](file://apps/web-ele/src/api/crm/business/index.ts#L83-L88)
  - 新增商机：[createBusiness:90-93](file://apps/web-ele/src/api/crm/business/index.ts#L90-L93)
  - 修改商机：[updateBusiness:95-98](file://apps/web-ele/src/api/crm/business/index.ts#L95-L98)
  - 删除商机：[deleteBusiness:107-110](file://apps/web-ele/src/api/crm/business/index.ts#L107-L110)
  - 导出商机 Excel：[exportBusiness:112-115](file://apps/web-ele/src/api/crm/business/index.ts#L112-L115)
  - 基于联系人查询商机分页列表：[getBusinessPageByContact:117-123](file://apps/web-ele/src/api/crm/business/index.ts#L117-L123)
  - 商机转移：[transferBusiness:125-129](file://apps/web-ele/src/api/crm/business/index.ts#L125-L129)

- 商机状态与阶段
  - 查询商机状态详情：[getBusinessStatus:70-75](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L75)
  - 删除商机状态：[deleteBusinessStatus:77-80](file://apps/web-ele/src/api/crm/business/status/index.ts#L77-L80)
  - 获取商机状态类型列表：[getBusinessStatusTypeSimpleList:82-87](file://apps/web-ele/src/api/crm/business/status/index.ts#L82-L87)
  - 获取商机阶段列表：[getBusinessStatusSimpleList:89-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L89-L95)

- 商机统计与分析
  - 数据聚合入口：[getDatas:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)
  - 销售漏斗汇总：[getBusinessSummaryByEndStatus](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L37)
  - 按日期汇总：[getBusinessPageByDate](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L31)
  - 转化率分析：[getBusinessInversionRateSummaryByDate](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L33)

**章节来源**
- [apps/web-ele/src/api/crm/business/index.ts:60-129](file://apps/web-ele/src/api/crm/business/index.ts#L60-L129)
- [apps/web-ele/src/api/crm/business/status/index.ts:70-95](file://apps/web-ele/src/api/crm/business/status/index.ts#L70-L95)
- [apps/web-ele/src/api/crm/statistics/funnel.ts:28-43](file://apps/web-ele/src/api/crm/statistics/funnel.ts#L28-L43)