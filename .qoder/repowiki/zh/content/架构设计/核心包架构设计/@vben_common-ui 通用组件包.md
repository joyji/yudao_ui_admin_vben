# @vben/common-ui 通用组件包

<cite>
**本文档引用的文件**
- [README.md](file://README.md)
- [vben-api-component.md](file://docs/src/components/common-ui/vben-api-component.md)
- [vben-count-to-animator.md](file://docs/src/components/common-ui/vben-count-to-animator.md)
- [vben-ellipsis-text.md](file://docs/src/components/common-ui/vben-ellipsis-text.md)
- [vben-form.md](file://docs/src/components/common-ui/vben-form.md)
- [vben-vxe-table.md](file://docs/src/components/common-ui/vben-vxe-table.md)
- [form-adapter-antd.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-ele.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-naive.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-tdesign.md](file://docs/src/guide/in-depth/ui-framework.md)
- [theme-customization.md](file://docs/src/guide/in-depth/theme.md)
- [styles-guide.md](file://docs/src/guide/essentials/styles.md)
- [development-guide.md](file://docs/src/guide/essentials/development.md)
- [common-ui-introduction.md](file://docs/src/components/introduction.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [组件详细分析](#组件详细分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
@vben/common-ui 是一套跨 UI 框架的通用组件库，旨在提供统一的组件抽象与适配层，支持 Element Plus、Ant Design Vue、Naive UI、TDesign 等主流 UI 框架。组件库围绕「基础组件 + 业务组件 + 复合组件」三层设计，强调可复用性、可扩展性和主题定制能力，同时提供完善的表单与表格解决方案，便于快速搭建企业级管理后台。

## 项目结构
仓库采用多应用与文档分离的组织方式，通用组件的使用与示例集中在 docs 文档系统中，各 UI 适配器位于对应应用目录下。关键结构如下：
- docs/src/components/common-ui：通用组件文档与示例
- docs/src/guide/in-depth/ui-framework.md：各 UI 框架适配器说明
- apps/web-*/src/adapter：各应用的组件与表单适配器
- docs/src/demos：各组件的交互示例

```mermaid
graph TB
subgraph "文档与示例"
Docs["docs/src/components/common-ui/*"]
Demos["docs/src/demos/*"]
Guides["docs/src/guide/in-depth/ui-framework.md"]
end
subgraph "应用适配层"
WebAntd["apps/web-antd/src/adapter/*"]
WebEle["apps/web-ele/src/adapter/*"]
WebNaive["apps/web-naive/src/adapter/*"]
WebTDesign["apps/web-tdesign/src/adapter/*"]
end
Docs --> WebAntd
Docs --> WebEle
Docs --> WebNaive
Docs --> WebTDesign
Guides --> WebAntd
Guides --> WebEle
Guides --> WebNaive
Guides --> WebTDesign
Demos --> Docs
```

**图表来源**
- [vben-form.md:17-80](file://docs/src/components/common-ui/vben-form.md#L17-L80)
- [vben-vxe-table.md:15-87](file://docs/src/components/common-ui/vben-vxe-table.md#L15-L87)
- [form-adapter-antd.md](file://docs/src/guide/in-depth/ui-framework.md)

**章节来源**
- [README.md:1-7](file://README.md#L1-L7)
- [common-ui-introduction.md](file://docs/src/components/introduction.md)

## 核心组件
通用组件库包含以下核心组件族：
- 基础组件：如数字动画、省略文本等
- 业务组件：如 API 组件包装器、表单、表格等
- 复合组件：基于基础与业务组件组合的页面级组件

组件设计理念：
- 统一的适配层：通过组件与表单适配器屏蔽 UI 框架差异
- 数据驱动：通过 schema 与配置驱动组件渲染与行为
- 可扩展：提供渲染器、插槽与事件钩子，便于二次扩展
- 主题友好：遵循 CSS 变量与类名约定，支持主题定制

**章节来源**
- [vben-form.md:17-80](file://docs/src/components/common-ui/vben-form.md#L17-L80)
- [vben-vxe-table.md:15-87](file://docs/src/components/common-ui/vben-vxe-table.md#L15-L87)

## 架构总览
通用组件库的架构围绕「组件适配器 + 业务组件 + 主题系统」三部分协同工作：
- 组件适配器：负责将 UI 框架的组件映射到统一的组件类型体系
- 业务组件：提供表单、表格等高阶组件，内部依赖适配器与底层 UI
- 主题系统：通过 CSS 变量与样式约定，实现全局主题定制

```mermaid
graph TB
Adapter["组件适配器<br/>统一组件类型与行为"]
Form["表单组件<br/>Vben Form"]
Table["表格组件<br/>Vben Vxe Table"]
ApiComp["API 组件包装器<br/>ApiComponent"]
CountTo["数字动画<br/>CountToAnimator"]
Ellipsis["省略文本<br/>EllipsisText"]
Adapter --> Form
Adapter --> Table
Adapter --> ApiComp
Form --> ApiComp
Table --> Form
CountTo --> Form
Ellipsis --> Form
```

**图表来源**
- [vben-form.md:17-80](file://docs/src/components/common-ui/vben-form.md#L17-L80)
- [vben-vxe-table.md:15-87](file://docs/src/components/common-ui/vben-vxe-table.md#L15-L87)
- [vben-api-component.md:15-124](file://docs/src/components/common-ui/vben-api-component.md#L15-L124)
- [vben-count-to-animator.md:15-58](file://docs/src/components/common-ui/vben-count-to-animator.md#L15-L58)
- [vben-ellipsis-text.md:11-65](file://docs/src/components/common-ui/vben-ellipsis-text.md#L11-L65)

## 组件详细分析

### 组件 A：ApiComponent（API 组件包装器）
用途：为任意 UI 组件提供远程数据自动加载能力，保持目标组件的原生用法。

- 设计要点
  - 通过 component 属性注入目标组件
  - 通过 api、params、resultField、labelField、valueField 等配置数据获取与映射
  - 支持 immediate、alwaysLoad、visibleEvent 等时机控制
  - 支持 beforeFetch/afterFetch 生命周期钩子
  - 支持 optionsPropName、modelPropName 等属性映射
  - 支持 loadingSlot 插槽与自动选项选择 autoSelect

- 典型用法
  - 包装 Cascader 实现下拉时远程加载
  - 与 TanStack Query 并发控制与缓存结合

- API 摘要
  - Props：modelValue、component、numberToString、api、params、resultField、labelField、childrenField、valueField、optionsPropName、modelPropName、immediate、alwaysLoad、beforeFetch、afterFetch、options、visibleEvent、loadingSlot、autoSelect
  - Methods：getComponentRef、updateParam、getOptions、getValue

```mermaid
sequenceDiagram
participant U as "用户"
participant AC as "ApiComponent"
participant Target as "目标组件"
participant API as "数据源"
U->>AC : "设置 component 与 api"
AC->>AC : "根据 immediate/visibleEvent 决策"
AC->>API : "调用 api(params)"
API-->>AC : "返回数据"
AC->>AC : "afterFetch 处理"
AC->>Target : "注入 optionsPropName 与 modelPropName"
Target-->>U : "渲染并响应用户交互"
```

**图表来源**
- [vben-api-component.md:15-124](file://docs/src/components/common-ui/vben-api-component.md#L15-L124)

**章节来源**
- [vben-api-component.md:15-174](file://docs/src/components/common-ui/vben-api-component.md#L15-L174)

### 组件 B：CountToAnimator（数字动画）
用途：展示数字滚动动画效果，支持前缀、后缀、千分位分隔符、小数位等格式化。

- 设计要点
  - 轻量级动画组件，支持自动播放与手动重置
  - 提供 started/finished 事件与 reset 方法
  - 支持自定义过渡预设与颜色

- API 摘要
  - Props：startVal、endVal、duration、autoplay、prefix、suffix、separator、decimal、color、useEasing、transition、decimals
  - Events：started、finished
  - Methods：reset

**章节来源**
- [vben-count-to-animator.md:15-58](file://docs/src/components/common-ui/vben-count-to-animator.md#L15-L58)

### 组件 C：EllipsisText（省略文本）
用途：展示超长文本，支持省略、Tooltip 提示以及点击展开/收起。

- 设计要点
  - 通过 line/maxWidth 控制显示行数与宽度
  - 支持 expand 开启点击展开/收起
  - 支持 tooltipWhenEllipsis 仅在截断时显示提示
  - 支持 tooltip 插槽自定义提示内容

- API 摘要
  - Props：expand、line、maxWidth、placement、tooltip、tooltipWhenEllipsis、ellipsisThreshold、tooltipBackgroundColor、tooltipColor、tooltipFontSize、tooltipMaxWidth、tooltipOverlayStyle
  - Events：expandChange
  - Slots：tooltip

**章节来源**
- [vben-ellipsis-text.md:11-65](file://docs/src/components/common-ui/vben-ellipsis-text.md#L11-L65)

### 组件 D：Vben Form（表单）
用途：跨 UI 框架的表单组件，基于 vee-validate 进行验证，提供 schema 驱动的声明式配置。

- 设计要点
  - 通过适配器统一不同 UI 框架的组件类型与属性命名
  - 支持联动、动态规则、默认值、帮助信息等
  - 提供丰富的 API：提交、重置、校验、更新 schema 等
  - 支持插槽扩展与字段级自定义渲染

- 适配器说明
  - Ant Design Vue、Element Plus、Naive UI、TDesign 各自提供适配器
  - 适配器中定义 baseModelPropName、emptyStateValue、modelPropNameMap 等

- API 摘要
  - FormApi：submitForm、validateAndSubmitForm、resetForm、setValues、getValues、validate、validateField、isFieldValid、resetValidate、updateSchema、setFieldValue、setState、getState、getFieldComponentRef、getFocusedField
  - Props：layout、showCollapseButton、wrapperClass、actionWrapperClass、actionLayout、actionPosition、handleReset、handleSubmit、handleValuesChange、handleCollapsedChange、actionButtonsReverse、resetButtonOptions、submitButtonOptions、showDefaultActions、collapsed、collapseTriggerResize、collapsedRows、fieldMappingTime、commonConfig、schema、submitOnEnter、submitOnChange、compact、scrollToFirstError
  - Slots：reset-before、submit-before、expand-before、expand-after 以及以 fieldName 命名的字段插槽

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Adapter as "适配器"
participant Form as "Vben Form"
participant Vee as "vee-validate"
participant UI as "UI 组件库"
Dev->>Adapter : "初始化适配器"
Adapter->>Form : "注册组件类型与属性映射"
Dev->>Form : "传入 schema 与配置"
Form->>Vee : "建立验证规则"
Form->>UI : "渲染表单项"
Dev->>Form : "调用 API提交/重置/校验"
Form-->>Dev : "返回结果与状态"
```

**图表来源**
- [vben-form.md:17-80](file://docs/src/components/common-ui/vben-form.md#L17-L80)

**章节来源**
- [vben-form.md:17-569](file://docs/src/components/common-ui/vben-form.md#L17-L569)

### 组件 E：Vben Vxe Table（表格）
用途：基于 vxe-table 的二次封装，提供带搜索表单的列表页面能力。

- 设计要点
  - 通过适配器配置 vxe-table 默认行为、自定义渲染器
  - 与 Vben Form 集成，支持搜索表单与表格联动
  - 支持远程加载、树形表格、固定列、单元格/行编辑、虚拟滚动等

- API 摘要
  - GridApi：setLoading、setGridOptions、reload、query、toggleSearchForm、grid、formApi
  - Props：tableTitle、tableTitleHelp、class、gridClass、gridOptions、gridEvents、formOptions、showSearchForm、separator
  - Slots：toolbar-actions、toolbar-tools、table-title 以及以 form- 开头的搜索表单插槽

```mermaid
flowchart TD
Start(["进入页面"]) --> Init["初始化适配器与表格配置"]
Init --> BuildForm["构建搜索表单基于 Vben Form"]
BuildForm --> RenderGrid["渲染 vxe-grid"]
RenderGrid --> Remote{"是否远程加载?"}
Remote --> |是| Ajax["调用 proxyConfig.ajax.query"]
Remote --> |否| Local["使用本地数据"]
Ajax --> RenderGrid
Local --> RenderGrid
RenderGrid --> Edit{"是否启用编辑?"}
Edit --> |单元格| CellEdit["启用 cell 编辑"]
Edit --> |整行| RowEdit["启用 row 编辑"]
Edit --> |否| End(["完成"])
CellEdit --> End
RowEdit --> End
```

**图表来源**
- [vben-vxe-table.md:147-250](file://docs/src/components/common-ui/vben-vxe-table.md#L147-L250)

**章节来源**
- [vben-vxe-table.md:147-250](file://docs/src/components/common-ui/vben-vxe-table.md#L147-L250)

## 依赖关系分析
- 组件适配器依赖 UI 框架组件库（如 Element Plus、Ant Design Vue、Naive UI、TDesign）
- Vben Form 依赖 vee-validate 进行表单验证
- Vben Vxe Table 依赖 vxe-table，并通过适配器扩展渲染器与默认配置
- ApiComponent 依赖外部数据源（可结合 TanStack Query 实现并发与缓存）

```mermaid
graph LR
AD["Ant Design Vue"] --> AdapterAD["适配器(AntD)"]
EP["Element Plus"] --> AdapterEP["适配器(ElementPlus)"]
NA["Naive UI"] --> AdapterNA["适配器(Naive)"]
TD["TDesign"] --> AdapterTD["适配器(TDesign)"]
AdapterAD --> Form["Vben Form"]
AdapterEP --> Form
AdapterNA --> Form
AdapterTD --> Form
Form --> Table["Vben Vxe Table"]
AdapterAD --> Table
AdapterEP --> Table
AdapterNA --> Table
AdapterTD --> Table
Form --> ApiComp["ApiComponent"]
Table --> ApiComp
```

**图表来源**
- [form-adapter-antd.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-ele.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-naive.md](file://docs/src/guide/in-depth/ui-framework.md)
- [form-adapter-tdesign.md](file://docs/src/guide/in-depth/ui-framework.md)

**章节来源**
- [vben-form.md:17-80](file://docs/src/components/common-ui/vben-form.md#L17-L80)
- [vben-vxe-table.md:15-87](file://docs/src/components/common-ui/vben-vxe-table.md#L15-L87)

## 性能考虑
- 数据加载优化
  - 使用 TanStack Query 对相同数据源的 ApiComponent 实例进行并发控制与缓存，避免重复请求
- 渲染优化
  - 表格支持虚拟滚动，减少 DOM 节点数量
  - 表单联动与动态规则按需计算，避免不必要的重渲染
- 主题与样式
  - 通过 CSS 变量与类名约定，减少样式覆盖成本，提升主题切换性能

**章节来源**
- [vben-api-component.md:126-129](file://docs/src/components/common-ui/vben-api-component.md#L126-L129)
- [vben-vxe-table.md:181-187](file://docs/src/components/common-ui/vben-vxe-table.md#L181-L187)

## 故障排除指南
- 表单联动无效
  - 检查 dependencies 中的 triggerFields 是否正确设置，确保触发字段与联动字段一致
- 组件属性不生效
  - 确认适配器中的 modelPropNameMap 是否包含目标组件，必要时在组件 props 中显式设置
- 表单验证不触发
  - 确认 schema.rules 配置正确，或使用 zod schema 进行复杂校验
- 表格远程加载异常
  - 检查 proxyConfig.ajax.query 的返回结构与 resultField/total/list 映射是否匹配

**章节来源**
- [vben-form.md:472-569](file://docs/src/components/common-ui/vben-form.md#L472-L569)
- [vben-vxe-table.md:95-111](file://docs/src/components/common-ui/vben-vxe-table.md#L95-L111)

## 结论
@vben/common-ui 通过统一的适配器与业务组件，有效降低了跨 UI 框架的开发成本，提升了组件的可复用性与可扩展性。配合完善的表单与表格解决方案，能够快速构建高质量的企业级管理后台。建议在项目中：
- 明确 UI 框架选择并初始化对应适配器
- 使用 schema 驱动表单与表格配置，减少样板代码
- 合理利用并发与缓存策略，优化数据加载性能
- 基于主题系统进行样式定制，确保视觉一致性

## 附录
- 快速开始
  - 安装与启动：使用 pnpm 安装依赖并启动对应 UI 框架的应用示例
- 主题定制
  - 通过 CSS 变量与样式约定进行主题定制，参考主题指南
- 样式规范
  - 遵循文档中的样式指南，确保组件样式一致性
- 开发指南
  - 参考开发指南，了解项目结构与开发流程

**章节来源**
- [README.md:1-7](file://README.md#L1-L7)
- [theme-customization.md](file://docs/src/guide/in-depth/theme.md)
- [styles-guide.md](file://docs/src/guide/essentials/styles.md)
- [development-guide.md](file://docs/src/guide/essentials/development.md)