# 流程表单 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/bpm/form/index.ts](file://apps/web-antd/src/api/bpm/form/index.ts)
- [apps/web-antd/src/plugins/form-create/index.ts](file://apps/web-antd/src/plugins/form-create/index.ts)
- [apps/web-antd/src/adapter/form.ts](file://apps/web-antd/src/adapter/form.ts)
- [apps/web-antd/src/components/form-create/index.ts](file://apps/web-antd/src/components/form-create/index.ts)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue)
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
本文件面向“流程表单管理 API”的设计与使用，覆盖表单模板创建、字段配置、预览、发布、与流程定义关联、数据绑定、权限控制等关键能力。文档基于前端 API 定义与表单设计器集成现状进行梳理，帮助开发者快速理解并正确调用相关接口。

## 项目结构
围绕流程表单管理的相关模块主要分布在以下位置：
- API 层：提供表单的增删改查、分页查询、简单列表等接口
- 表单适配层：统一表单组件库与校验规则的初始化与扩展
- 表单设计器插件：集成第三方表单设计器，支持可视化拖拽与渲染
- 视图层：在流程设计节点配置中复用表单字段与校验规则

```mermaid
graph TB
subgraph "API 层"
A["表单 API<br/>/bpm/form/*"]
end
subgraph "表单适配层"
B["表单适配器<br/>initSetupVbenForm/useVbenForm"]
C["校验规则<br/>required/selectRequired/mobile/*"]
end
subgraph "表单设计器插件"
D["form-create 插件<br/>FcDesigner + 自定义组件"]
end
subgraph "视图层"
E["流程节点条件配置<br/>condition.vue 使用表单字段"]
end
A --> B
B --> C
D --> B
E --> B
```

图表来源
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/adapter/form.ts:12-62](file://apps/web-antd/src/adapter/form.ts#L12-L62)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/adapter/form.ts:1-70](file://apps/web-antd/src/adapter/form.ts#L1-L70)
- [apps/web-antd/src/plugins/form-create/index.ts:1-103](file://apps/web-antd/src/plugins/form-create/index.ts#L1-L103)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

## 核心组件
- 表单 API 模块：提供分页查询、详情获取、创建、更新、删除、简单列表等接口，返回标准分页结果或实体对象
- 表单适配器：统一组件库模型属性命名、内置常用校验规则（必填、手机号等），并导出 useVbenForm 以供页面使用
- 表单设计器插件：注册 form-create 与 FcDesigner，注入自定义组件（如字典选择、部门选择、上传组件、富文本等）
- 视图层集成：在流程节点条件配置中复用表单字段选项与校验规则

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)
- [apps/web-antd/src/adapter/form.ts:12-62](file://apps/web-antd/src/adapter/form.ts#L12-L62)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

## 架构总览
下图展示从页面到 API、再到表单设计器与校验规则的整体交互：

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "视图组件<br/>condition.vue"
participant F as "表单适配器<br/>useVbenForm"
participant P as "表单设计器插件<br/>FcDesigner"
participant S as "后端 API<br/>/bpm/form/*"
U->>V : 打开流程节点配置
V->>F : 初始化表单 Schema 与校验规则
V->>P : 渲染设计器并加载自定义组件
V->>S : 查询表单分页/详情/简单列表
S-->>V : 返回表单数据
V->>F : 校验输入并生成提交数据
V-->>U : 显示结果/错误提示
```

图表来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)
- [apps/web-antd/src/adapter/form.ts:12-62](file://apps/web-antd/src/adapter/form.ts#L12-L62)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

## 详细组件分析

### 表单 API 接口规范
- 分页查询：GET /bpm/form/page
  - 请求参数：分页参数（由 PageParam 提供）
  - 响应：分页结果（PageResult<BpmFormApi.Form>）
- 获取详情：GET /bpm/form/get?id={id}
  - 请求参数：id
  - 响应：BpmFormApi.Form 实体
- 创建表单：POST /bpm/form/create
  - 请求体：BpmFormApi.Form（不含 id）
  - 响应：无特定格式约定
- 更新表单：PUT /bpm/form/update
  - 请求体：BpmFormApi.Form（含 id）
  - 响应：无特定格式约定
- 删除表单：DELETE /bpm/form/delete?id={id}
  - 请求参数：id
  - 响应：无特定格式约定
- 简单列表：GET /bpm/form/simple-list
  - 响应：BpmFormApi.Form[]

接口定义与实现参考：
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:18-48](file://apps/web-antd/src/api/bpm/form/index.ts#L18-L48)

### 表单适配器与校验规则
- 统一模型属性映射：针对不同组件库的 v-model 命名差异（如 checked、fileList）进行适配
- 内置校验规则：
  - 必填：对值为 undefined/null/空数组/空字符串时进行校验
  - 选择必填：对选择类控件的空值进行校验
  - 手机号：支持非必填与必填两种模式，结合国际化提示
- 导出 useVbenForm 与 z（用于表单 Schema 定义）

参考路径：
- [apps/web-antd/src/adapter/form.ts:12-62](file://apps/web-antd/src/adapter/form.ts#L12-L62)

章节来源
- [apps/web-antd/src/adapter/form.ts:12-62](file://apps/web-antd/src/adapter/form.ts#L12-L62)

### 表单设计器集成
- 插件安装：注册 form-create、FcDesigner 以及 Ant Design Vue 组件
- 自定义组件：字典选择、部门选择、用户选择、图片上传、富文本、iframe 等
- 全局组件注册：通过 setupFormCreate 将组件挂载到应用实例

参考路径：
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/components/form-create/index.ts:1-4](file://apps/web-antd/src/components/form-create/index.ts#L1-L4)

章节来源
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/components/form-create/index.ts:1-4](file://apps/web-antd/src/components/form-create/index.ts#L1-L4)

### 视图层字段与校验复用
- 在流程节点条件配置中，使用表单字段作为条件规则的可选值来源
- 定义表单校验规则（如配置方式、表达式必填等），并通过表单实例进行校验

参考路径：
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

章节来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

### 表单字段类型与数据绑定
- 字段类型管理：通过表单 Schema 定义字段类型、渲染组件、布局与校验规则
- 数据绑定：使用 useVbenForm 绑定表单数据，支持双向绑定与动态更新
- 设计器联动：FcDesigner 支持可视化拖拽生成 Schema，便于快速构建复杂表单

参考路径：
- [apps/web-antd/src/adapter/form.ts:64-69](file://apps/web-antd/src/adapter/form.ts#L64-L69)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)

章节来源
- [apps/web-antd/src/adapter/form.ts:64-69](file://apps/web-antd/src/adapter/form.ts#L64-L69)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)

### 表单与流程定义关联
- 节点条件配置：在流程节点中引用表单字段，形成“条件表达式”与“规则组”
- 字段选项来源：通过表单简单列表或表单详情中的字段集合，生成可用选项
- 表达式校验：对条件表达式进行必填与格式校验，保证流程执行的稳定性

参考路径：
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

章节来源
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

### 表单数据存储与权限控制
- 数据存储：表单创建/更新接口负责持久化表单模板与字段配置
- 权限控制：建议在服务端对表单操作进行鉴权与授权；前端可通过路由守卫与访问控制组件进行基础拦截

参考路径：
- [apps/web-antd/src/api/bpm/form/index.ts:30-38](file://apps/web-antd/src/api/bpm/form/index.ts#L30-L38)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:30-38](file://apps/web-antd/src/api/bpm/form/index.ts#L30-L38)

## 依赖关系分析
- API 层依赖请求客户端封装（requestClient），统一处理分页、错误与响应
- 表单适配器依赖通用 UI 与本地化工具，提供跨组件库的统一体验
- 表单设计器插件依赖 Ant Design Vue 与 form-create 生态，提供可视化编辑能力
- 视图层通过 useVbenForm 与设计器协同，完成字段选项与校验规则的复用

```mermaid
graph LR
API["表单 API<br/>index.ts"] --> Req["请求客户端<br/>requestClient"]
Adapter["表单适配器<br/>adapter/form.ts"] --> UI["@vben/common-ui"]
Adapter --> Loc["$t 国际化"]
Designer["表单设计器插件<br/>plugins/form-create/index.ts"] --> FC["@form-create/*"]
Designer --> AD["@form-create/ant-design-vue"]
View["视图层<br/>condition.vue"] --> Adapter
View --> API
```

图表来源
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/adapter/form.ts:1-70](file://apps/web-antd/src/adapter/form.ts#L1-L70)
- [apps/web-antd/src/plugins/form-create/index.ts:1-103](file://apps/web-antd/src/plugins/form-create/index.ts#L1-L103)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

章节来源
- [apps/web-antd/src/api/bpm/form/index.ts:1-49](file://apps/web-antd/src/api/bpm/form/index.ts#L1-L49)
- [apps/web-antd/src/adapter/form.ts:1-70](file://apps/web-antd/src/adapter/form.ts#L1-L70)
- [apps/web-antd/src/plugins/form-create/index.ts:1-103](file://apps/web-antd/src/plugins/form-create/index.ts#L1-L103)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:71-134](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L71-L134)

## 性能考虑
- 表单分页查询：优先使用分页接口，避免一次性加载大量表单数据
- 简单列表：仅需名称与字段集合时，使用简单列表接口减少传输体积
- 设计器渲染：在大型表单场景下，按需加载设计器组件与自定义组件，避免全量注册造成首屏压力
- 校验策略：对高频输入采用防抖校验，降低频繁重渲染

## 故障排查指南
- 接口 401/403：确认鉴权信息与权限范围，检查路由守卫与访问控制
- 表单校验失败：检查 useVbenForm 的 schema 与规则映射，确保字段必填与格式匹配
- 设计器组件缺失：确认 setupFormCreate 是否已执行，自定义组件是否正确注册
- 条件表达式错误：核对表达式语法与字段选项，确保字段存在且类型匹配

章节来源
- [apps/web-antd/src/adapter/form.ts:26-60](file://apps/web-antd/src/adapter/form.ts#L26-L60)
- [apps/web-antd/src/plugins/form-create/index.ts:94-102](file://apps/web-antd/src/plugins/form-create/index.ts#L94-L102)
- [apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue:74-86](file://apps/web-antd/src/views/bpm/components/simple-process-design/components/nodes-config/modules/condition.vue#L74-L86)

## 结论
流程表单管理 API 以清晰的 CRUD 接口为基础，配合统一的表单适配器与强大的表单设计器插件，能够高效支撑表单模板的创建、配置、预览与发布。在流程节点中，表单字段与校验规则被复用，进一步提升了流程自动化与可维护性。建议在生产环境中完善权限控制与数据校验策略，确保系统安全与稳定。

## 附录
- 表单 Schema 类型定义：VbenFormSchema（由适配器导出）
- 表单实体结构：BpmFormApi.Form（包含 id、name、conf、fields、status、remark、createTime 等字段）

章节来源
- [apps/web-antd/src/adapter/form.ts:68-69](file://apps/web-antd/src/adapter/form.ts#L68-L69)
- [apps/web-antd/src/api/bpm/form/index.ts:7-16](file://apps/web-antd/src/api/bpm/form/index.ts#L7-L16)