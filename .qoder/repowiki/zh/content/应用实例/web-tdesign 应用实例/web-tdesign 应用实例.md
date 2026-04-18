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
- [apps/web-tdesign/src/store/index.ts](file://apps/web-tdesign/src/store/index.ts)
- [apps/web-tdesign/src/store/auth.ts](file://apps/web-tdesign/src/store/auth.ts)
- [apps/web-tdesign/src/adapter/form.ts](file://apps/web-tdesign/src/adapter/form.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/adapter/component/index.ts](file://apps/web-tdesign/src/adapter/component/index.ts)
- [apps/web-tdesign/src/layouts/index.ts](file://apps/web-tdesign/src/layouts/index.ts)
- [apps/web-tdesign/src/components/dict-tag/index.ts](file://apps/web-tdesign/src/components/dict-tag/index.ts)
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
本文件面向希望基于 TDesign 1.x 构建企业级前端应用的开发者，系统性梳理 web-tdesign 应用实例的工程化实践与实现细节。内容涵盖项目配置、依赖管理、组件适配器设计、TDesign 特有组件使用、样式与主题配置、目录结构、路由与状态管理、以及迁移建议等。文档同时提供可视化图示与路径指引，帮助读者快速定位关键实现。

## 项目结构
web-tdesign 属于多包工作区下的一个前端应用，采用模块化组织方式，核心入口与运行时配置集中在 src 目录，构建与代理通过 Vite 配置统一管理。

```mermaid
graph TB
A["apps/web-tdesign"] --> B["src<br/>应用源码"]
A --> C["public<br/>静态资源"]
A --> D["package.json<br/>依赖与脚本"]
A --> E["vite.config.ts<br/>构建与代理"]
B --> B1["main.ts<br/>应用启动"]
B --> B2["app.vue<br/>根组件与全局配置"]
B --> B3["bootstrap.ts<br/>应用装配"]
B --> B4["preferences.ts<br/>偏好设置覆盖"]
B --> B5["router<br/>路由与守卫"]
B --> B6["store<br/>状态管理"]
B --> B7["adapter<br/>组件与表单适配器"]
B --> B8["layouts<br/>布局组件导出"]
B --> B9["components<br/>通用组件封装"]
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/store/index.ts:1-2](file://apps/web-tdesign/src/store/index.ts#L1-L2)
- [apps/web-tdesign/src/adapter/component/index.ts:1-230](file://apps/web-tdesign/src/adapter/component/index.ts#L1-L230)
- [apps/web-tdesign/src/layouts/index.ts:1-7](file://apps/web-tdesign/src/layouts/index.ts#L1-L7)
- [apps/web-tdesign/src/components/dict-tag/index.ts:1-2](file://apps/web-tdesign/src/components/dict-tag/index.ts#L1-L2)

章节来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

## 核心组件
- 应用启动与偏好设置
  - 应用在启动阶段通过偏好设置初始化命名空间与覆盖项，并在引导完成后挂载根组件，最后移除全局 loading。
  - 偏好设置覆盖项包括访问模式、应用名称、刷新令牌开关、页脚与版权信息等。
- 全局配置与主题
  - 根组件通过 TDesign 的 ConfigProvider 注入全局配置，合并本地化配置与自定义配置；同时监听深色模式变化，动态设置 html 属性以驱动主题切换。
- 路由与守卫
  - 路由支持 hash 与 history 模式，具备滚动行为与静态路由重置能力；集成路由守卫与百度统计。
- 状态管理
  - 使用 Pinia 管理认证与用户信息，提供登录、登出、获取权限信息等方法；支持登录态与刷新令牌策略。
- 组件与表单适配器
  - 统一注册 TDesign 组件为通用表单组件，适配 v-model 命名差异（如 checked/value/fileList），并提供默认占位符、按钮变体等增强。
  - 对话框、消息与通知通过 TDesign 插件统一接入，便于跨模块复用。

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/adapter/form.ts:1-50](file://apps/web-tdesign/src/adapter/form.ts#L1-L50)
- [apps/web-tdesign/src/adapter/component/index.ts:1-230](file://apps/web-tdesign/src/adapter/component/index.ts#L1-L230)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 架构总览
下图展示了应用从启动到运行的关键流程：偏好设置初始化 → 组件与表单适配器注册 → 国际化与状态管理装配 → 路由安装与守卫 → 挂载根组件。

```mermaid
sequenceDiagram
participant Boot as "main.ts"
participant Pref as "preferences.ts"
participant Bootstrap as "bootstrap.ts"
participant Adapter as "adapter/*"
participant I18n as "locales"
participant Store as "store/*"
participant Router as "router/index.ts"
participant App as "app.vue"
Boot->>Pref : 初始化偏好设置(命名空间/覆盖项)
Boot->>Bootstrap : 调用引导函数
Bootstrap->>Adapter : 注册组件与表单适配器
Bootstrap->>I18n : 初始化国际化
Bootstrap->>Store : 初始化状态管理(命名空间)
Bootstrap->>Router : 安装路由与守卫
Bootstrap->>App : 创建并挂载根实例
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)

## 详细组件分析

### 组件适配器设计
- 适配器职责
  - 将 TDesign 组件映射为通用表单组件，统一 v-model 命名、默认占位符、事件与属性。
  - 提供按钮变体（主按钮/默认按钮）、日期范围选择器默认值、图标选择器等增强组件。
  - 将组件注册至全局共享状态，供表单、弹窗、抽屉等复用。
- 关键实现要点
  - 异步按需加载 TDesign 组件，降低首屏体积。
  - 通过高阶组件包装默认占位符，提升用户体验。
  - 定义消息提示接口，统一通知风格。

```mermaid
classDiagram
class ComponentAdapter {
+initComponentAdapter()
+setComponents(map)
+defineMessage(map)
}
class TDesignComponents {
+AutoComplete
+Button
+Checkbox
+CheckboxGroup
+DatePicker
+Divider
+Input
+InputNumber
+Radio
+RadioGroup
+RangePicker
+Rate
+Select
+Space
+Switch
+Textarea
+TimePicker
+TreeSelect
+Upload
}
class EnhancedComponents {
+DefaultButton
+PrimaryButton
+IconPicker
}
class GlobalShareState {
+setComponents(map)
+defineMessage(map)
}
ComponentAdapter --> TDesignComponents : "注册"
ComponentAdapter --> EnhancedComponents : "增强"
ComponentAdapter --> GlobalShareState : "写入"
```

图表来源
- [apps/web-tdesign/src/adapter/component/index.ts:1-230](file://apps/web-tdesign/src/adapter/component/index.ts#L1-L230)

章节来源
- [apps/web-tdesign/src/adapter/component/index.ts:1-230](file://apps/web-tdesign/src/adapter/component/index.ts#L1-L230)

### 表单适配器与规则
- 表单适配器
  - 统一基础模型属性名与部分组件的 v-model 映射（如 checked/value/fileList）。
  - 定义国际化校验规则（必填、选择必填），结合本地化文本返回错误提示。
- 使用建议
  - 在表单 schema 中直接使用适配器提供的组件类型，减少重复配置。
  - 需要自定义校验时，优先扩展适配器中的规则定义。

```mermaid
flowchart TD
Start(["进入表单初始化"]) --> Setup["setupVbenForm(config)"]
Setup --> ModelMap["配置v-model映射"]
Setup --> Rules["定义国际化校验规则"]
Rules --> Ready(["完成适配"])
```

图表来源
- [apps/web-tdesign/src/adapter/form.ts:1-50](file://apps/web-tdesign/src/adapter/form.ts#L1-L50)

章节来源
- [apps/web-tdesign/src/adapter/form.ts:1-50](file://apps/web-tdesign/src/adapter/form.ts#L1-L50)

### 认证与状态管理
- 认证流程
  - 支持多种登录方式（用户名、手机、社交、注册），统一获取 token 并拉取用户信息与权限。
  - 登录成功后根据用户主页或偏好设置跳转，失败时保持加载状态并提示。
  - 登出时调用后端接口清理会话，重置所有状态并跳转登录页。
- 状态设计
  - 使用 Pinia 管理登录态、用户信息、角色与权限菜单，提供查询与重置方法。

```mermaid
sequenceDiagram
participant View as "登录视图"
participant Store as "useAuthStore"
participant API as "认证接口"
participant Access as "accessStore"
participant User as "userStore"
participant Router as "vue-router"
View->>Store : 触发登录(type, params)
Store->>API : 发起登录请求
API-->>Store : 返回{accessToken, refreshToken}
Store->>Access : 存储token
Store->>API : 拉取用户信息与权限
API-->>Store : 权限信息
Store->>User : 写入用户/角色/权限
Store->>Router : 跳转首页或指定路由
Store-->>View : 返回结果
```

图表来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)

章节来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)

### 路由与守卫
- 路由特性
  - 支持 hash 与 history 模式，滚动行为支持锚点平滑滚动与历史位置恢复。
  - 提供静态路由重置能力，便于权限变更后刷新路由。
- 集成能力
  - 安装路由守卫与百度统计埋点，保障安全与可观测性。

章节来源
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)

### 主题与样式配置
- 主题切换
  - 通过监听深色模式偏好，动态设置 html 属性，配合 CSS 变量实现主题切换。
- 全局配置
  - 使用 TDesign ConfigProvider 注入全局配置，合并本地化与自定义配置对象。
- 样式引入
  - 在引导阶段引入 TDesign 全局样式，确保组件基础样式一致。

章节来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)

### 布局与页面组织
- 布局导出
  - 提供基础布局与登录页布局的懒加载导出，便于路由按需加载。
- 页面组织
  - views 下按业务域划分页面，_core 为公共区域，便于复用与维护。

章节来源
- [apps/web-tdesign/src/layouts/index.ts:1-7](file://apps/web-tdesign/src/layouts/index.ts#L1-L7)

### 通用组件封装
- 字典标签组件
  - 提供字典标签组件的统一导出，便于在表格与表单中展示枚举值。

章节来源
- [apps/web-tdesign/src/components/dict-tag/index.ts:1-2](file://apps/web-tdesign/src/components/dict-tag/index.ts#L1-L2)

## 依赖关系分析
- 应用层依赖
  - 依赖 TDesign Vue Next 组件库、Vue 生态、Pinia、Vue Router、dayjs、cropperjs、@tinymce/tinymce-vue 等。
  - 通过工作区依赖聚合内部包（@vben/*），实现跨应用共享。
- 构建与代理
  - 使用 @vben/vite-config 定义开发服务器代理，将 /admin-api 请求转发至本地后端服务。

```mermaid
graph LR
Pkg["apps/web-tdesign/package.json"] --> TDesign["tdesign-vue-next"]
Pkg --> Vue["vue"]
Pkg --> Router["vue-router"]
Pkg --> Pinia["pinia"]
Pkg --> Dayjs["dayjs"]
Pkg --> Cropper["cropperjs"]
Pkg --> TinyMCE["@tinymce/tinymce-vue"]
Pkg --> VbenPkgs["@vben/* 工作区包"]
Vite["vite.config.ts"] --> Proxy["代理/admin-api -> 本地后端"]
```

图表来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

章节来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

## 性能考虑
- 组件按需加载
  - 适配器中对 TDesign 组件采用异步加载，减少首屏体积，提升启动速度。
- 样式按需引入
  - 引入 TDesign 全局样式，避免重复引入导致的体积膨胀。
- 路由懒加载
  - 布局与页面采用懒加载导入，结合路由守卫与权限控制，优化页面切换体验。
- 缓存与命名空间
  - 偏好设置使用命名空间隔离不同版本与环境的数据，避免缓存污染。

章节来源
- [apps/web-tdesign/src/adapter/component/index.ts:1-230](file://apps/web-tdesign/src/adapter/component/index.ts#L1-L230)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)

## 故障排查指南
- 登录无响应或跳转异常
  - 检查认证接口返回的 token 与用户信息是否正确写入状态管理；确认路由跳转逻辑与用户主页配置。
- 深色主题不生效
  - 确认偏好设置中的深色模式开关与根组件的主题监听逻辑；检查 HTML 属性是否正确设置。
- 表单校验不显示国际化文案
  - 检查适配器中的国际化规则定义与本地化资源是否正确加载。
- 代理请求失败
  - 核对 vite 代理配置与后端服务地址，确认端口与路径重写规则。

章节来源
- [apps/web-tdesign/src/store/auth.ts:1-161](file://apps/web-tdesign/src/store/auth.ts#L1-L161)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/adapter/form.ts:1-50](file://apps/web-tdesign/src/adapter/form.ts#L1-L50)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

## 结论
web-tdesign 应用实例以 TDesign 1.x 为核心，结合统一的组件与表单适配器、完善的偏好设置与主题体系、清晰的路由与状态管理，形成了一套可扩展的企业级前端工程化方案。通过异步组件加载、按需引入样式与代理配置，兼顾了性能与开发体验。建议在实际项目中遵循本文档的目录与实现规范，逐步扩展业务页面与组件库。

## 附录
- 设计语言与组件使用建议
  - 使用统一的组件类型与 v-model 映射，减少重复配置。
  - 通过增强组件（如主按钮、默认按钮、图标选择器）提升交互一致性。
  - 在表单中优先使用适配器提供的规则与占位符，保证国际化与可用性。
- 迁移建议
  - 从旧版本升级时，优先对比组件适配器中的 v-model 映射与事件名，确保兼容性。
  - 若引入新组件库，建议新增适配器文件，保持统一的组件抽象层。
  - 偏好设置变更后，清理浏览器缓存以确保新配置生效。