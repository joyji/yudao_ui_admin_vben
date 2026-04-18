# TDesign 组件使用

<cite>
**本文引用的文件**
- [apps/web-tdesign/package.json](file://apps/web-tdesign/package.json)
- [apps/web-tdesign/src/main.ts](file://apps/web-tdesign/src/main.ts)
- [apps/web-tdesign/src/app.vue](file://apps/web-tdesign/src/app.vue)
- [apps/web-tdesign/src/bootstrap.ts](file://apps/web-tdesign/src/bootstrap.ts)
- [apps/web-tdesign/src/adapter/tdesign.ts](file://apps/web-tdesign/src/adapter/tdesign.ts)
- [apps/web-tdesign/src/preferences.ts](file://apps/web-tdesign/src/preferences.ts)
- [apps/web-tdesign/vite.config.ts](file://apps/web-tdesign/vite.config.ts)
- [apps/web-tdesign/src/router/index.ts](file://apps/web-tdesign/src/router/index.ts)
- [apps/web-tdesign/src/layouts/basic.vue](file://apps/web-tdesign/src/layouts/basic.vue)
- [apps/web-tdesign/src/locales/index.ts](file://apps/web-tdesign/src/locales/index.ts)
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
本文件面向在 web-tdesign 应用中使用 TDesign 1.x 组件的开发者，系统梳理项目如何集成与使用 TDesign 组件库，涵盖基础配置、主题与国际化、插槽与事件、样式覆盖与响应式设计、性能优化、无障碍与跨浏览器兼容等要点。文档同时给出关键流程的时序与类图，帮助快速理解组件在项目中的组织方式与调用路径。

## 项目结构
web-tdesign 是基于 Vue 3 的前端应用，采用 Vite 构建，通过统一的引导流程初始化应用、注册指令与插件、挂载路由与状态管理，并在根组件中集中注入 TDesign 的全局配置（如语言包与主题）。项目还提供了对 TDesign 插件（消息、通知、对话框）的适配导出，便于在业务层直接使用。

```mermaid
graph TB
A["入口 main.ts<br/>初始化偏好与启动应用"] --> B["引导 bootstrap.ts<br/>创建应用/注册指令/插件/路由"]
B --> C["根组件 app.vue<br/>ConfigProvider 全局配置"]
C --> D["布局 basic.vue<br/>用户下拉/通知/锁屏等"]
B --> E["路由 router/index.ts<br/>历史模式/滚动行为/守卫"]
B --> F["适配器 adapter/tdesign.ts<br/>导出 TDesign 插件别名"]
B --> G["国际化 locales/index.ts<br/>加载第三方语言包"]
B --> H["构建配置 vite.config.ts<br/>开发服务器/代理"]
```

图表来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/layouts/basic.vue:1-207](file://apps/web-tdesign/src/layouts/basic.vue#L1-L207)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/locales/index.ts:1-78](file://apps/web-tdesign/src/locales/index.ts#L1-L78)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

章节来源
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/layouts/basic.vue:1-207](file://apps/web-tdesign/src/layouts/basic.vue#L1-L207)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/locales/index.ts:1-78](file://apps/web-tdesign/src/locales/index.ts#L1-L78)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)

## 核心组件
- 根组件与全局配置
  - 根组件通过 ConfigProvider 注入全局配置，包含日历、表格、分页等组件的默认行为，同时合并本地化语言包，确保组件文案符合当前语言环境。
  - 主题切换：通过监听深色模式偏好，动态设置 html 属性以驱动 TDesign 暗色主题生效。
- 布局组件
  - 基础布局 basic.vue 提供用户下拉菜单、通知面板、锁屏、登录过期弹窗等插槽位，便于在业务页面中组合使用。
- 插件适配
  - 通过 adapter/tdesign.ts 将 TDesign 的消息、通知、对话框插件统一封装导出，业务层可直接按需引入使用。
- 国际化与第三方语言包
  - 项目在国际化模块中加载 TDesign 语言包与 dayjs 语言包，保证日期选择器、分页等组件的本地化显示。

章节来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/layouts/basic.vue:1-207](file://apps/web-tdesign/src/layouts/basic.vue#L1-L207)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/locales/index.ts:1-78](file://apps/web-tdesign/src/locales/index.ts#L1-L78)

## 架构总览
下图展示了应用启动到页面渲染的关键流程，以及 TDesign 组件在其中的位置与交互关系。

```mermaid
sequenceDiagram
participant Boot as "引导 bootstrap.ts"
participant App as "根组件 app.vue"
participant Layout as "布局 basic.vue"
participant Router as "路由 router/index.ts"
participant I18n as "国际化 locales/index.ts"
participant Plugin as "适配器 adapter/tdesign.ts"
Boot->>Boot : 创建应用/注册指令/插件/路由
Boot->>I18n : 初始化国际化
Boot->>Router : 安装路由与守卫
Boot->>App : 挂载根组件
App->>App : 注入 ConfigProvider 全局配置
App->>Layout : 渲染基础布局
Layout->>Plugin : 使用消息/通知/对话框插件
Router-->>Layout : 路由变化触发页面渲染
```

图表来源
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)
- [apps/web-tdesign/src/layouts/basic.vue:1-207](file://apps/web-tdesign/src/layouts/basic.vue#L1-L207)
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)
- [apps/web-tdesign/src/locales/index.ts:1-78](file://apps/web-tdesign/src/locales/index.ts#L1-L78)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

## 详细组件分析

### 根组件与全局配置（ConfigProvider）
- 全局配置项
  - 日历、表格、分页等组件的默认行为可通过 global-config 注入，便于在应用层面统一风格与交互。
  - 语言包合并：将本地化语言包与自定义配置合并，确保组件文案与本地化一致。
- 主题模式
  - 通过监听深色模式偏好，动态设置 html 属性，使 TDesign 组件自动切换暗色主题。

```mermaid
flowchart TD
Start(["进入根组件"]) --> Watch["监听深色模式偏好"]
Watch --> SetAttr["设置 html 属性 theme-mode"]
Start --> MergeCfg["合并本地化语言包与自定义配置"]
MergeCfg --> ApplyCfg["通过 ConfigProvider 注入全局配置"]
ApplyCfg --> Render["渲染子组件"]
```

图表来源
- [apps/web-tdesign/src/app.vue:13-30](file://apps/web-tdesign/src/app.vue#L13-L30)

章节来源
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)

### 布局组件（BasicLayout 与插槽）
- 用户下拉菜单
  - 支持头像、昵称、描述与标签文本，提供登出回调。
- 通知面板
  - 支持未读角标、消息列表、清空、标记已读、删除单项、一键全部已读等事件。
- 锁屏与登录过期弹窗
  - 提供锁屏界面与登录过期提示，内嵌登录表单，提升安全与可用性。
- 插槽扩展
  - 通过具名插槽将用户下拉、通知、额外内容、锁屏等区域交由业务层自定义。

```mermaid
classDiagram
class BasicLayout {
+插槽 : "user-dropdown"
+插槽 : "notification"
+插槽 : "extra"
+插槽 : "lock-screen"
}
class UserDropdown {
+avatar
+menus
+text
+description
+tagText
+事件 : "logout"
}
class Notification {
+dot
+notifications
+事件 : "clear/read/remove/make-all"
}
BasicLayout --> UserDropdown : "渲染"
BasicLayout --> Notification : "渲染"
```

图表来源
- [apps/web-tdesign/src/layouts/basic.vue:172-206](file://apps/web-tdesign/src/layouts/basic.vue#L172-L206)

章节来源
- [apps/web-tdesign/src/layouts/basic.vue:1-207](file://apps/web-tdesign/src/layouts/basic.vue#L1-L207)

### 插件适配（Dialog/Message/Notify）
- 适配器导出
  - 将 TDesign 的对话框、消息、通知插件统一封装为别名，便于在业务层直接按需引入与调用。
- 使用建议
  - 在需要全局提示或确认的场景中优先使用插件式组件，避免重复造轮子；在复杂交互或强定制场景中可结合组件式使用。

```mermaid
sequenceDiagram
participant Biz as "业务层"
participant Adapter as "adapter/tdesign.ts"
participant TPlugin as "TDesign 插件"
Biz->>Adapter : 导入 dialog/message/notification
Adapter->>TPlugin : 暴露别名
Biz->>TPlugin : 调用插件方法
TPlugin-->>Biz : 返回结果/回调
```

图表来源
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

章节来源
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)

### 国际化与本地化
- 语言包加载
  - 应用语言包与第三方组件语言包（含 dayjs）同步加载，确保日期选择器、分页等组件文案正确。
- 默认语言与缺失警告
  - 可根据偏好设置默认语言，并在开发环境下开启缺失警告以便发现未翻译键值。

章节来源
- [apps/web-tdesign/src/locales/index.ts:1-78](file://apps/web-tdesign/src/locales/index.ts#L1-L78)

### 路由与页面渲染
- 历史模式
  - 支持 hash 与 HTML5 history 两种模式，依据环境变量动态选择。
- 滚动行为
  - 支持平滑滚动至锚点与保存位置恢复。
- 路由守卫与统计
  - 安装路由守卫与百度统计埋点，保障导航安全与数据采集。

章节来源
- [apps/web-tdesign/src/router/index.ts:1-41](file://apps/web-tdesign/src/router/index.ts#L1-L41)

## 依赖分析
- 组件库与工具
  - TDesign 组件库版本通过依赖声明引入，配合全局样式与本地化资源使用。
  - Vue 3、Vue Router、Pinia、dayjs、es-toolkit 等作为运行时与工具依赖。
- 构建与开发
  - Vite 配置提供开发服务器与代理规则，便于联调后端接口。
- 应用偏好与命名空间
  - 通过偏好系统设置命名空间与覆盖项，确保多应用或多版本隔离。

```mermaid
graph LR
Pkg["package.json 依赖声明"] --> TDesign["tdesign-vue-next"]
Pkg --> Vue["vue / vue-router / pinia"]
Pkg --> Utils["dayjs / es-toolkit / @vueuse/core"]
Vite["vite.config.ts"] --> DevServer["开发服务器/代理"]
Main["main.ts"] --> Bootstrap["bootstrap.ts"]
Bootstrap --> App["app.vue"]
App --> TDesign
```

图表来源
- [apps/web-tdesign/package.json:28-53](file://apps/web-tdesign/package.json#L28-L53)
- [apps/web-tdesign/vite.config.ts:1-21](file://apps/web-tdesign/vite.config.ts#L1-L21)
- [apps/web-tdesign/src/main.ts:1-32](file://apps/web-tdesign/src/main.ts#L1-L32)
- [apps/web-tdesign/src/bootstrap.ts:1-80](file://apps/web-tdesign/src/bootstrap.ts#L1-L80)
- [apps/web-tdesign/src/app.vue:1-37](file://apps/web-tdesign/src/app.vue#L1-L37)

章节来源
- [apps/web-tdesign/package.json:1-55](file://apps/web-tdesign/package.json#L1-L55)
- [apps/web-tdesign/src/preferences.ts:1-26](file://apps/web-tdesign/src/preferences.ts#L1-L26)

## 性能考虑
- 按需加载与懒编译
  - 对第三方语言包与组件库样式采用按需加载策略，减少首屏体积。
- 全局样式与主题
  - 仅引入必要全局样式，避免重复与冲突；通过全局配置集中管理组件默认行为，降低重复配置成本。
- 插件与组件的选择
  - 在简单提示场景使用插件式组件，在复杂交互场景使用组件式组件，平衡性能与可维护性。
- 路由与滚动
  - 合理使用滚动行为与锚点定位，避免不必要的重排与回流。

## 故障排查指南
- 深色主题不生效
  - 检查根组件是否正确监听深色模式偏好并设置 html 属性；确认全局配置中主题相关字段未被意外覆盖。
- 语言包不生效
  - 确认国际化初始化顺序与语言包加载逻辑；检查默认语言与缺失警告配置。
- 插件无法弹出
  - 确认插件别名导入是否正确；检查应用是否已完成引导与挂载。
- 路由跳转异常
  - 检查路由历史模式配置与滚动行为；确认路由守卫与统计初始化顺序。

章节来源
- [apps/web-tdesign/src/app.vue:13-30](file://apps/web-tdesign/src/app.vue#L13-L30)
- [apps/web-tdesign/src/locales/index.ts:68-78](file://apps/web-tdesign/src/locales/index.ts#L68-L78)
- [apps/web-tdesign/src/adapter/tdesign.ts:1-6](file://apps/web-tdesign/src/adapter/tdesign.ts#L1-L6)
- [apps/web-tdesign/src/router/index.ts:16-31](file://apps/web-tdesign/src/router/index.ts#L16-L31)

## 结论
web-tdesign 通过统一的引导流程、根组件的全局配置与插槽化的布局组件，为 TDesign 组件的使用提供了清晰的上下文与扩展点。配合国际化与插件适配，开发者可在保持一致性的前提下快速实现各类业务场景。建议在实际项目中遵循“插件式组件用于简单提示，组件式组件用于复杂交互”的原则，并结合全局配置与主题系统实现统一的视觉与交互体验。

## 附录
- 开发与构建
  - 开发模式、预览与类型检查脚本已在包配置中定义，可直接使用。
- 代理配置
  - 开发服务器提供后端接口代理规则，便于前后端联调。

章节来源
- [apps/web-tdesign/package.json:18-24](file://apps/web-tdesign/package.json#L18-L24)
- [apps/web-tdesign/vite.config.ts:7-17](file://apps/web-tdesign/vite.config.ts#L7-L17)