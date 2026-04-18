# @vben/locales 国际化包

<cite>
**本文档引用的文件**
- [packages/locales/package.json](file://packages/locales/package.json)
- [packages/locales/src/i18n.ts](file://packages/locales/src/i18n.ts)
- [apps/web-antd/src/locales/index.ts](file://apps/web-antd/src/locales/index.ts)
- [apps/web-antd/src/locales/README.md](file://apps/web-antd/src/locales/README.md)
- [apps/web-antd/src/locales/langs/zh-CN/page.json](file://apps/web-antd/src/locales/langs/zh-CN/page.json)
- [apps/web-antd/src/locales/langs/en-US/page.json](file://apps/web-antd/src/locales/langs/en-US/page.json)
- [apps/web-antdv-next/src/locales/index.ts](file://apps/web-antdv-next/src/locales/index.ts)
- [apps/web-ele/src/locales/index.ts](file://apps/web-ele/src/locales/index.ts)
- [apps/web-naive/src/locales/index.ts](file://apps/web-naive/src/locales/index.ts)
- [apps/web-tdesign/src/locales/index.ts](file://apps/web-tdesign/src/locales/index.ts)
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
本文件为 @vben/locales 国际化包的权威技术文档，面向前端开发者与国际化维护人员。文档系统性阐述了多语言支持的实现架构，涵盖语言包管理、动态加载与语言切换机制；详解语言包的结构组织与翻译键值管理；解析国际化组件的实现原理与使用方法；并提供添加新语言支持与维护翻译内容的操作指南，以及最佳实践与本地化测试策略。

## 项目结构
@vben/locales 是一个基于 vue-i18n 的轻量级国际化核心包，提供统一的国际化初始化、语言包加载与切换能力。各应用（如 web-antd、web-ele 等）通过在自身 src/locales 中定义语言包与适配器，复用 @vben/locales 的核心能力，实现与第三方库（如 dayjs、Ant Design 系列组件）的国际化集成。

```mermaid
graph TB
subgraph "核心包 @vben/locales"
Pkg["@vben/locales<br/>package.json"]
Core["i18n.ts<br/>核心API与初始化"]
end
subgraph "应用层"
AppA["web-antd<br/>src/locales/index.ts"]
AppB["web-antdv-next<br/>src/locales/index.ts"]
AppC["web-ele<br/>src/locales/index.ts"]
AppD["web-naive<br/>src/locales/index.ts"]
AppE["web-tdesign<br/>src/locales/index.ts"]
end
subgraph "语言包"
ZH["langs/zh-CN/*.json"]
EN["langs/en-US/*.json"]
end
Pkg --> Core
AppA --> Core
AppB --> Core
AppC --> Core
AppD --> Core
AppE --> Core
AppA --> ZH
AppA --> EN
AppB --> ZH
AppB --> EN
AppC --> ZH
AppC --> EN
AppD --> ZH
AppD --> EN
AppE --> ZH
AppE --> EN
```

图表来源
- [packages/locales/package.json:1-29](file://packages/locales/package.json#L1-L29)
- [packages/locales/src/i18n.ts:102-147](file://packages/locales/src/i18n.ts#L102-L147)
- [apps/web-antd/src/locales/index.ts:1-103](file://apps/web-antd/src/locales/index.ts#L1-L103)
- [apps/web-antd/src/locales/langs/zh-CN/page.json:1-44](file://apps/web-antd/src/locales/langs/zh-CN/page.json#L1-L44)
- [apps/web-antd/src/locales/langs/en-US/page.json:1-44](file://apps/web-antd/src/locales/langs/en-US/page.json#L1-L44)

章节来源
- [packages/locales/package.json:1-29](file://packages/locales/package.json#L1-L29)
- [apps/web-antd/src/locales/README.md:1-4](file://apps/web-antd/src/locales/README.md#L1-L4)

## 核心组件
- 国际化核心（@vben/locales）
  - 提供 setupI18n 初始化函数，负责注册 i18n 插件、设置默认语言、处理缺失键提示等。
  - 提供 loadLocaleMessages 动态加载语言包，并合并应用自定义消息。
  - 提供 loadLocalesMapFromDir 将按目录结构收集的语言包转换为可异步导入的消息映射。
  - 提供 setI18nLanguage 设置 HTML lang 属性与全局语言。
- 应用适配器（各应用 src/locales/index.ts）
  - 负责加载第三方库语言包（如 dayjs、Ant Design 系列组件），并与 @vben/locales 统一集成。
  - 使用 import.meta.glob 收集应用内语言包，构建 localesMap 并通过 loadMessages 合并到 i18n。
  - 通过 preferences.app.locale 获取默认语言，确保与用户偏好一致。

章节来源
- [packages/locales/src/i18n.ts:102-147](file://packages/locales/src/i18n.ts#L102-L147)
- [apps/web-antd/src/locales/index.ts:93-102](file://apps/web-antd/src/locales/index.ts#L93-L102)

## 架构总览
整体架构采用“核心包 + 应用适配器”的分层设计：@vben/locales 作为核心，提供统一的 i18n 初始化与语言包加载逻辑；各应用在自身 src/locales 中完成第三方库语言包的加载与合并，形成最终的完整国际化环境。

```mermaid
sequenceDiagram
participant App as "应用入口"
participant Adapter as "应用适配器<br/>src/locales/index.ts"
participant Core as "@vben/locales<br/>i18n.ts"
participant I18N as "vue-i18n 实例"
participant Third as "第三方库语言包<br/>dayjs/AntD"
App->>Adapter : 调用 setupI18n(options)
Adapter->>Core : setupI18n(app, { defaultLocale, loadMessages })
Core->>I18N : 注册插件并设置默认语言
Core->>Core : loadLocaleMessages(defaultLocale)
Core->>Adapter : 调用 loadMessages(lang)
Adapter->>Adapter : Promise.all([localesMap[lang](), loadThirdPartyMessage(lang)])
Adapter->>Third : 动态加载 dayjs/AntD 语言包
Adapter-->>Core : 返回应用自定义消息
Core->>I18N : setLocaleMessage + mergeLocaleMessage
Core->>Core : setI18nLanguage(lang)
Core-->>App : 初始化完成
```

图表来源
- [packages/locales/src/i18n.ts:102-147](file://packages/locales/src/i18n.ts#L102-L147)
- [apps/web-antd/src/locales/index.ts:33-39](file://apps/web-antd/src/locales/index.ts#L33-L39)
- [apps/web-antd/src/locales/index.ts:45-47](file://apps/web-antd/src/locales/index.ts#L45-L47)

## 详细组件分析

### 语言包管理与动态加载
- 目录结构
  - 各应用在 src/locales/langs 下按语言代码（如 zh-CN、en-US）组织语言包，每个 JSON 文件对应一类业务模块（如 page.json、utils.json）。
  - 通过 import.meta.glob 收集所有 JSON 文件，再由 loadLocalesMapFromDir 解析为 localesMap，实现按语言与文件名的映射。
- 动态加载流程
  - 调用 loadLocaleMessages 时，先尝试设置简单语言（setSimpleLocale），再异步加载对应语言包（localesMap[lang]）。
  - 将基础语言包与应用自定义消息（loadMessages 返回）合并至 i18n.global，最后设置 HTML lang 属性与全局语言。

```mermaid
flowchart TD
Start(["开始"]) --> CheckLang["检查当前语言是否为目标语言"]
CheckLang --> |是| SetLang["设置全局语言与HTML lang"]
CheckLang --> |否| SetSimple["设置简单语言"]
SetSimple --> LoadBase["异步加载基础语言包<br/>localesMap[lang]()"]
LoadBase --> MergeMsg["合并应用自定义消息<br/>loadMessages(lang)"]
MergeMsg --> SetLang
SetLang --> End(["结束"])
```

图表来源
- [packages/locales/src/i18n.ts:123-139](file://packages/locales/src/i18n.ts#L123-L139)
- [apps/web-antd/src/locales/index.ts:22-27](file://apps/web-antd/src/locales/index.ts#L22-L27)
- [apps/web-antd/src/locales/index.ts:33-39](file://apps/web-antd/src/locales/index.ts#L33-L39)

章节来源
- [apps/web-antd/src/locales/index.ts:22-39](file://apps/web-antd/src/locales/index.ts#L22-L39)
- [packages/locales/src/i18n.ts:55-90](file://packages/locales/src/i18n.ts#L55-L90)

### 第三方库语言包集成
- dayjs 语言包
  - 根据目标语言动态 import 对应 dayjs 语言包，并调用 dayjs.locale 切换。
- Ant Design 系列组件语言包
  - 通过 ref 管理 antdLocale，根据语言切换设置对应语言包（如 zh_CN/en_US）。
- 并发加载
  - 使用 Promise.all 并发加载第三方语言包，提升初始化效率。

章节来源
- [apps/web-antd/src/locales/index.ts:53-74](file://apps/web-antd/src/locales/index.ts#L53-L74)
- [apps/web-antd/src/locales/index.ts:80-91](file://apps/web-antd/src/locales/index.ts#L80-L91)

### 语言切换机制
- 入口函数
  - setupI18n 接收应用实例与配置，注册 i18n 插件并设置默认语言。
  - 可通过 options.missingWarn 控制缺失键的警告输出。
- 切换流程
  - 调用 loadLocaleMessages 即可切换语言，内部自动处理缓存判断、异步加载与消息合并。
  - setI18nLanguage 同步更新 HTML lang 属性，保证 SEO 与可访问性。

章节来源
- [packages/locales/src/i18n.ts:102-117](file://packages/locales/src/i18n.ts#L102-L117)
- [packages/locales/src/i18n.ts:123-139](file://packages/locales/src/i18n.ts#L123-L139)
- [packages/locales/src/i18n.ts:96-100](file://packages/locales/src/i18n.ts#L96-L100)

### 翻译键值管理
- 结构组织
  - 按业务模块拆分 JSON 文件（如 page.json、utils.json），便于维护与定位。
  - 键命名遵循层级化结构，便于组合与复用。
- 示例
  - 登录、注册、仪表盘等通用文案分别位于 auth、dashboard 等键下。
  - 媒体资源上传相关文案位于 mp.upload 下，支持占位符参数化。

章节来源
- [apps/web-antd/src/locales/langs/zh-CN/page.json:1-44](file://apps/web-antd/src/locales/langs/zh-CN/page.json#L1-L44)
- [apps/web-antd/src/locales/langs/en-US/page.json:1-44](file://apps/web-antd/src/locales/langs/en-US/page.json#L1-L44)

### 国际化组件使用方法
- 在应用中引入
  - 通过 import { setupI18n } from '#/locales' 初始化国际化。
  - 在引导阶段调用 setupI18n(app)，传入默认语言与自定义消息加载函数。
- 在组件中使用
  - 通过 import { $t } from '#/locales' 获取翻译函数，在模板或逻辑中使用 $t(key, args) 渲染文本。
  - 对于存在占位符的文案，可在 args 中传入对应参数。

章节来源
- [apps/web-antd/src/locales/index.ts:101-102](file://apps/web-antd/src/locales/index.ts#L101-L102)

## 依赖关系分析
@vben/locales 依赖 vue-i18n 与 @intlify/core-base 提供核心国际化能力，同时依赖 @vben-core/composables 与 vue 提供组合式工具与响应式能力。各应用通过 src/locales/index.ts 与第三方库（dayjs、Ant Design 系列）进行语言包集成。

```mermaid
graph LR
VUE["vue"] --> CORE["@vben/locales"]
I18N["vue-i18n"] --> CORE
INTL["@intlify/core-base"] --> CORE
COMPOS["@vben-core/composables"] --> CORE
CORE --> APP["应用适配器<br/>src/locales/index.ts"]
APP --> DAYJS["dayjs 语言包"]
APP --> ANTD["Ant Design 语言包"]
```

图表来源
- [packages/locales/package.json:22-27](file://packages/locales/package.json#L22-L27)
- [apps/web-antd/src/locales/index.ts:14-18](file://apps/web-antd/src/locales/index.ts#L14-L18)

章节来源
- [packages/locales/package.json:1-29](file://packages/locales/package.json#L1-L29)
- [apps/web-antd/src/locales/index.ts:1-18](file://apps/web-antd/src/locales/index.ts#L1-L18)

## 性能考虑
- 动态导入与并发加载
  - 使用 import.meta.glob 收集语言包，配合 Promise.all 并发加载第三方库语言包，减少初始化时间。
- 按需加载
  - 仅在切换语言时加载对应语言包，避免一次性加载全部语言包造成体积膨胀。
- 缓存与去重
  - loadLocaleMessages 内部对当前语言进行判断，避免重复设置与重复加载。
- 缺失键处理
  - 通过 setMissingHandler 在开发环境输出缺失键警告，便于快速定位问题。

章节来源
- [packages/locales/src/i18n.ts:110-116](file://packages/locales/src/i18n.ts#L110-L116)
- [apps/web-antd/src/locales/index.ts:45-47](file://apps/web-antd/src/locales/index.ts#L45-L47)

## 故障排除指南
- 语言包未生效
  - 检查 src/locales/langs 下是否存在对应语言目录与 JSON 文件。
  - 确认 import.meta.glob 是否正确匹配到语言包路径。
- 第三方库语言包不生效
  - 确认 dayjs 与 Ant Design 语言包的动态导入路径正确。
  - 检查 loadDayjsLocale 与 loadAntdLocale 的分支逻辑与默认语言回退。
- 缺失键告警过多
  - 在生产环境可通过 options.missingWarn 关闭告警，或在开发环境修复缺失键。
- 语言切换无效
  - 确认调用 loadLocaleMessages 或通过 $t 切换语言后，setI18nLanguage 已被调用更新 HTML lang。

章节来源
- [packages/locales/src/i18n.ts:110-116](file://packages/locales/src/i18n.ts#L110-L116)
- [apps/web-antd/src/locales/index.ts:53-74](file://apps/web-antd/src/locales/index.ts#L53-L74)
- [apps/web-antd/src/locales/index.ts:80-91](file://apps/web-antd/src/locales/index.ts#L80-L91)

## 结论
@vben/locales 以简洁的 API 与灵活的适配器模式，实现了多语言支持的标准化与可扩展性。通过目录化语言包管理、动态加载与并发优化，结合第三方库语言包的无缝集成，为多端应用提供了稳定高效的国际化解决方案。建议在团队内建立统一的键命名规范与翻译校验流程，持续完善语言包质量与用户体验。

## 附录

### 添加新语言支持步骤
- 创建语言目录
  - 在 src/locales/langs 下新增语言代码目录（如 fr-FR），并在其中创建所需 JSON 文件。
- 初始化适配器
  - 在对应应用的 src/locales/index.ts 中增加该语言的第三方库语言包加载逻辑（如 dayjs、Ant Design）。
- 验证与测试
  - 启动应用，切换到新语言，验证页面文案与第三方库显示是否正确。

章节来源
- [apps/web-antd/src/locales/index.ts:53-74](file://apps/web-antd/src/locales/index.ts#L53-L74)
- [apps/web-antd/src/locales/index.ts:80-91](file://apps/web-antd/src/locales/index.ts#L80-L91)

### 维护翻译内容最佳实践
- 键命名规范
  - 采用层级化命名（如 module.section.key），避免重复与歧义。
- 参数化文案
  - 对包含变量的文案使用占位符，通过 $t(key, [arg1,arg2]) 传参渲染。
- 文案审核
  - 建立翻译评审流程，确保术语一致与语境准确。
- 缺失键监控
  - 在开发环境开启缺失键告警，及时发现并补充缺失翻译。

章节来源
- [apps/web-antd/src/locales/langs/zh-CN/page.json:34-42](file://apps/web-antd/src/locales/langs/zh-CN/page.json#L34-L42)
- [apps/web-antd/src/locales/langs/en-US/page.json:34-42](file://apps/web-antd/src/locales/langs/en-US/page.json#L34-L42)