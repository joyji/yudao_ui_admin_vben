# @vben/effects 效果包

<cite>
**本文引用的文件**
- [README.md](file://packages/effects/README.md)
- [index.ts](file://packages/effects/access/src/index.ts)
- [access-control.vue](file://packages/effects/access/src/access-control.vue)
- [use-access.ts](file://packages/effects/access/src/use-access.ts)
- [directive.ts](file://packages/effects/access/src/directive.ts)
- [accessible.ts](file://packages/effects/access/src/accessible.ts)
- [default-loading.html](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html)
- [default-loading-antd.html](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html)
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
本文件系统性梳理 @vben/effects 效果包的设计与实现，聚焦“视觉效果与动画效果”的落地，包括过渡动画、加载效果、提示效果与交互反馈。文档从架构、组件关系、数据流、处理逻辑、集成点、错误处理与性能优化等方面进行深入分析，并给出可扩展与自定义的实践建议。

## 项目结构
effects 目录用于存放与“轻度耦合”相关的代码与逻辑，典型特征包括：
- 状态管理（基于 pinia）
- 用户偏好设置（本地存储）
- 导航与路由
- 组件库依赖

当前仓库中，effects 下包含一个“访问控制”能力模块（access），以及若干与加载动画相关的 HTML 模板（位于内部插件中）。整体结构如下图所示：

```mermaid
graph TB
subgraph "effects"
A["access<br/>访问控制模块"]
A1["access-control.vue"]
A2["use-access.ts"]
A3["directive.ts"]
A4["accessible.ts"]
A5["index.ts"]
end
subgraph "内部插件"
B["inject-app-loading<br/>应用加载动画"]
B1["default-loading.html"]
B2["default-loading-antd.html"]
end
subgraph "外部依赖"
C["@vben/preferences"]
D["@vben/stores"]
end
A1 --> A2
A2 --> C
A2 --> D
A5 --> A1
A5 --> A2
A5 --> A3
A5 --> A4
B --> B1
B --> B2
```

图表来源
- [README.md:1-11](file://packages/effects/README.md#L1-L11)
- [index.ts:1-5](file://packages/effects/access/src/index.ts#L1-L5)
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [directive.ts](file://packages/effects/access/src/directive.ts)
- [accessible.ts](file://packages/effects/access/src/accessible.ts)
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

章节来源
- [README.md:1-11](file://packages/effects/README.md#L1-L11)

## 核心组件
本节聚焦两类“效果”能力：
- 访问控制组件：提供基于角色/权限码的细粒度可见性控制，配合指令与组合式函数使用，形成“提示与交互反馈”的基础能力。
- 应用加载动画：通过 HTML 模板与 CSS 动画实现启动阶段的过渡与加载效果，属于“视觉与动画效果”的前端呈现层。

章节来源
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [index.ts:1-5](file://packages/effects/access/src/index.ts#L1-L5)
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

## 架构总览
访问控制模块采用“组件 + 组合式函数 + 指令 + 可访问性工具”的分层设计：
- 组件层：提供基于属性的渲染控制（显示/隐藏）。
- 组合式函数层：封装权限判断与偏好切换逻辑，连接状态与偏好。
- 指令层：将权限判断映射为 DOM 层的可见性控制。
- 工具层：提供可访问性辅助能力（如无障碍标签、焦点管理等）。

应用加载动画通过构建期注入的 HTML 模板与 CSS 关键帧动画实现，形成统一的启动体验。

```mermaid
graph TB
subgraph "组件层"
AC["AccessControl<br/>access-control.vue"]
end
subgraph "组合式函数层"
UA["useAccess<br/>use-access.ts"]
end
subgraph "指令层"
DIR["directive.ts"]
end
subgraph "工具层"
ACC["accessible.ts"]
end
subgraph "外部依赖"
PREF["@vben/preferences"]
STORE["@vben/stores"]
end
AC --> UA
UA --> PREF
UA --> STORE
AC -.-> DIR
AC -.-> ACC
```

图表来源
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [directive.ts](file://packages/effects/access/src/directive.ts)
- [accessible.ts](file://packages/effects/access/src/accessible.ts)

## 详细组件分析

### 访问控制组件（AccessControl）
- 角色/权限码双模式：支持按角色或权限码两种判定方式；当未指定 codes 时默认显示。
- 权限判断：基于用户角色集合与权限码集合的交集判断，存在任一匹配即授权。
- 偏好切换：提供访问模式切换（前端/后端），通过偏好更新实现。

```mermaid
classDiagram
class AccessControl {
+props codes : string[]
+props type : "code"|"role"
+computed hasAuth
+slot default
}
class UseAccess {
+accessMode
+hasAccessByRoles(roles)
+hasAccessByCodes(codes)
+toggleAccessMode()
}
AccessControl --> UseAccess : "组合式函数"
```

图表来源
- [access-control.vue:13-41](file://packages/effects/access/src/access-control.vue#L13-L41)
- [use-access.ts:6-51](file://packages/effects/access/src/use-access.ts#L6-L51)

章节来源
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)

### 组合式函数（useAccess）
- 状态来源：读取用户角色集合与权限码集合，结合偏好中的访问模式。
- 判定策略：角色与权限码分别计算交集，存在交集即返回授权。
- 模式切换：异步更新偏好，实现前端/后端访问模式的动态切换。

```mermaid
flowchart TD
Start(["进入 useAccess"]) --> ReadPrefs["读取偏好中的访问模式"]
ReadPrefs --> ReadStores["读取用户角色与权限码集合"]
ReadStores --> Mode{"访问模式？"}
Mode --> |前端| Roles["按角色交集判断"]
Mode --> |后端| Codes["按权限码交集判断"]
Roles --> Return["返回授权结果"]
Codes --> Return
Return --> Toggle["切换访问模式异步更新偏好"]
Toggle --> End(["结束"])
```

图表来源
- [use-access.ts:9-43](file://packages/effects/access/src/use-access.ts#L9-L43)

章节来源
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)

### 指令与可访问性工具
- 指令层：将权限判断映射为 DOM 层的可见性控制，减少模板复杂度。
- 可访问性工具：提供无障碍标签、焦点管理等辅助能力，提升交互反馈质量。

章节来源
- [directive.ts](file://packages/effects/access/src/directive.ts)
- [accessible.ts](file://packages/effects/access/src/accessible.ts)

### 应用加载动画
- 模板注入：构建期注入 HTML 模板，作为应用启动时的占位容器。
- 动画实现：通过关键帧动画（jump、shadow、rotate、spin-move）实现多形态加载动效。
- 主题适配：针对不同 UI 框架（如 Ant Design）提供差异化动画样式。

```mermaid
sequenceDiagram
participant Build as "构建器"
participant HTML as "default-loading.html"
participant ANTD as "default-loading-antd.html"
participant Browser as "浏览器"
Build->>HTML : 注入加载模板
Build->>ANTD : 注入 Antd 加载模板
Browser->>Browser : 解析并渲染关键帧动画
Browser-->>Browser : 渲染完成，移除加载层
```

图表来源
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

章节来源
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

## 依赖关系分析
- 内部依赖：组件依赖组合式函数；组合式函数依赖偏好与状态管理。
- 外部依赖：@vben/preferences 提供偏好读写；@vben/stores 提供用户与访问状态。
- 插件依赖：加载动画依赖构建期注入的 HTML 模板与 CSS 动画。

```mermaid
graph LR
AC["access-control.vue"] --> UA["use-access.ts"]
UA --> PREF["@vben/preferences"]
UA --> STORE["@vben/stores"]
LOAD1["default-loading.html"] --> Browser["浏览器"]
LOAD2["default-loading-antd.html"] --> Browser
```

图表来源
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

章节来源
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)

## 性能考虑
- 渲染优化
  - 使用 computed 缓存权限判断结果，避免重复计算。
  - 在组件层仅根据 hasAuth 控制 slot 渲染，减少不必要的 DOM 更新。
- 状态与偏好
  - 将访问模式与权限集合以集合形式存储，利用 filter/intersection 进行高效判定。
- 动画性能
  - 关键帧动画尽量使用 transform 与 opacity，避免触发布局与重绘。
  - 避免在动画期间进行大量 DOM 查询与样式计算。
- 构建期注入
  - 加载动画模板在构建期注入，运行时无需额外请求，降低首屏抖动风险。

## 故障排查指南
- 权限不生效
  - 检查用户角色/权限码集合是否正确初始化。
  - 确认访问模式偏好是否符合预期。
- 动画异常
  - 检查关键帧名称与样式是否被覆盖。
  - 确认模板注入是否成功，且未被二次覆盖。
- 指令无效
  - 确认指令注册与导入是否正确。
  - 检查指令绑定的值与权限集合是否一致。

章节来源
- [use-access.ts:1-54](file://packages/effects/access/src/use-access.ts#L1-L54)
- [access-control.vue:1-48](file://packages/effects/access/src/access-control.vue#L1-L48)
- [default-loading.html:76-113](file://internal/vite-config/src/plugins/inject-app-loading/default-loading.html#L76-L113)
- [default-loading-antd.html:69-107](file://internal/vite-config/src/plugins/inject-app-loading/default-loading-antd.html#L69-L107)

## 结论
@vben/effects 效果包通过“访问控制组件 + 组合式函数 + 指令 + 可访问性工具”的分层设计，提供了灵活可控的权限呈现与交互反馈能力；同时，借助构建期注入的加载动画模板，实现了统一且高性能的启动体验。该架构具备良好的可扩展性与可维护性，适合在多业务场景中复用与定制。

## 附录
- 最佳实践
  - 将权限判定逻辑集中在组合式函数中，组件仅负责渲染控制。
  - 对频繁使用的权限判断进行缓存，避免重复计算。
  - 在主题切换时同步更新加载动画样式，保持一致性。
- 自定义与扩展
  - 新增判定规则：在组合式函数中扩展新的 hasAccessByXxx 方法。
  - 新增指令：在 directive.ts 中新增指令绑定逻辑。
  - 新增动画：在对应 HTML 模板中添加关键帧与样式，确保与现有主题兼容。