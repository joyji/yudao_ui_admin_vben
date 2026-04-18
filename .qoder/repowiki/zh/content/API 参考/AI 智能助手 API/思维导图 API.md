# 思维导图 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/mindmap/index.ts](file://apps/web-antd/src/api/ai/mindmap/index.ts)
- [apps/web-ele/src/api/ai/mindmap/index.ts](file://apps/web-ele/src/api/ai/mindmap/index.ts)
- [apps/web-antd/src/views/ai/mindmap/index/index.vue](file://apps/web-antd/src/views/ai/mindmap/index/index.vue)
- [apps/web-ele/src/views/ai/mindmap/index/index.vue](file://apps/web-ele/src/views/ai/mindmap/index/index.vue)
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue)
- [apps/web-ele/src/views/ai/mindmap/index/modules/left.vue](file://apps/web-ele/src/views/ai/mindmap/index/modules/left.vue)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue)
- [apps/web-ele/src/views/ai/mindmap/manager/index.vue](file://apps/web-ele/src/views/ai/mindmap/manager/index.vue)
- [apps/web-antd/src/views/ai/mindmap/manager/data.ts](file://apps/web-antd/src/views/ai/mindmap/manager/data.ts)
- [apps/web-ele/src/views/ai/mindmap/manager/data.ts](file://apps/web-ele/src/views/ai/mindmap/manager/data.ts)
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
本文件系统性梳理“思维导图”能力的前端 API 与界面实现，覆盖自动思维导图生成（SSE 流式）、手动编辑、节点渲染、导出分享、管理列表与删除等能力。文档以“接口定义 + 组件职责 + 数据流 + 图解 + 最佳实践”的方式组织，帮助开发者快速集成与扩展。

## 项目结构
思维导图功能由“API 层 + 视图层 + 管理视图 + 插件渲染”构成，主要文件分布如下：
- API 层：统一暴露生成（SSE）、分页查询、删除等方法
- 视图层：左侧输入区 + 右侧实时渲染区（Markdown -> 思维导图）
- 管理视图：表格 + 抽屉预览 + 删除

```mermaid
graph TB
subgraph "前端应用"
A["左侧输入区<br/>left.vue"]
B["右侧渲染区<br/>right.vue"]
C["主页面<br/>index.vue"]
D["管理页面<br/>manager/index.vue"]
E["管理数据/列定义<br/>manager/data.ts"]
F["API 定义<br/>api/ai/mindmap/index.ts"]
end
A --> C
B --> C
D --> E
C --> F
D --> F
```

图表来源
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L1-L100)
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue:1-74](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue#L1-L74)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:1-213](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L1-L213)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-antd/src/views/ai/mindmap/manager/data.ts:1-98](file://apps/web-antd/src/views/ai/mindmap/manager/data.ts#L1-L98)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L65)

章节来源
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L1-L100)
- [apps/web-ele/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-ele/src/views/ai/mindmap/index/index.vue#L1-L100)
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue:1-74](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue#L1-L74)
- [apps/web-ele/src/views/ai/mindmap/index/modules/left.vue:1-76](file://apps/web-ele/src/views/ai/mindmap/index/modules/left.vue#L1-L76)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:1-213](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L1-L213)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue:1-218](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue#L1-L218)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-ele/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-ele/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-antd/src/views/ai/mindmap/manager/data.ts:1-98](file://apps/web-antd/src/views/ai/mindmap/manager/data.ts#L1-L98)
- [apps/web-ele/src/views/ai/mindmap/manager/data.ts:1-98](file://apps/web-ele/src/views/ai/mindmap/manager/data.ts#L1-L98)
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L65)
- [apps/web-ele/src/api/ai/mindmap/index.ts:1-65](file://apps/web-ele/src/api/ai/mindmap/index.ts#L1-L65)

## 核心组件
- API 层
  - 生成思维导图（SSE）：generateMindMap
  - 分页查询：getMindMapPage
  - 删除记录：deleteMindMap
- 视图层
  - 左侧输入区：收集 prompt，支持“直接生成”
  - 右侧渲染区：Markdown 渲染 + Markmap 思维导图渲染 + 工具栏 + 下载
- 管理视图
  - 表格 + 搜索表单 + 操作列（预览/删除）
  - 抽屉内复用右侧渲染区进行预览

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:10-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L10-L64)
- [apps/web-ele/src/api/ai/mindmap/index.ts:10-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L10-L64)
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue:1-74](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue#L1-L74)
- [apps/web-ele/src/views/ai/mindmap/index/modules/left.vue:1-76](file://apps/web-ele/src/views/ai/mindmap/index/modules/left.vue#L1-L76)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:1-213](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L1-L213)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue:1-218](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue#L1-L218)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-ele/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-ele/src/views/ai/mindmap/manager/index.vue#L1-L121)

## 架构总览
整体流程：用户在左侧输入 prompt，点击“智能生成”，前端通过 SSE 流式接收后端返回的增量内容；右侧实时渲染 Markdown，生成完成后转换为思维导图树形结构并自适应布局。

```mermaid
sequenceDiagram
participant U as "用户"
participant L as "左侧输入区(left.vue)"
participant P as "主页面(index.vue)"
participant API as "API(generateMindMap)"
participant R as "右侧渲染区(right.vue)"
U->>L : 输入 prompt 或使用示例内容
L-->>P : emit submit/directGenerate
alt 智能生成
P->>API : POST /ai/mind-map/generate-stream (SSE)
API-->>P : onmessage(增量内容)
P->>R : 更新 generatedContent
R->>R : Markdown 渲染/Markmap 更新
else 直接生成
P->>R : 直接传入已有内容
R->>R : Markmap 更新
end
API-->>P : onclose
P->>L : 回填最终内容
```

图表来源
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:33-77](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L33-L77)
- [apps/web-antd/src/api/ai/mindmap/index.ts:27-54](file://apps/web-antd/src/api/ai/mindmap/index.ts#L27-L54)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:67-93](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L67-L93)

## 详细组件分析

### API 层：思维导图接口
- 数据模型
  - MindMap：包含 id、userId、prompt、generatedContent、platform、model、errorMessage 等字段
  - AiMindMapGenerateReqVO：生成请求体，包含 prompt
- 接口方法
  - generateMindMap：POST /ai/mind-map/generate-stream，SSE 流式返回
  - getMindMapPage：GET /ai/mind-map/page，分页查询
  - deleteMindMap：DELETE /ai/mind-map/delete，按 id 删除

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:10-24](file://apps/web-antd/src/api/ai/mindmap/index.ts#L10-L24)
- [apps/web-antd/src/api/ai/mindmap/index.ts:27-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L27-L64)
- [apps/web-ele/src/api/ai/mindmap/index.ts:10-24](file://apps/web-ele/src/api/ai/mindmap/index.ts#L10-L24)
- [apps/web-ele/src/api/ai/mindmap/index.ts:27-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L27-L64)

### 左侧输入区：节点与交互
- 功能点
  - 收集用户输入 prompt
  - “直接生成”按钮，将示例内容或已有内容直接传入渲染区
  - 禁用状态随生成中状态联动
- 事件
  - submit：向上抛出表单数据
  - directGenerate：向上抛出已有内容

章节来源
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue:1-74](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue#L1-L74)
- [apps/web-ele/src/views/ai/mindmap/index/modules/left.vue:1-76](file://apps/web-ele/src/views/ai/mindmap/index/modules/left.vue#L1-L76)

### 右侧渲染区：Markdown -> 思维导图
- 渲染逻辑
  - 生成中：使用 MarkdownIt 渲染增量文本，滚动到底部
  - 生成结束：对完整文本进行清洗与转换，使用 Transformer 生成树形结构，Markmap 渲染并自适应 fit
- 导出
  - 将 SVG 序列化为 base64，调用 Canvas 下载为 PNG

```mermaid
flowchart TD
Start(["接收 props 变化"]) --> IsStart{"isStart ?"}
IsStart --> |是| Clear["清空 html"]
IsStart --> |否| IsGen{"isGenerating ?"}
Clear --> IsGen
IsGen --> |是| MdRender["MarkdownIt 渲染"]
IsGen --> |否| IsEnd{"isEnd ?"}
MdRender --> IsEnd
IsEnd --> |是| Transform["Transformer 转换为树形结构"]
Transform --> Render["Markmap setData + fit"]
IsEnd --> |否| Wait["等待 props 变化"]
Render --> End(["完成"])
Wait --> End
```

图表来源
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:67-93](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L67-L93)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue:67-93](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue#L67-L93)

章节来源
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:1-213](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L1-L213)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue:1-218](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue#L1-L218)

### 主页面：调度与生命周期
- 控制变量
  - isGenerating/isStart/isEnd：控制渲染区状态机
  - generatedContent：累计增量内容
  - AbortController：用于中断 SSE
- 生命周期
  - mounted：初始化示例内容
  - 生成中：监听 onmessage，拼接内容并滚动
  - 结束：触发左侧回填，停止流

章节来源
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L1-L100)
- [apps/web-ele/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-ele/src/views/ai/mindmap/index/index.vue#L1-L100)

### 管理视图：列表、预览与删除
- 列表
  - 表单：用户、提示词、时间范围
  - 列：编号、用户、提示词、思维导图、模型、创建时间、错误信息
  - 操作：预览（抽屉内渲染）、删除
- 预览
  - 抽屉内复用右侧渲染区，传入 generatedContent，is-end=true，is-generating=false

章节来源
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-ele/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-ele/src/views/ai/mindmap/manager/index.vue#L1-L121)
- [apps/web-antd/src/views/ai/mindmap/manager/data.ts:1-98](file://apps/web-antd/src/views/ai/mindmap/manager/data.ts#L1-L98)
- [apps/web-ele/src/views/ai/mindmap/manager/data.ts:1-98](file://apps/web-ele/src/views/ai/mindmap/manager/data.ts#L1-L98)

## 依赖分析
- 组件耦合
  - 主页面同时依赖左侧输入区与右侧渲染区，形成“输入 -> 流式输出 -> 实时渲染”的闭环
  - 管理视图通过抽屉复用右侧渲染区，降低重复实现
- 外部依赖
  - @vben/plugins/markmap：MarkdownIt、Markmap、Toolbar、Transformer
  - @vben/utils：Canvas 下载工具
  - @vben/request：fetchEventSource（SSE）

```mermaid
graph LR
API["api/ai/mindmap/index.ts"] --> ViewMain["views/ai/mindmap/index/index.vue"]
ViewLeft["views/ai/mindmap/index/modules/left.vue"] --> ViewMain
ViewRight["views/ai/mindmap/index/modules/right.vue"] --> ViewMain
Manager["views/ai/mindmap/manager/index.vue"] --> API
Manager --> ViewRight
ViewRight --> Markmap["@vben/plugins/markmap"]
ViewRight --> Utils["@vben/utils"]
```

图表来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:1-65](file://apps/web-antd/src/api/ai/mindmap/index.ts#L1-L65)
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:1-100](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L1-L100)
- [apps/web-antd/src/views/ai/mindmap/index/modules/left.vue:1-74](file://apps/web-antd/src/views/ai/mindmap/index/modules/left.vue#L1-L74)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:1-213](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L1-L213)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:1-121](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L1-L121)

## 性能考虑
- 渲染策略
  - 生成中仅渲染 Markdown，避免 Markmap 过早渲染导致的高开销
  - 生成结束时一次性转换树形结构并 fit，减少多次布局
- DOM 更新
  - 使用 nextTick 合并 DOM 更新，避免频繁回流
  - ResizeObserver 监听容器尺寸变化，仅在尺寸变化时更新
- 流式处理
  - 采用 SSE 增量推送，前端按块拼接，减少一次性大字符串处理
- 导出优化
  - SVG 转 Canvas 时指定宽高，避免缩放计算误差

## 故障排查指南
- 生成异常
  - SSE 返回 code 非 0：弹窗提示并中断流
  - onError：记录日志并中断流，防止自动重试
- 初始化失败
  - Markmap 创建或 Toolbar 注入异常：捕获并提示
- 下载失败
  - SVG 序列化为空：检查容器是否已挂载
- 列表删除
  - 删除前显示加载提示，成功后刷新表格

章节来源
- [apps/web-antd/src/views/ai/mindmap/index/index.vue:42-62](file://apps/web-antd/src/views/ai/mindmap/index/index.vue#L42-L62)
- [apps/web-ele/src/views/ai/mindmap/index/index.vue:42-62](file://apps/web-ele/src/views/ai/mindmap/index/index.vue#L42-L62)
- [apps/web-antd/src/views/ai/mindmap/index/modules/right.vue:42-51](file://apps/web-antd/src/views/ai/mindmap/index/modules/right.vue#L42-L51)
- [apps/web-ele/src/views/ai/mindmap/index/modules/right.vue:42-51](file://apps/web-ele/src/views/ai/mindmap/index/modules/right.vue#L42-L51)
- [apps/web-antd/src/views/ai/mindmap/manager/index.vue:28-40](file://apps/web-antd/src/views/ai/mindmap/manager/index.vue#L28-L40)
- [apps/web-ele/src/views/ai/mindmap/manager/index.vue:28-40](file://apps/web-ele/src/views/ai/mindmap/manager/index.vue#L28-L40)

## 结论
该思维导图方案以“SSE 流式生成 + Markdown 渲染 + Markmap 树形可视化”为核心路径，配合管理视图与导出能力，形成从“输入 -> 实时渲染 -> 可视化 -> 管理”的完整闭环。建议在生产环境关注流式解析稳定性、渲染节流与导出质量，并结合权限与审计完善管理侧能力。

## 附录

### API 接口清单
- 生成思维导图（SSE）
  - 方法：POST
  - 路径：/ai/mind-map/generate-stream
  - 请求头：Content-Type: application/json；Authorization: Bearer <token>
  - 请求体：AiMindMapGenerateReqVO
  - 响应：SSE 流，每条消息包含 code、data、msg
- 查询思维导图分页
  - 方法：GET
  - 路径：/ai/mind-map/page
  - 参数：pageNo、pageSize、userId、prompt、createTime（范围）
- 删除思维导图
  - 方法：DELETE
  - 路径：/ai/mind-map/delete
  - 参数：id

章节来源
- [apps/web-antd/src/api/ai/mindmap/index.ts:27-64](file://apps/web-antd/src/api/ai/mindmap/index.ts#L27-L64)
- [apps/web-ele/src/api/ai/mindmap/index.ts:27-64](file://apps/web-ele/src/api/ai/mindmap/index.ts#L27-L64)