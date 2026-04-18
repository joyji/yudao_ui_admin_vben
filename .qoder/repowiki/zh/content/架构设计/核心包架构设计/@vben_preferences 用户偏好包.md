# @vben/preferences 用户偏好包

<cite>
**本文引用的文件**
- [packages/preferences/src/index.ts](file://packages/preferences/src/index.ts)
- [packages/preferences/package.json](file://packages/preferences/package.json)
- [packages/@core/preferences/src/preferences.ts](file://packages/@core/preferences/src/preferences.ts)
- [packages/@core/preferences/src/types.ts](file://packages/@core/preferences/src/types.ts)
- [packages/@core/preferences/src/config.ts](file://packages/@core/preferences/src/config.ts)
- [packages/@core/preferences/src/update-css-variables.ts](file://packages/@core/preferences/src/update-css-variables.ts)
- [packages/@core/base/shared/src/cache/storage-manager.ts](file://packages/@core/base/shared/src/cache/storage-manager.ts)
- [apps/web-antd/src/preferences.ts](file://apps/web-antd/src/preferences.ts)
- [apps/web-antd/src/main.ts](file://apps/web-antd/src/main.ts)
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
本文件面向 @vben/preferences 用户偏好包，系统性阐述其存储与管理机制，涵盖主题偏好、布局偏好、语言偏好、功能偏好等维度；详解持久化策略与同步机制；说明偏好响应式更新与全局生效范围；给出扩展自定义偏好与验证机制的实践；并提供最佳实践与用户体验优化建议。

## 项目结构
- 包装层入口导出：通过 @vben/preferences 对外暴露统一接口，并透传 @vben-core/preferences 的能力。
- 核心偏好管理：@vben-core/preferences 提供 PreferenceManager 实例，负责偏好初始化、更新、持久化、响应式联动与系统偏好监听。
- 应用层覆盖：各应用通过 defineOverridesPreferences 定义覆盖项，结合命名空间实现多项目隔离。
- 存储层：基于 StorageManager 封装 localStorage/sessionStorage，支持键前缀与过期清理。

```mermaid
graph TB
subgraph "应用层"
APP["应用入口<br/>apps/web-antd/src/main.ts"]
OVR["覆盖配置<br/>apps/web-antd/src/preferences.ts"]
end
subgraph "包装层"
PKG["@vben/preferences<br/>packages/preferences/src/index.ts"]
end
subgraph "核心偏好"
PM["PreferenceManager<br/>packages/@core/preferences/src/preferences.ts"]
TYPES["类型定义<br/>packages/@core/preferences/src/types.ts"]
CFG["默认偏好<br/>packages/@core/preferences/src/config.ts"]
CSS["CSS变量更新<br/>packages/@core/preferences/src/update-css-variables.ts"]
end
subgraph "存储层"
SM["StorageManager<br/>packages/@core/base/shared/src/cache/storage-manager.ts"]
end
APP --> OVR
APP --> PKG
PKG --> PM
PM --> SM
PM --> CSS
PM --> TYPES
PM --> CFG
```

图表来源
- [packages/preferences/src/index.ts:1-18](file://packages/preferences/src/index.ts#L1-L18)
- [packages/@core/preferences/src/preferences.ts:25-230](file://packages/@core/preferences/src/preferences.ts#L25-L230)
- [packages/@core/preferences/src/types.ts:19-349](file://packages/@core/preferences/src/types.ts#L19-L349)
- [packages/@core/preferences/src/config.ts:3-148](file://packages/@core/preferences/src/config.ts#L3-L148)
- [packages/@core/preferences/src/update-css-variables.ts:12-129](file://packages/@core/preferences/src/update-css-variables.ts#L12-L129)
- [packages/@core/base/shared/src/cache/storage-manager.ts:13-116](file://packages/@core/base/shared/src/cache/storage-manager.ts#L13-L116)
- [apps/web-antd/src/main.ts:9-29](file://apps/web-antd/src/main.ts#L9-L29)
- [apps/web-antd/src/preferences.ts:8-77](file://apps/web-antd/src/preferences.ts#L8-L77)

章节来源
- [packages/preferences/src/index.ts:1-18](file://packages/preferences/src/index.ts#L1-L18)
- [packages/preferences/package.json:16-25](file://packages/preferences/package.json#L16-L25)
- [apps/web-antd/src/main.ts:9-29](file://apps/web-antd/src/main.ts#L9-L29)
- [apps/web-antd/src/preferences.ts:8-77](file://apps/web-antd/src/preferences.ts#L8-L77)

## 核心组件
- 包装层导出：对外提供 initPreferences、getPreferences、updatePreferences、resetPreferences、clearCache 等方法，并透传类型与常量。
- PreferenceManager：偏好状态管理核心，负责初始化、合并覆盖、响应式更新、持久化、系统偏好监听、平台标识注入、颜色模式切换等。
- 类型与默认值：定义完整的偏好模型与默认值集合，确保强类型约束与一致的默认行为。
- CSS 变量更新：根据主题与视觉参数动态更新 CSS 变量，实现主题与尺寸的即时生效。
- 存储管理：封装本地/会话存储，支持键前缀隔离与过期清理，保障多项目与多版本的偏好隔离。

章节来源
- [packages/@core/preferences/src/preferences.ts:25-230](file://packages/@core/preferences/src/preferences.ts#L25-L230)
- [packages/@core/preferences/src/types.ts:19-349](file://packages/@core/preferences/src/types.ts#L19-L349)
- [packages/@core/preferences/src/config.ts:3-148](file://packages/@core/preferences/src/config.ts#L3-L148)
- [packages/@core/preferences/src/update-css-variables.ts:12-129](file://packages/@core/preferences/src/update-css-variables.ts#L12-L129)
- [packages/@core/base/shared/src/cache/storage-manager.ts:13-116](file://packages/@core/base/shared/src/cache/storage-manager.ts#L13-L116)

## 架构总览
偏好系统采用“应用层覆盖 + 核心偏好管理 + 存储层”的分层设计。应用通过命名空间隔离各自偏好，核心偏好管理器负责合并默认值与覆盖值、持久化与响应式更新，并在必要时触发 UI 层面的样式变更。

```mermaid
sequenceDiagram
participant App as "应用入口"
participant Overrides as "覆盖配置"
participant Pkg as "@vben/preferences"
participant PM as "PreferenceManager"
participant Store as "StorageManager"
participant CSS as "CSS变量更新"
App->>Overrides : 读取覆盖配置
App->>Pkg : 调用 initPreferences({namespace, overrides})
Pkg->>PM : initPreferences(options)
PM->>Store : 初始化带前缀的存储
PM->>PM : 合并默认值与覆盖值
PM->>Store : 读取缓存并合并
PM->>PM : updatePreferences(合并结果)
PM->>CSS : 根据主题/尺寸更新CSS变量
PM->>Store : 防抖写入缓存
PM->>PM : setupWatcher() 监听系统偏好
PM-->>App : 初始化完成
```

图表来源
- [apps/web-antd/src/main.ts:9-29](file://apps/web-antd/src/main.ts#L9-L29)
- [apps/web-antd/src/preferences.ts:8-77](file://apps/web-antd/src/preferences.ts#L8-L77)
- [packages/preferences/src/index.ts:11-15](file://packages/preferences/src/index.ts#L11-L15)
- [packages/@core/preferences/src/preferences.ts:70-100](file://packages/@core/preferences/src/preferences.ts#L70-L100)
- [packages/@core/preferences/src/preferences.ts:165-177](file://packages/@core/preferences/src/preferences.ts#L165-L177)
- [packages/@core/preferences/src/preferences.ts:182-217](file://packages/@core/preferences/src/preferences.ts#L182-L217)
- [packages/@core/preferences/src/update-css-variables.ts:12-82](file://packages/@core/preferences/src/update-css-variables.ts#L12-L82)

## 详细组件分析

### PreferenceManager 组件
- 职责边界
  - 初始化：支持命名空间隔离、覆盖合并、缓存加载与合并、首次更新、系统偏好监听、平台标识注入。
  - 更新：深度合并更新、按需触发 CSS 变量与颜色模式更新、防抖持久化。
  - 重置：回退到初始覆盖+默认值组合。
  - 清理：清除命名空间下的全部偏好缓存。
- 关键流程
  - 初始化合并顺序：覆盖值 → 默认值；缓存值 → 初始值 → 默认值。
  - 更新触发条件：主题/尺寸变更触发 CSS 变量更新；颜色模式变更触发 DOM 类切换。
  - 监听系统偏好：移动端断点、系统深色模式跟随。

```mermaid
classDiagram
class PreferenceManager {
-cache : StorageManager
-debouncedSave(preference)
-initialPreferences : Preferences
-isInitialized : boolean
-state : Preferences
+initPreferences(options)
+getPreferences()
+getInitialPreferences()
+updatePreferences(updates)
+resetPreferences()
+clearCache()
-loadFromCache()
-saveToCache(preference)
-setupWatcher()
-handleUpdates(updates)
-updateColorMode(preference)
-initPlatform()
}
class StorageManager {
-prefix : string
-storage : Storage
+constructor(options)
+getItem(key, default)
+setItem(key, value, ttl)
+removeItem(key)
+clear()
+clearExpiredItems()
}
PreferenceManager --> StorageManager : "使用"
```

图表来源
- [packages/@core/preferences/src/preferences.ts:25-230](file://packages/@core/preferences/src/preferences.ts#L25-L230)
- [packages/@core/base/shared/src/cache/storage-manager.ts:13-116](file://packages/@core/base/shared/src/cache/storage-manager.ts#L13-L116)

章节来源
- [packages/@core/preferences/src/preferences.ts:25-230](file://packages/@core/preferences/src/preferences.ts#L25-L230)

### 偏好模型与默认值
- 偏好模型包含：全局应用、面包屑、版权、底栏、顶栏、Logo、导航、快捷键、侧边栏、标签页、主题、过渡动画、功能部件等。
- 默认值集中于 config.ts，确保新字段具备合理默认，避免运行时缺省导致的异常。
- 类型定义位于 types.ts，覆盖所有枚举与联合类型，保证编译期安全。

章节来源
- [packages/@core/preferences/src/types.ts:19-349](file://packages/@core/preferences/src/types.ts#L19-L349)
- [packages/@core/preferences/src/config.ts:3-148](file://packages/@core/preferences/src/config.ts#L3-L148)

### CSS 变量与主题更新
- 主题模式：根据 mode 自动切换 dark 类与 data-theme，支持自动跟随系统深色。
- 内置主题与主色：内置主题类型与主色、成功色、警告色、破坏色映射为 CSS 变量。
- 视觉参数：圆角 radius 与基础字号 fontSize 动态写入 CSS 变量，影响全局样式。
- 颜色模式：色弱与灰色模式通过 DOM 类切换实现。

```mermaid
flowchart TD
Start(["更新偏好"]) --> CheckTheme["检测主题相关字段"]
CheckTheme --> ModeChange{"mode 发生变化？"}
ModeChange --> |是| ToggleDark["切换 dark 类与 data-theme"]
ModeChange --> |否| SkipMode["跳过主题类切换"]
CheckTheme --> ColorPrimary{"主色/辅助色存在？"}
ColorPrimary --> |是| GenVars["生成颜色变量映射"]
ColorPrimary --> |否| SkipColors["跳过颜色变量更新"]
CheckTheme --> Radius{"radius 发生变化？"}
Radius --> |是| SetRadius["设置 --radius"]
Radius --> |否| SkipRadius["跳过圆角更新"]
CheckTheme --> FontSize{"fontSize 发生变化？"}
FontSize --> |是| SetFontSize["设置 --font-size-base 与菜单字号"]
FontSize --> |否| SkipFontSize["跳过字号更新"]
ToggleDark --> End(["完成"])
SkipMode --> End
GenVars --> End
SkipColors --> End
SetRadius --> End
SkipRadius --> End
SetFontSize --> End
SkipFontSize --> End
```

图表来源
- [packages/@core/preferences/src/update-css-variables.ts:12-82](file://packages/@core/preferences/src/update-css-variables.ts#L12-L82)
- [packages/@core/preferences/src/update-css-variables.ts:88-119](file://packages/@core/preferences/src/update-css-variables.ts#L88-L119)

章节来源
- [packages/@core/preferences/src/update-css-variables.ts:12-129](file://packages/@core/preferences/src/update-css-variables.ts#L12-L129)

### 存储与持久化
- 键前缀：通过命名空间前缀隔离不同应用与版本的偏好数据。
- 多键分离：主偏好、语言、主题模式分别持久化，便于按需读取。
- 防抖写入：对频繁更新进行防抖，降低存储压力。
- 过期清理：支持 TTL 与过期项清理，避免脏数据污染。

章节来源
- [packages/@core/preferences/src/preferences.ts:165-177](file://packages/@core/preferences/src/preferences.ts#L165-L177)
- [packages/@core/base/shared/src/cache/storage-manager.ts:13-116](file://packages/@core/base/shared/src/cache/storage-manager.ts#L13-L116)

### 应用层覆盖与初始化
- 覆盖配置：defineOverridesPreferences 返回 DeepPartial<Preferences>，仅覆盖所需字段，其余沿用默认值。
- 命名空间：应用入口根据环境与版本生成 namespace，确保多项目/多版本互不干扰。
- 初始化顺序：先合并覆盖与默认值，再读取缓存并合并，最后设置监听器与平台标识。

章节来源
- [apps/web-antd/src/preferences.ts:8-77](file://apps/web-antd/src/preferences.ts#L8-L77)
- [apps/web-antd/src/main.ts:9-29](file://apps/web-antd/src/main.ts#L9-L29)
- [packages/preferences/src/index.ts:11-15](file://packages/preferences/src/index.ts#L11-L15)

## 依赖关系分析
- @vben/preferences 作为包装层，依赖 @vben-core/preferences 与 @vben-core/typings。
- @vben-core/preferences 依赖：
  - Vue 响应式与工具：reactive、readonly、watch、merge、markRaw。
  - @vben-core/shared：StorageManager、颜色工具、平台判断、断点工具。
  - @vueuse/core：断点监听与防抖函数。
- 应用层通过 @vben/preferences 导出的方法进行初始化与更新。

```mermaid
graph LR
A["@vben/preferences<br/>packages/preferences/src/index.ts"] --> B["@vben-core/preferences<br/>packages/@core/preferences/src/preferences.ts"]
B --> C["@vben-core/shared/cache<br/>packages/@core/base/shared/src/cache/storage-manager.ts"]
B --> D["@vben-core/shared/utils<br/>..."]
B --> E["@vueuse/core<br/>..."]
F["应用入口<br/>apps/web-antd/src/main.ts"] --> A
G["覆盖配置<br/>apps/web-antd/src/preferences.ts"] --> A
```

图表来源
- [packages/preferences/src/index.ts:1-18](file://packages/preferences/src/index.ts#L1-L18)
- [packages/preferences/package.json:22-25](file://packages/preferences/package.json#L22-L25)
- [packages/@core/preferences/src/preferences.ts:5-17](file://packages/@core/preferences/src/preferences.ts#L5-L17)
- [apps/web-antd/src/main.ts:1-32](file://apps/web-antd/src/main.ts#L1-L32)
- [apps/web-antd/src/preferences.ts:1-77](file://apps/web-antd/src/preferences.ts#L1-L77)

章节来源
- [packages/preferences/package.json:16-25](file://packages/preferences/package.json#L16-L25)
- [packages/@core/preferences/src/preferences.ts:5-17](file://packages/@core/preferences/src/preferences.ts#L5-L17)

## 性能考量
- 防抖写入：对偏好更新进行防抖，减少存储写入频率，避免频繁 IO。
- 按需更新：仅在主题、尺寸、颜色模式等关键字段变更时触发 CSS 变量更新，降低样式重计算成本。
- 命名空间隔离：通过前缀键避免全量扫描与冲突，提升读写效率。
- 缓存合并：初始化阶段一次性合并默认值、覆盖值与缓存值，避免多次读取与重复计算。

## 故障排查指南
- 偏好不生效
  - 检查命名空间是否正确生成且贯穿初始化与后续更新。
  - 确认覆盖配置是否为 DeepPartial 并包含所需字段。
  - 清理浏览器存储中对应前缀的键，重新初始化。
- 主题切换异常
  - 检查主题模式是否为 auto 且系统深色模式变化事件是否被正确监听。
  - 确认 CSS 变量更新逻辑是否被触发（主题/尺寸字段变更）。
- 颜色模式无效
  - 确认 DOM 上 invert-mode/grayscale-mode 类是否正确切换。
- 性能问题
  - 检查是否存在高频、小粒度的偏好更新，考虑合并更新批次或延迟提交。

章节来源
- [packages/@core/preferences/src/preferences.ts:182-217](file://packages/@core/preferences/src/preferences.ts#L182-L217)
- [packages/@core/preferences/src/update-css-variables.ts:12-82](file://packages/@core/preferences/src/update-css-variables.ts#L12-L82)

## 结论
@vben/preferences 通过清晰的分层设计与完善的生命周期管理，实现了跨项目、跨版本的偏好隔离与持久化；结合响应式更新与系统偏好监听，确保用户偏好在多场景下稳定生效。配合类型约束与默认值体系，显著提升了开发体验与运行时可靠性。

## 附录

### 偏好分类与关键字段
- 主题偏好
  - 模式：light/dark/auto
  - 主色/成功/警告/破坏色
  - 圆角与基础字号
- 布局偏好
  - 布局方式、侧边栏宽度/折叠、顶栏/底栏/Logo/面包屑等
- 语言偏好
  - 支持语言与默认语言
- 功能偏好
  - 多标签页、全局搜索、主题切换、语言切换、通知、时区等

章节来源
- [packages/@core/preferences/src/types.ts:19-349](file://packages/@core/preferences/src/types.ts#L19-L349)
- [packages/@core/preferences/src/config.ts:3-148](file://packages/@core/preferences/src/config.ts#L3-L148)

### 扩展自定义偏好与验证机制
- 扩展步骤
  - 在 types.ts 新增自定义偏好接口与字段类型。
  - 在 config.ts 补充默认值。
  - 在应用层通过 defineOverridesPreferences 返回覆盖值。
  - 如需联动 UI 或样式，可在 handleUpdates 或 CSS 变量更新处添加分支。
- 验证建议
  - 使用测试用例覆盖初始化、更新、重置、类型校验等路径。
  - 在 CI 中加入类型检查与覆盖率门槛。

章节来源
- [packages/@core/preferences/src/types.ts:19-349](file://packages/@core/preferences/src/types.ts#L19-L349)
- [packages/@core/preferences/src/config.ts:3-148](file://packages/@core/preferences/src/config.ts#L3-L148)
- [packages/@core/preferences/src/preferences.ts:136-152](file://packages/@core/preferences/src/preferences.ts#L136-L152)
- [packages/@core/preferences/src/update-css-variables.ts:12-82](file://packages/@core/preferences/src/update-css-variables.ts#L12-L82)