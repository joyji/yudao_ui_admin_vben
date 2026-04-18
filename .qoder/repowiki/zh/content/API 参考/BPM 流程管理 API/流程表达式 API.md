# 流程表达式 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/processExpression/index.ts](file://apps/web-antd/src/api/bpm/processExpression/index.ts)
- [apps/web-antd/src/views/bpm/processExpression/index.vue](file://apps/web-antd/src/views/bpm/processExpression/index.vue)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue)
- [apps/web-antd/src/views/bpm/processExpression/data.ts](file://apps/web-antd/src/views/bpm/processExpression/data.ts)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue)
- [apps/web-ele/src/api/bpm/processExpression/index.ts](file://apps/web-ele/src/api/bpm/processExpression/index.ts)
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
本文件系统化梳理“流程表达式管理 API”的接口与前端实现，覆盖以下能力：
- 表达式列表查询（分页）
- 表达式详情获取
- 表达式创建与更新
- 表达式删除与导出
- 表达式选择弹窗（用于流程节点关联）
- 权限控制与操作动作集成
- 表单校验与字段定义

说明：当前仓库前端仅提供表达式管理界面与基础 CRUD 接口封装；表达式的语法支持、变量绑定、执行上下文与结果缓存等后端执行逻辑不在本次分析范围内。

## 项目结构
流程表达式功能由前端页面与 API 封装组成，主要文件如下：
- API 封装层：统一在 BPM 模块下提供请求方法
- 页面视图层：列表页、表单弹窗、选择弹窗
- 数据与校验：表单 Schema、表格列与筛选 Schema

```mermaid
graph TB
subgraph "前端应用"
A["列表页<br/>index.vue"]
B["表单弹窗<br/>modules/form.vue"]
C["选择弹窗<br/>components/select-modal.vue"]
D["数据与校验<br/>views/bpm/processExpression/data.ts"]
E["API 封装<br/>api/bpm/processExpression/index.ts"]
end
A --> E
A --> D
A --> B
A --> C
B --> E
C --> E
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:1-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L1-L129)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)

章节来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:1-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L1-L129)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)

## 核心组件
- API 封装模块：提供分页查询、详情获取、创建、更新、删除、导出等方法
- 列表页：集成表格、搜索表单、工具栏与操作列，支持权限控制
- 表单弹窗：支持新增与编辑，内置表单校验
- 选择弹窗：用于在流程节点中选择表达式
- 数据与校验：统一定义表单 Schema、表格列与筛选项

章节来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:1-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L1-L129)

## 架构总览
前端通过 API 封装调用后端接口，页面组件负责交互与展示，数据与校验模块提供统一的表单与表格配置。

```mermaid
sequenceDiagram
participant U as "用户"
participant L as "列表页(index.vue)"
participant F as "表单弹窗(form.vue)"
participant S as "选择弹窗(select-modal.vue)"
participant A as "API 封装(index.ts)"
U->>L : 打开列表页
L->>A : 分页查询(getProcessExpressionPage)
A-->>L : 返回分页数据
U->>L : 点击“新建”
L->>F : 打开表单弹窗
F->>A : 创建(createProcessExpression)
A-->>F : 返回成功状态
F-->>L : 触发刷新
U->>L : 点击“编辑”
L->>F : 打开表单弹窗(预填详情)
F->>A : 更新(updateProcessExpression)
A-->>F : 返回成功状态
F-->>L : 触发刷新
U->>L : 点击“删除”
L->>A : 删除(deleteProcessExpression)
A-->>L : 返回成功状态
L-->>U : 刷新列表
U->>L : 点击“选择表达式”
L->>S : 打开选择弹窗
S->>A : 分页查询(getProcessExpressionPage)
A-->>S : 返回分页数据
U->>S : 选择某条表达式
S-->>L : 回传选中表达式
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)

## 详细组件分析

### API 封装模块
- 接口职责
  - 分页查询：返回分页结果
  - 详情获取：按 ID 获取表达式
  - 创建：提交表达式数据
  - 更新：提交表达式数据
  - 删除：按 ID 删除
  - 导出：下载 Excel
- 数据模型
  - 表达式对象包含：编号、名称、状态、表达式文本

```mermaid
classDiagram
class BpmProcessExpressionApi {
+ProcessExpression
}
class ProcessExpression {
+number id
+string name
+number status
+string expression
}
class ApiMethods {
+getProcessExpressionPage(params)
+getProcessExpression(id)
+createProcessExpression(data)
+updateProcessExpression(data)
+deleteProcessExpression(id)
+exportProcessExpression(params)
}
BpmProcessExpressionApi --> ProcessExpression : "定义"
ApiMethods --> BpmProcessExpressionApi : "使用"
```

图表来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:5-13](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L5-L13)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)

章节来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)
- [apps/web-ele/src/api/bpm/processExpression/index.ts:1-55](file://apps/web-ele/src/api/bpm/processExpression/index.ts#L1-L55)

### 列表页（index.vue）
- 功能点
  - 集成表格与搜索表单
  - 工具栏“新建”按钮，受权限控制
  - 操作列“编辑/删除”，受权限控制
  - 删除前二次确认
- 交互流程
  - 打开弹窗 -> 提交 -> 成功回调 -> 刷新表格

```mermaid
flowchart TD
Start(["进入列表页"]) --> Load["加载分页数据"]
Load --> Toolbar["工具栏: 新建"]
Toolbar --> OpenForm["打开表单弹窗"]
OpenForm --> Submit{"提交成功?"}
Submit --> |是| Refresh["刷新表格"]
Submit --> |否| Stay["停留在弹窗"]
Refresh --> End(["完成"])
Load --> Action["操作列: 编辑/删除"]
Action --> Edit["编辑"]
Edit --> OpenForm
Action --> Delete["删除"]
Delete --> Confirm{"确认删除?"}
Confirm --> |是| DoDelete["调用删除接口"] --> Refresh
Confirm --> |否| End
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:24-52](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L24-L52)
- [apps/web-antd/src/views/bpm/processExpression/index.vue:94-133](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L94-L133)

章节来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)

### 表单弹窗（modules/form.vue）
- 功能点
  - 新增/编辑模式切换
  - 表单校验（必填等）
  - 提交时根据是否存在 id 决定创建或更新
  - 成功后关闭弹窗并触发父级刷新
- 交互流程
  - 打开 -> 加载详情（若为编辑）-> 校验 -> 提交 -> 成功提示 -> 关闭 -> 刷新

```mermaid
sequenceDiagram
participant P as "父组件(列表页)"
participant M as "表单弹窗(form.vue)"
participant A as "API 封装(index.ts)"
P->>M : 打开(可携带数据)
alt 编辑模式
M->>A : 获取详情(getProcessExpression)
A-->>M : 返回详情
M->>M : 填充表单
end
M->>M : 校验表单(validate)
M->>A : 创建/更新(create/update)
A-->>M : 返回结果
M-->>P : 触发成功事件
M-->>P : 关闭弹窗
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:34-75](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L34-L75)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:29-41](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L29-L41)

章节来源
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)

### 选择弹窗（components/select-modal.vue）
- 功能点
  - 以弹窗形式展示表达式列表
  - 支持按名称筛选与状态筛选（默认启用）
  - 点击“选择”回传选中表达式给父组件
- 使用场景
  - 在流程节点配置中选择表达式

```mermaid
sequenceDiagram
participant P as "父组件(流程节点)"
participant S as "选择弹窗(select-modal.vue)"
participant A as "API 封装(index.ts)"
P->>S : 打开选择弹窗
S->>A : 分页查询(getProcessExpressionPage)
A-->>S : 返回列表
P->>S : 用户选择某条表达式
S-->>P : 回传选中表达式
S-->>P : 关闭弹窗
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:22-64](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L22-L64)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-20](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L20)

章节来源
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)

### 数据与校验（data.ts）
- 表单 Schema（新增/编辑）
  - 字段：id（隐藏）、name（必填）、status（字典项）、expression（必填）
- 列表搜索 Schema
  - 字段：name、status、createTime（日期范围）
- 表格列
  - 字段：id、name、status（字典渲染）、expression、createTime（格式化）、操作列

章节来源
- [apps/web-antd/src/views/bpm/processExpression/data.ts:11-51](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L11-L51)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:54-85](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L54-L85)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:88-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L88-L129)

## 依赖关系分析
- 组件耦合
  - 列表页依赖 API 封装与数据配置
  - 表单弹窗依赖 API 封装与数据配置
  - 选择弹窗依赖 API 封装与数据配置
- 外部依赖
  - 请求客户端：统一通过 requestClient 发起请求
  - 国际化：$t 提供文案
  - 权限：工具栏与操作列通过 auth 属性进行权限控制

```mermaid
graph LR
L["列表页(index.vue)"] --> A["API 封装(index.ts)"]
L --> D["数据与校验(data.ts)"]
L --> F["表单弹窗(form.vue)"]
L --> S["选择弹窗(select-modal.vue)"]
F --> A
F --> D
S --> A
S --> D
```

图表来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:1-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L1-L129)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)

章节来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:1-136](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L1-L136)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:1-83](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L1-L83)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:1-132](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L1-L132)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:1-129](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L1-L129)
- [apps/web-antd/src/api/bpm/processExpression/index.ts:1-56](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L1-L56)

## 性能考量
- 列表分页
  - 使用分页查询接口，避免一次性加载全部数据
- 表单与弹窗
  - 表单弹窗在打开时按需加载详情，减少不必要的请求
- 选择弹窗
  - 默认启用状态筛选，缩小查询范围
- 反馈优化
  - 删除与提交操作使用加载提示，提升用户体验

## 故障排查指南
- 删除失败
  - 现象：删除接口返回失败或无响应
  - 排查：检查权限是否具备、网络请求状态码、后端错误日志
- 表单提交失败
  - 现象：提交后无反馈或报错
  - 排查：确认必填字段已填写、表单校验规则是否通过、网络请求是否成功
- 选择弹窗无数据
  - 现象：打开选择弹窗后列表为空
  - 排查：确认筛选条件（如状态）是否过严、分页参数是否正确

章节来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:40-52](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L40-L52)
- [apps/web-antd/src/views/bpm/processExpression/modules/form.vue:34-75](file://apps/web-antd/src/views/bpm/processExpression/modules/form.vue#L34-L75)
- [apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue:32-41](file://apps/web-antd/src/views/bpm/processExpression/components/select-modal.vue#L32-L41)

## 结论
- 当前实现提供了完整的前端 CRUD 能力与权限控制，满足表达式管理的基本需求
- 表达式语法支持、变量绑定、执行上下文与结果缓存等执行期特性不在前端层面体现，需结合后端实现理解完整能力边界
- 建议后续补充表达式测试与执行接口，以便在前端侧进行更完善的联调与验证

## 附录

### 接口清单与规范
- 分页查询
  - 方法：GET
  - 路径：/bpm/process-expression/page
  - 参数：分页参数与搜索条件
  - 返回：分页结果
- 详情获取
  - 方法：GET
  - 路径：/bpm/process-expression/get
  - 参数：id
  - 返回：表达式详情
- 创建
  - 方法：POST
  - 路径：/bpm/process-expression/create
  - 参数：表达式数据
  - 返回：编号
- 更新
  - 方法：PUT
  - 路径：/bpm/process-expression/update
  - 参数：表达式数据
  - 返回：布尔值
- 删除
  - 方法：DELETE
  - 路径：/bpm/process-expression/delete
  - 参数：id
  - 返回：布尔值
- 导出
  - 方法：GET（下载）
  - 路径：/bpm/process-expression/export-excel
  - 参数：查询条件
  - 返回：Excel 文件流

章节来源
- [apps/web-antd/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-antd/src/api/bpm/processExpression/index.ts#L15-L55)
- [apps/web-ele/src/api/bpm/processExpression/index.ts:15-55](file://apps/web-ele/src/api/bpm/processExpression/index.ts#L15-L55)

### 表单与字段说明
- 表单字段
  - id：隐藏输入
  - name：必填，字符串
  - status：必填，字典项（启用/禁用）
  - expression：必填，多行文本
- 列表筛选
  - name：字符串
  - status：字典项
  - createTime：日期范围

章节来源
- [apps/web-antd/src/views/bpm/processExpression/data.ts:11-51](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L11-L51)
- [apps/web-antd/src/views/bpm/processExpression/data.ts:54-85](file://apps/web-antd/src/views/bpm/processExpression/data.ts#L54-L85)

### 权限控制
- 工具栏“新建”按钮：需要权限 bpm:process-expression:create
- 操作列“编辑”按钮：需要权限 bpm:process-expression:update
- 操作列“删除”按钮：需要权限 bpm:process-expression:delete

章节来源
- [apps/web-antd/src/views/bpm/processExpression/index.vue:96-132](file://apps/web-antd/src/views/bpm/processExpression/index.vue#L96-L132)