# Stylelint 配置

<cite>
**本文档引用的文件**
- [stylelint.config.mjs](file://stylelint.config.mjs)
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [package.json](file://internal/lint-configs/stylelint-config/package.json)
- [.stylelintignore](file://.stylelintignore)
- [.editorconfig](file://.editorconfig)
- [package.json](file://package.json)
- [index.scss](file://packages/styles/src/global/index.scss)
- [bem.scss](file://packages/@core/base/design/src/scss-bem/bem.scss)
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
本文件系统性梳理 yudao-ui-admin-vben 项目中 Stylelint 的配置架构与实现原理，覆盖 CSS、SCSS、Less（通过插件扩展）等样式文件的检查规则，解释插件体系、自定义规则与预处理器支持，并提供样式规范配置示例、最佳实践与常见问题解决方案。该配置以工作区包形式统一管理，主项目通过继承该配置实现全局一致性。

## 项目结构
Stylelint 配置采用“工作区包 + 主项目继承”的分层设计：
- 工作区包：内部封装标准规则集、插件与覆盖项，便于多应用复用与升级
- 主项目：仅需一行继承即可启用完整规则集，避免重复配置
- 忽略文件：通过忽略清单减少对非样式文件的扫描开销
- 编辑器配置：统一代码风格，辅助工具链协同

```mermaid
graph TB
A["主项目配置<br/>stylelint.config.mjs"] --> B["工作区包<br/>@vben/stylelint-config"]
B --> C["基础规则集<br/>stylelint-config-standard"]
B --> D["属性排序规则<br/>stylelint-config-recess-order"]
B --> E["插件集合<br/>stylelint-order / @stylistic / stylelint-scss"]
B --> F["覆盖项<br/>HTML/Vue 语法支持 / SCSS 规则扩展"]
G[".stylelintignore<br/>忽略目录与文件"] --> A
H[".editorconfig<br/>统一编码风格"] --> A
```

图表来源
- [stylelint.config.mjs](file://stylelint.config.mjs)
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [.stylelintignore](file://.stylelintignore)
- [.editorconfig](file://.editorconfig)

章节来源
- [stylelint.config.mjs](file://stylelint.config.mjs)
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [.stylelintignore](file://.stylelintignore)
- [.editorconfig](file://.editorconfig)

## 核心组件
- 工作区配置包：集中定义规则、插件、覆盖项与忽略文件，作为所有应用的统一基线
- 主项目继承：通过 extends 引入工作区包，实现零样板配置
- 插件生态：包括属性排序、SCSS 扩展、@stylistic 风格化规则等
- 覆盖项：针对 HTML/Vue 模板与 SCSS 文件的定制化规则
- 忽略清单：排除构建产物与测试目录，提升扫描效率

章节来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [package.json](file://internal/lint-configs/stylelint-config/package.json)
- [stylelint.config.mjs](file://stylelint.config.mjs)

## 架构总览
整体架构遵循“集中式规则 + 分发式应用”的模式，确保团队在多子项目中保持一致的样式质量标准。

```mermaid
graph TB
subgraph "工作区配置"
W1["@vben/stylelint-config<br/>index.mjs"]
W2["依赖声明<br/>package.json"]
end
subgraph "主项目"
P1["stylelint.config.mjs"]
P2[".stylelintignore"]
P3[".editorconfig"]
end
subgraph "样式源码"
S1["*.css / *.scss / *.less"]
end
W1 --> P1
W2 --> P1
P2 --> P1
P3 --> P1
S1 --> P1
```

图表来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [package.json](file://internal/lint-configs/stylelint-config/package.json)
- [stylelint.config.mjs](file://stylelint.config.mjs)
- [.stylelintignore](file://.stylelintignore)
- [.editorconfig](file://.editorconfig)

## 详细组件分析

### 工作区配置包（@vben/stylelint-config）
- 继承策略：基于标准规则集与属性排序规则，形成稳健的默认基线
- 插件体系：引入属性排序、@stylistic 风格化规则与 SCSS 支持
- 覆盖项设计：
  - HTML/Vue：通过 postcss-html 自定义语法，允许 Vue 特定伪类/伪元素
  - SCSS：通过 postcss-scss 与推荐 SCSS 规则集，增强嵌套与变量使用约束
- 规则定制：
  - at-rule/no-unknown 与 scss/at-rule-no-unknown：白名单大量 Sass/Less/Tailwind 关键字，避免误报
  - order/order：严格控制变量、自定义属性、规则块、媒体查询等顺序
  - selector-class-pattern：约束 BEM 风格命名，支持前缀与变体
  - 多个 null 规则：对部分不适用场景进行显式豁免

```mermaid
flowchart TD
Start(["加载工作区配置"]) --> Ext["继承标准规则集"]
Ext --> Plugins["加载插件与覆盖项"]
Plugins --> Overrides{"匹配文件类型？"}
Overrides --> |HTML/Vue| HtmlVue["应用 postcss-html 与伪类/伪元素规则"]
Overrides --> |SCSS| Scss["应用 postcss-scss 与推荐 SCSS 规则"]
Overrides --> |其他| Base["应用通用规则"]
HtmlVue --> Rules["执行规则校验"]
Scss --> Rules
Base --> Rules
Rules --> End(["输出报告"])
```

图表来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)

章节来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [package.json](file://internal/lint-configs/stylelint-config/package.json)

### 主项目继承（stylelint.config.mjs）
- 单行继承：直接 extends 工作区包，获得全部规则与覆盖项
- 根路径：root: true 确保从项目根开始解析，避免上级配置干扰
- 与工作区包的关系：主项目不重复定义规则，仅承担“装配”职责

章节来源
- [stylelint.config.mjs](file://stylelint.config.mjs)

### 忽略机制（.stylelintignore）
- 目标：排除构建产物、公共资源、测试与临时目录，降低扫描成本
- 建议：新增产物目录时同步更新忽略清单，避免误报或性能问题

章节来源
- [.stylelintignore](file://.stylelintignore)

### 编辑器协同（.editorconfig）
- 作用：统一缩进、换行、字符集与行尾等基础格式，与 Stylelint 规则互补
- 影响：减少因格式差异导致的规则冲突，提升团队协作效率

章节来源
- [.editorconfig](file://.editorconfig)

### 样式源码与命名规范
- 全局入口：通过 SCSS 入口文件引入设计系统 BEM 命名体系
- BEM 实现：提供 block/element/modifier 混合器，配合 selector-class-pattern 规则确保一致性
- 应用建议：在组件样式中优先使用 BEM 结构，减少选择器耦合

章节来源
- [index.scss](file://packages/styles/src/global/index.scss)
- [bem.scss](file://packages/@core/base/design/src/scss-bem/bem.scss)
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)

## 依赖关系分析
- 工作区包依赖：集中声明 stylelint 及其生态插件版本，保证跨项目一致性
- 主项目依赖：通过 workspace:* 引用本地工作区包，确保开发期即时生效
- 插件生态：@stylistic 提供风格化规则；stylelint-order 控制属性顺序；stylelint-scss 增强 SCSS 支持

```mermaid
graph LR
A["@vben/stylelint-config"] --> B["stylelint"]
A --> C["stylelint-config-standard"]
A --> D["stylelint-config-recess-order"]
A --> E["stylelint-order"]
A --> F["@stylistic/stylelint-plugin"]
A --> G["stylelint-scss"]
A --> H["postcss-html / postcss-scss"]
I["主项目 stylelint.config.mjs"] --> A
```

图表来源
- [package.json](file://internal/lint-configs/stylelint-config/package.json)
- [stylelint.config.mjs](file://stylelint.config.mjs)

章节来源
- [package.json](file://internal/lint-configs/stylelint-config/package.json)
- [package.json](file://package.json)

## 性能考虑
- 忽略清单：排除大体积静态资源与构建产物，显著降低扫描时间
- 覆盖项精准匹配：按文件类型分别应用规则，避免不必要的全量校验
- 插件数量：在满足需求的前提下控制插件数量，平衡功能与性能
- 缓存与增量：结合编辑器与 CI 的缓存策略，减少重复扫描

## 故障排除指南
- 规则误报（SCSS/Sass 关键字）：确认 at-rule/no-unknown 与 scss/at-rule-no-unknown 白名单是否包含对应关键字
- Vue 模板伪类/伪元素报错：检查 HTML/Vue 覆盖项是否正确启用 postcss-html 并配置了允许的伪类/伪元素
- 属性顺序不合规：核对 order/order 规则与自定义属性顺序，必要时调整文件组织方式
- 命名不规范：根据 selector-class-pattern 正确书写 BEM 结构，避免前缀与连接符错误
- 忽略无效：确认 .stylelintignore 中未遗漏新增目录，且主项目未被上级配置覆盖

章节来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [.stylelintignore](file://.stylelintignore)

## 结论
本项目的 Stylelint 配置通过“工作区包 + 主项目继承”的架构实现了高内聚、低耦合的规则管理。借助覆盖项与插件生态，既能满足 HTML/Vue 与 SCSS 的特殊需求，又能保持全局一致性。配合忽略清单与编辑器配置，整体在可维护性、性能与团队协作方面达到良好平衡。

## 附录

### 规则配置要点速查
- 基础规则：继承标准规则集，确保通用约束
- 属性排序：使用 stylelint-order 与 @stylistic 统一顺序
- SCSS 支持：启用 stylelint-scss 与推荐 SCSS 规则集
- HTML/Vue：通过 postcss-html 支持模板语法
- 命名规范：通过 selector-class-pattern 与 BEM 混合器约束命名

章节来源
- [index.mjs](file://internal/lint-configs/stylelint-config/index.mjs)
- [bem.scss](file://packages/@core/base/design/src/scss-bem/bem.scss)
