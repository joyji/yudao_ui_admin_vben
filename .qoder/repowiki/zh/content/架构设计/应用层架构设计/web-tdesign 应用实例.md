# web-tdesign 应用实例

<cite>
**本文引用的文件**
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/vite.config.ts](file://apps/web-tdesign/vite.config.ts)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
- [apps/web-tdesign/src/app.vue](file://apps/web-tdesign/src/app.vue)
- [apps/web-tdesign/src/preferences.ts](file://apps/web-tdesign/src/preferences.ts)
- [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- [apps/web-tdesign/src/router/index.ts](file://apps/web-tdesign/src/router/index.ts)
- [apps/web-tdesign/src/router/guard.ts](file://apps/web-tdesign/src/router/guard.ts)
- [apps/web-tdesign/src/router/routes/index.ts](file://apps/web-tdesign/src/router/routes/index.ts)
- [apps/web-tdesign/src/layouts/index.ts](file://apps/web-tdesign/src/layouts/index.ts)
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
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
本文件面向基于 TDesign 1.18.5 的 web-tdesign 应用实例，系统性梳理其应用架构、项目结构、依赖与构建流程；深入解析 TDesign 组件体系、设计语言与品牌规范在项目中的落地方式；阐述配置管理、路由守卫与权限控制机制；说明主题定制能力与组件扩展方法；并提供实际使用示例与企业级应用开发实践建议。

## 项目结构
web-tdesign 作为多应用模板中的一个子应用，采用模块化与分层组织方式：
- 应用入口与启动：main.ts 负责初始化偏好设置与引导应用；bootstrap.ts 负责创建 Vue 实例、安装插件、注册指令、国际化与状态管理。
- 路由与守卫：router/index.ts 创建路由实例并挂载守卫；guard.ts 实现通用与权限访问守卫；routes/index.ts 聚合核心与动态路由。
- 布局与视图：layouts 提供基础布局与认证页布局；views 下按业务域划分功能页面。
- 适配层：adapter 将第三方 UI 框架（如 TDesign）的消息、通知、对话框等封装为统一适配器，便于跨框架替换。
- 配置与偏好：preferences.ts 覆盖默认偏好设置，支持命名空间隔离与运行环境区分。
- 构建与代理：vite.config.ts 使用统一的 @vben/vite-config，配置本地开发代理与构建模式。

```mermaid
graph TB
A["apps/web-tdesign/src/main.ts<br/>应用入口"] --> B["apps/web-tdesign/src/bootstrap.ts<br/>引导函数"]
B --> C["apps/web-tdesign/src/app.vue<br/>根组件与TDesign配置"]
B --> D["apps/web-tdesign/src/router/index.ts<br/>路由实例"]
D --> E["apps/web-tdesign/src/router/guard.ts<br/>路由守卫"]
D --> F["apps/web-tdesign/src/router/routes/index.ts<br/>路由聚合"]
B --> G["apps/web-tdesign/src/layouts/index.ts<br/>布局导出"]
B --> H["apps/web-tdesign/src/store/index.ts<br/>状态导出"]
B --> I["apps/web-tdesign/src/adapter/tdesign.ts<br/>消息/通知/对话框适配"]
J["apps/web-tdesign/vite.config.ts<br/>构建与代理"] -.-> D
K["apps/web-tdesign/src/preferences.ts<br/>偏好设置覆盖"] -.-> A
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/routes/index.ts:1-48](file://apps/web-tdesign/src/router/routes/index.ts#L1-L48)
- [apps/web-tdesign/src/layouts/index.ts:1-7](file://apps/web-tdesign/src/layouts/index.ts#L1-L7)
- [apps/web-tdesign/src/store/index.ts:1-2](file://apps/web-tdesign/src/store/index.ts#L1-L2)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)

## 核心组件
- 应用入口与引导
  - main.ts：初始化偏好设置（含命名空间与版本维度隔离），随后调用 bootstrap 完成应用挂载与全局 Loading 销毁。
  - bootstrap.ts：创建 Vue 应用，注册指令（权限与加载）、国际化、状态管理、路由、动效插件，最后挂载根组件。
- 根组件与 TDesign 配置
  - app.vue：通过 TDesign 的 ConfigProvider 全局注入配置，合并本地化与自定义配置；监听深色模式并写入 html 属性。
- 路由与守卫
  - router/index.ts：根据环境变量选择 history 模式，注册滚动行为与百度统计；创建守卫并重置静态路由。
  - guard.ts：实现通用守卫（进度条与页面标记）与权限守卫（令牌检查、用户信息拉取、动态路由生成、菜单与路由持久化、重定向）。
- 路由聚合
  - routes/index.ts：动态扫描 modules 下的路由模块，合并核心路由与兜底路由，形成最终路由表。
- 布局与状态
  - layouts/index.ts：懒加载基础布局与认证页布局。
  - store/index.ts：导出认证相关状态模块。
- 适配器
  - adapter/tdesign.ts：将 TDesign 的消息、通知、对话框统一封装为适配器，便于跨框架替换。

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/routes/index.ts:1-48](file://apps/web-tdesign/src/router/routes/index.ts#L1-L48)
- [apps/web-tdesign/src/layouts/index.ts:1-7](file://apps/web-tdesign/src/layouts/index.ts#L1-L7)
- [apps/web-tdesign/src/store/index.ts:1-2](file://apps/web-tdesign/src/store/index.ts#L1-L2)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 架构总览
下图展示从应用启动到路由守卫与权限控制的关键交互路径，体现 TDesign 在该应用中的集成位置与职责边界。

```mermaid
sequenceDiagram
participant Entry as "main.ts<br/>应用入口"
participant Boot as "bootstrap.ts<br/>引导函数"
participant App as "app.vue<br/>根组件"
participant Router as "router/index.ts<br/>路由实例"
participant Guard as "guard.ts<br/>路由守卫"
participant Routes as "routes/index.ts<br/>路由聚合"
participant Adapter as "adapter/tdesign.ts<br/>消息/通知/对话框"
Entry->>Boot : 初始化偏好设置并调用 bootstrap
Boot->>App : 创建并挂载根组件
Boot->>Router : 安装路由与守卫
Router->>Guard : 注册通用与权限守卫
Guard->>Routes : 读取核心与动态路由
Guard->>Adapter : 加载菜单时提示加载状态
Note over App,Router : TDesign ConfigProvider 全局配置生效
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/routes/index.ts:1-48](file://apps/web-tdesign/src/router/routes/index.ts#L1-L48)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 详细组件分析

### 应用入口与引导流程
- 命名空间与偏好设置：通过命名空间将不同版本/环境的配置与缓存隔离，避免键冲突。
- 异步引导：先初始化偏好设置，再异步加载并执行 bootstrap，确保全局配置可用后再挂载应用。
- 插件与指令：注册权限指令、加载指令、国际化、状态管理、动效插件与路由，最后挂载根组件并移除全局 Loading。

```mermaid
flowchart TD
Start(["应用启动"]) --> InitPref["初始化偏好设置<br/>命名空间/版本/环境"]
InitPref --> Bootstrap["调用引导函数 bootstrap"]
Bootstrap --> CreateApp["创建Vue应用"]
CreateApp --> RegisterPlugins["注册指令/国际化/状态/路由/动效"]
RegisterPlugins --> Mount["挂载根组件"]
Mount --> Done(["应用就绪"])
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)

### 根组件与 TDesign 全局配置
- 深色模式：监听深色模式状态，写入 html 属性，驱动 TDesign 主题切换。
- 全局配置：通过 ConfigProvider 合并本地化与自定义配置，统一日历、表格、分页等组件的全局行为。

```mermaid
flowchart TD
WatchDark["监听深色模式"] --> SetAttr["设置 html 属性 theme-mode"]
MergeCfg["合并本地化与自定义配置"] --> Provider["ConfigProvider 注入全局配置"]
Provider --> Render["渲染 RouterView"]
```

图表来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)

章节来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)

### 路由与权限控制
- 路由历史模式：根据环境变量选择 hash 或 HTML5 history。
- 通用守卫：记录页面加载状态，按需开启进度条。
- 权限守卫：
  - 核心路由放行（如登录页）。
  - 无令牌且未忽略访问则重定向至登录页并携带 redirect。
  - 已登录但未生成动态路由时，拉取用户信息与角色，生成可访问菜单与路由，持久化并重定向至目标页。
  - 字典数据异步预加载，不阻塞主流程。

```mermaid
flowchart TD
Enter(["进入路由"]) --> Core{"核心路由?"}
Core --> |是| LoginCheck{"登录且已存在令牌?"}
LoginCheck --> |是| RedirectHome["重定向首页或用户首页"]
LoginCheck --> |否| Allow["放行"]
Core --> |否| Token{"存在访问令牌?"}
Token --> |否| Ignore{"忽略访问?"}
Ignore --> |是| Allow
Ignore --> |否| ToLogin["重定向登录并携带 redirect"]
Token --> |是| Checked{"已生成动态路由?"}
Checked --> |是| Allow
Checked --> |否| LoadUser["加载用户信息与角色"]
LoadUser --> GenAccess["生成可访问菜单与路由"]
GenAccess --> Persist["持久化菜单/路由/令牌状态"]
Persist --> Redirect["计算重定向路径并替换"]
```

图表来源
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/router/routes/index.ts:1-48](file://apps/web-tdesign/src/router/routes/index.ts#L1-L48)

章节来源
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/router/routes/index.ts:1-48](file://apps/web-tdesign/src/router/routes/index.ts#L1-L48)

### 配置管理与偏好设置
- 偏好覆盖：仅覆盖项目所需配置项，其余使用默认值，降低维护成本。
- 运行模式：支持后端路由模式、应用名称、刷新令牌开关、页脚与版权信息等。
- 命名空间：结合版本与环境生成唯一命名空间，隔离存储与配置。

章节来源
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)

### 构建与开发代理
- 构建脚本：提供开发、生产、分析模式构建命令。
- 开发代理：将 /admin-api 请求代理至本地后端服务，支持 WebSocket。

章节来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

### TDesign 组件体系与品牌规范
- 组件库：使用 tdesign-vue-next@catalog:，引入全局样式与按需组件。
- 设计语言：通过 ConfigProvider 注入全局配置，统一组件风格；结合本地化 zh_CN 与自定义配置。
- 品牌规范：通过偏好设置与命名空间实现品牌信息与版本隔离，避免跨项目污染。

章节来源
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)

### 主题定制与组件扩展
- 主题定制：通过 ConfigProvider 的 global-config 注入主题相关配置，结合深色模式属性驱动切换。
- 组件扩展：在 adapter 层对消息、通知、对话框进行统一封装，便于替换为其他 UI 框架或二次封装。

章节来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

### 实际使用示例与最佳实践
- 使用消息/通知/对话框：通过 adapter/tdesign 导出的适配器调用，保持跨框架一致性。
- 动态路由与权限：在权限守卫中生成可访问路由与菜单，避免硬编码；利用 ignoreAccess 允许部分页面绕过权限。
- 国际化与标题：结合 i18n 与偏好设置动态更新页面标题，提升用户体验。
- 构建与部署：使用统一的构建脚本与代理配置，确保开发与生产一致。

章节来源
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)

## 依赖分析
- 应用依赖：集中于 @vben 系列包与 tdesign-vue-next，通过 workspace:* 与 catalog: 管理版本与依赖范围。
- 构建工具：使用 @vben/vite-config，统一开发体验与构建参数。
- 第三方库：包含 cropperjs、dayjs、es-toolkit、pinia、tinymce 等，满足图片裁剪、日期处理、工具集、状态管理与富文本编辑需求。

```mermaid
graph LR
Pkg["apps/web-tdesign/package.json<br/>依赖声明"] --> TDesign["tdesign-vue-next"]
Pkg --> Vben["@vben/* 工作区包"]
Pkg --> Vue["vue / vue-router / pinia"]
Pkg --> Utils["dayjs / es-toolkit / cropperjs / tinymce"]
Vite["apps/web-tdesign/vite.config.ts<br/>构建配置"] --> Pkg
```

图表来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

章节来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

## 性能考虑
- 路由懒加载：通过 import.meta.glob 动态聚合路由模块，减少首屏体积。
- 异步加载：用户信息与字典数据异步加载，避免阻塞主流程。
- 进度条与页面标记：仅对首次加载页面启用进度条，降低重复渲染开销。
- 全局样式按需引入：仅引入必要样式，避免全量引入导致体积膨胀。

## 故障排查指南
- 登录后无法跳转：检查权限守卫中 redirect 参数与默认首页配置，确认 ignoreAccess 使用是否正确。
- 深色模式不生效：确认 app.vue 中深色模式监听与 html 属性写入逻辑，检查主题资源是否正确引入。
- 代理请求失败：核对 vite.config.ts 中 /admin-api 代理规则与目标地址，确认端口与路径匹配。
- 构建异常：检查 package.json 中脚本与 @vben/vite-config 版本，清理缓存后重试。

章节来源
- [apps/web-tdesign/src/router/guard.ts:1-156](file://apps/web-tdesign/src/router/guard.ts#L1-L156)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)

## 结论
web-tdesign 以 TDesign 为核心 UI 框架，结合统一的引导流程、路由守卫与权限控制、偏好设置与命名空间隔离，构建了可扩展、可维护的企业级前端应用骨架。通过适配器层抽象消息/通知/对话框，进一步增强了框架替换与二次封装的灵活性。建议在实际项目中遵循“最小覆盖”原则配置偏好设置，合理使用 ignoreAccess 与动态路由，持续优化首屏与交互性能。

## 附录
- 术语
  - 偏好设置：贯穿应用的配置集合，支持命名空间隔离与默认值回退。
  - 适配器：对第三方 UI 框架能力的统一封装，便于替换与扩展。
  - 动态路由：基于用户角色与权限生成的路由集合，避免硬编码。
- 参考路径
  - 应用入口与引导：[apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)，[apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
  - 根组件与 TDesign 配置：[apps/web-tdesign/src/app.vue](file://apps/web-tdesign/src/app.vue)
  - 路由与守卫：[apps/web-tdesign/src/router/index.ts](file://apps/web-tdesign/src/router/index.ts)，[apps/web-tdesign/src/router/guard.ts](file://apps/web-tdesign/src/router/guard.ts)，[apps/web-tdesign/src/router/routes/index.ts](file://apps/web-tdesign/src/router/routes/index.ts)
  - 布局与状态：[apps/web-tdesign/src/layouts/index.ts](file://apps/web-tdesign/src/layouts/index.ts)，[apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
  - 适配器与构建：[apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)，[apps/web-tdesign/vite.config.ts](file://apps/web-tdesign/vite.config.ts)，[apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)