# ESLint 配置

<cite>
**本文引用的文件**
- [eslint.config.mjs](file://eslint.config.mjs)
- [package.json](file://internal/lint-configs/eslint-config/package.json)
- [index.ts](file://internal/lint-configs/eslint-config/src/index.ts)
- [custom-config.ts](file://internal/lint-configs/eslint-config/src/custom-config.ts)
- [util.ts](file://internal/lint-configs/eslint-config/src/util.ts)
- [javascript.ts](file://internal/lint-configs/eslint-config/src/configs/javascript.ts)
- [typescript.ts](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts)
- [vue.ts](file://internal/lint-configs/eslint-config/src/configs/vue.ts)
- [node.ts](file://internal/lint-configs/eslint-config/src/configs/node.ts)
- [jsonc.ts](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts)
- [yaml.ts](file://internal/lint-configs/eslint-config/src/configs/yaml.ts)
- [perfectionist.ts](file://internal/lint-configs/eslint-config/src/configs/perfectionist.ts)
- [unicorn.ts](file://internal/lint-configs/eslint-config/src/configs/unicorn.ts)
- [pnpm.ts](file://internal/lint-configs/eslint-config/src/configs/pnpm.ts)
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
本文件面向 yudao-ui-admin-vben 项目的 ESLint 配置体系，系统性阐述配置架构、实现原理与最佳实践。重点覆盖以下方面：
- 配置入口与组织：如何通过统一入口聚合多语言、多场景规则
- 规则域划分：JavaScript、TypeScript、Vue 单文件组件、Node.js、JSON/YAML、包管理等
- 插件系统与自定义规则：插件加载策略、按文件类型与范围定制规则
- 性能优化与可维护性：异步加载、规则去重、按需放宽等
- 常见问题与排错：导入限制、忽略项、平台差异等

## 项目结构
本项目采用“集中式配置 + 平台化规则”的组织方式：
- 根级配置入口：通过一个扁平化的配置入口文件加载统一的规则集
- 内部共享配置包：在内部工作区内提供可复用的 ESLint 配置工厂，按功能域拆分规则模块
- 按需扩展：支持在根级或内部包中追加自定义规则与忽略项

```mermaid
graph TB
A["根配置入口<br/>eslint.config.mjs"] --> B["配置工厂<br/>index.ts"]
B --> C["通用 JS 规则<br/>javascript.ts"]
B --> D["TypeScript 规则<br/>typescript.ts"]
B --> E["Vue 规则<br/>vue.ts"]
B --> F["Node 规则<br/>node.ts"]
B --> G["JSON/YAML 规则<br/>jsonc.ts / yaml.ts"]
B --> H["排序与一致性<br/>perfectionist.ts"]
B --> I["风格增强<br/>unicorn.ts"]
B --> J["PNPM 工作区规则<br/>pnpm.ts"]
B --> K["自定义规则与忽略<br/>custom-config.ts"]
B --> L["工具函数<br/>util.ts"]
```

图表来源
- [eslint.config.mjs:1-4](file://eslint.config.mjs#L1-L4)
- [index.ts:1-47](file://internal/lint-configs/eslint-config/src/index.ts#L1-L47)
- [javascript.ts:1-157](file://internal/lint-configs/eslint-config/src/configs/javascript.ts#L1-L157)
- [typescript.ts:1-58](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts#L1-L58)
- [vue.ts:1-152](file://internal/lint-configs/eslint-config/src/configs/vue.ts#L1-L152)
- [node.ts:1-82](file://internal/lint-configs/eslint-config/src/configs/node.ts#L1-L82)
- [jsonc.ts:1-270](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts#L1-L270)
- [yaml.ts:1-88](file://internal/lint-configs/eslint-config/src/configs/yaml.ts#L1-L88)
- [perfectionist.ts:1-106](file://internal/lint-configs/eslint-config/src/configs/perfectionist.ts#L1-L106)
- [unicorn.ts:1-45](file://internal/lint-configs/eslint-config/src/configs/unicorn.ts#L1-L45)
- [pnpm.ts:1-39](file://internal/lint-configs/eslint-config/src/configs/pnpm.ts#L1-L39)
- [custom-config.ts:1-155](file://internal/lint-configs/eslint-config/src/custom-config.ts#L1-L155)
- [util.ts:1-9](file://internal/lint-configs/eslint-config/src/util.ts#L1-L9)

章节来源
- [eslint.config.mjs:1-4](file://eslint.config.mjs#L1-L4)
- [index.ts:1-47](file://internal/lint-configs/eslint-config/src/index.ts#L1-L47)

## 核心组件
- 配置入口与工厂
  - 根入口通过统一导出调用配置工厂，形成扁平化配置数组
  - 工厂负责并行加载各领域配置，并进行合并与扁平化处理
- 规则域模块
  - 每个语言/场景对应独立模块，返回一组 ESLint 配置对象
  - 支持按文件模式匹配（如 Vue 文件、测试文件、工作区文件等）
- 自定义规则与忽略
  - 提供按路径范围的规则放宽与导入限制，确保模块边界清晰
  - 对特定目录或文件类型（如模拟后端、脚本、Playwright 配置）放宽控制台输出等规则

章节来源
- [eslint.config.mjs:1-4](file://eslint.config.mjs#L1-L4)
- [index.ts:25-44](file://internal/lint-configs/eslint-config/src/index.ts#L25-L44)
- [custom-config.ts:5-155](file://internal/lint-configs/eslint-config/src/custom-config.ts#L5-L155)

## 架构总览
下图展示从入口到各规则域的装配流程，以及关键插件的使用情况。

```mermaid
sequenceDiagram
participant Root as "根配置入口<br/>eslint.config.mjs"
participant Factory as "配置工厂<br/>index.ts"
participant JS as "JS 规则<br/>javascript.ts"
participant TS as "TS 规则<br/>typescript.ts"
participant Vue as "Vue 规则<br/>vue.ts"
participant Node as "Node 规则<br/>node.ts"
participant Json as "JSON/YAML 规则<br/>jsonc.ts / yaml.ts"
participant Sort as "排序规则<br/>perfectionist.ts"
participant Style as "风格增强<br/>unicorn.ts"
participant Pnpm as "PNPM 规则<br/>pnpm.ts"
participant Custom as "自定义规则<br/>custom-config.ts"
Root->>Factory : 调用 defineConfig()
Factory->>Vue : 加载 Vue 规则
Factory->>JS : 加载 JS 规则
Factory->>TS : 加载 TS 规则
Factory->>Json : 加载 JSON/YAML 规则
Factory->>Node : 加载 Node 规则
Factory->>Sort : 加载排序规则
Factory->>Style : 加载风格增强
Factory->>Pnpm : 加载 PNPM 规则
Factory->>Custom : 加载自定义规则
Factory-->>Root : 返回扁平化配置数组
```

图表来源
- [eslint.config.mjs:1-4](file://eslint.config.mjs#L1-L4)
- [index.ts:25-44](file://internal/lint-configs/eslint-config/src/index.ts#L25-L44)
- [javascript.ts:67-157](file://internal/lint-configs/eslint-config/src/configs/javascript.ts#L67-L157)
- [typescript.ts:12-58](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts#L12-L58)
- [vue.ts:5-152](file://internal/lint-configs/eslint-config/src/configs/vue.ts#L5-L152)
- [node.ts:5-82](file://internal/lint-configs/eslint-config/src/configs/node.ts#L5-L82)
- [jsonc.ts:5-270](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts#L5-L270)
- [yaml.ts:5-88](file://internal/lint-configs/eslint-config/src/configs/yaml.ts#L5-L88)
- [perfectionist.ts:5-106](file://internal/lint-configs/eslint-config/src/configs/perfectionist.ts#L5-L106)
- [unicorn.ts:12-45](file://internal/lint-configs/eslint-config/src/configs/unicorn.ts#L12-L45)
- [pnpm.ts:5-39](file://internal/lint-configs/eslint-config/src/configs/pnpm.ts#L5-L39)
- [custom-config.ts:5-155](file://internal/lint-configs/eslint-config/src/custom-config.ts#L5-L155)

## 详细组件分析

### 配置入口与工厂
- 入口文件仅一行调用，委托给内部配置工厂
- 工厂以并行方式加载各规则域，随后扁平化合并，保证加载效率与可读性
- 支持外部传入额外配置作为扩展点

章节来源
- [eslint.config.mjs:1-4](file://eslint.config.mjs#L1-L4)
- [index.ts:25-44](file://internal/lint-configs/eslint-config/src/index.ts#L25-L44)

### JavaScript 规则域
- 继承官方推荐规则，剔除已被 Oxlint 覆盖的规则集合
- 设置浏览器、ES2021、Node 等全局变量
- 强制部分语法风格，禁用部分保留语法与危险结构
- 使用专用插件检测未使用导入/变量，并提供自动修复

章节来源
- [javascript.ts:67-157](file://internal/lint-configs/eslint-config/src/configs/javascript.ts#L67-L157)

### TypeScript 规则域
- 动态加载解析器与插件，避免预构建时的循环依赖
- 基于严格配置裁剪规则，剔除被 Oxlint 覆盖的条目
- 针对 ts/mts/cts 与 jsx/tsx 的解析选项进行配置
- 关闭部分显式类型约束与未使用变量的严格检查，减少噪音

章节来源
- [typescript.ts:12-58](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts#L12-L58)

### Vue 规则域
- 合并官方 flat 配置集（essential/strongly-recommended/recommended）
- 为 Vue 文件设置专用解析器与处理器
- 统一模板命名规范、属性顺序、事件命名、宏顺序等
- 针对调试语句、稀疏数组、保留组件名等进行限制

章节来源
- [vue.ts:5-152](file://internal/lint-configs/eslint-config/src/configs/vue.ts#L5-L152)

### Node.js 规则域
- 针对 Node 运行时 API 使用进行约束
- 对测试文件、模拟后端、Playwright 配置等场景放宽部分规则
- 对脚本与内部工具链放宽 process/buffer 的偏好性要求

章节来源
- [node.ts:5-82](file://internal/lint-configs/eslint-config/src/configs/node.ts#L5-L82)

### JSON/YAML 规则域
- JSONC：覆盖 JSON/JSON5/JSONC 与 VS Code 工作区文件，强制键值与数值合法性
- 包含对 package.json、tsconfig.json、cspell.json 的键排序规则
- YAML：统一缩进、引号、注释风格；对 pnpm-workspace.yaml 进行键排序

章节来源
- [jsonc.ts:5-270](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts#L5-L270)
- [yaml.ts:5-88](file://internal/lint-configs/eslint-config/src/configs/yaml.ts#L5-L88)

### 排序与一致性（Perfectionist）
- 提供导入排序、导出排序、模块排序、对象排序等规则
- 定义分组策略，区分类型导入、内置、第三方、内部、样式等
- 支持按环境与内部别名模式进行排序

章节来源
- [perfectionist.ts:5-106](file://internal/lint-configs/eslint-config/src/configs/perfectionist.ts#L5-L106)

### 风格增强（Unicorn）
- 基于官方推荐规则集，剔除被 Oxlint 覆盖的条目
- 对部分风格类规则进行关闭，降低噪音

章节来源
- [unicorn.ts:12-45](file://internal/lint-configs/eslint-config/src/configs/unicorn.ts#L12-L45)

### PNPM 工作区规则
- 对 package.json 的 catalog 使用进行校验
- 对 pnpm-workspace.yaml 的 catalog 项进行重复与未使用项检查

章节来源
- [pnpm.ts:5-39](file://internal/lint-configs/eslint-config/src/configs/pnpm.ts#L5-L39)

### 自定义规则与忽略
- 按路径范围放宽接口排序、控制台输出等规则
- 限制应用层对内部包的非法导入（如 #/api、#/layouts 等）
- 限制 @core 及其子包对 @vben/* 的跨边界依赖
- 特定文件类型（如 shadcn-ui 自动生成组件、推理工具）放宽部分规则

章节来源
- [custom-config.ts:5-155](file://internal/lint-configs/eslint-config/src/custom-config.ts#L5-L155)

### 工具函数
- 用于动态导入插件并提取默认导出，提升模块加载灵活性

章节来源
- [util.ts:3-8](file://internal/lint-configs/eslint-config/src/util.ts#L3-L8)

## 依赖关系分析
- 外部依赖通过工作区与目录版本管理，确保版本一致性
- 插件加载采用动态 import，避免同步阻塞
- 配置工厂统一调度，降低耦合度

```mermaid
graph LR
Pkg["配置包 package.json"] --> Dep1["@eslint/js"]
Pkg --> Dep2["@typescript-eslint/eslint-plugin"]
Pkg --> Dep3["@typescript-eslint/parser"]
Pkg --> Dep4["eslint-plugin-vue"]
Pkg --> Dep5["eslint-plugin-n"]
Pkg --> Dep6["eslint-plugin-jsonc"]
Pkg --> Dep7["eslint-plugin-yml"]
Pkg --> Dep8["eslint-plugin-unicorn"]
Pkg --> Dep9["eslint-plugin-perfectionist"]
Pkg --> Dep10["eslint-plugin-pnpm"]
Pkg --> Dep11["vue-eslint-parser"]
Pkg --> Dep12["yaml-eslint-parser"]
Pkg --> Dep13["globals"]
```

图表来源
- [package.json:29-46](file://internal/lint-configs/eslint-config/package.json#L29-L46)

章节来源
- [package.json:1-48](file://internal/lint-configs/eslint-config/package.json#L1-L48)

## 性能考量
- 并行加载：配置工厂对各规则域采用 Promise.all 并行加载，显著缩短初始化时间
- 规则去重：对被 Oxlint 覆盖的规则进行剔除，避免重复检查
- 动态导入：插件与解析器按需加载，减少冷启动开销
- 扁平化合并：最终一次性返回扁平数组，便于 ESLint 直接消费

章节来源
- [index.ts:41-43](file://internal/lint-configs/eslint-config/src/index.ts#L41-L43)
- [javascript.ts:7-65](file://internal/lint-configs/eslint-config/src/configs/javascript.ts#L7-L65)
- [typescript.ts:5-21](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts#L5-L21)
- [unicorn.ts:5-18](file://internal/lint-configs/eslint-config/src/configs/unicorn.ts#L5-L18)

## 故障排查指南
- 导入限制导致报错
  - 症状：在应用层或 @core 子包中直接导入内部包或不被允许的别名
  - 解决：遵循自定义规则中的导入限制，改用 @core 或正确的相对/绝对路径
  - 参考位置：自定义规则中对 #/api、#/layouts、#/locales、#/stores、@vben/* 的限制
- 控制台输出规则误报
  - 症状：在 docs、scripts、internal、Playwright 配置等目录中出现 no-console 报错
  - 解决：这些目录已放宽规则，若仍报错，请确认文件路径是否匹配
- Vue 宏顺序或属性命名不合规
  - 症状：defineOptions/Props/Emits/Slots 顺序或属性命名不符合规范
  - 解决：参考 Vue 规则域中的宏顺序与命名规则进行调整
- JSON/YAML 键排序或格式错误
  - 症状：package.json、tsconfig.json、cspell.json 或 pnpm-workspace.yaml 中键顺序或格式不合规
  - 解决：根据对应规则域的排序与格式要求进行修正
- Node 运行时 API 使用不当
  - 症状：process/buffer 使用偏好或未发布的导入报错
  - 解决：遵循 Node 规则域的偏好与白名单，必要时在测试或脚本目录放宽

章节来源
- [custom-config.ts:22-125](file://internal/lint-configs/eslint-config/src/custom-config.ts#L22-L125)
- [vue.ts:54-148](file://internal/lint-configs/eslint-config/src/configs/vue.ts#L54-L148)
- [jsonc.ts:50-269](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts#L50-L269)
- [yaml.ts:51-85](file://internal/lint-configs/eslint-config/src/configs/yaml.ts#L51-L85)
- [node.ts:13-81](file://internal/lint-configs/eslint-config/src/configs/node.ts#L13-L81)

## 结论
本配置体系通过“集中入口 + 分域模块 + 自定义扩展”的方式，实现了对多语言、多场景的统一治理。其优势在于：
- 易维护：规则按域拆分，职责清晰
- 高性能：并行加载与规则去重
- 可扩展：支持外部追加配置与按路径放宽
- 可移植：内部包可复用，便于团队协作与跨项目迁移

## 附录
- 最佳实践
  - 将新增规则集中在自定义规则模块，避免分散在各域
  - 对大文件或生成代码目录使用宽松规则，但保持可追踪性
  - 定期同步插件与解析器版本，关注被 Oxlint 覆盖规则的变化
- 常见配置示例定位
  - Vue 宏顺序与命名：[vue.ts:74-148](file://internal/lint-configs/eslint-config/src/configs/vue.ts#L74-L148)
  - TypeScript 严格规则裁剪：[typescript.ts:17-54](file://internal/lint-configs/eslint-config/src/configs/timestamps.ts#L17-L54)
  - JSON/YAML 键排序：[jsonc.ts:152-266](file://internal/lint-configs/eslint-config/src/configs/jsonc.ts#L152-L266)，[yaml.ts:54-84](file://internal/lint-configs/eslint-config/src/configs/yaml.ts#L54-L84)
  - 导入限制与放宽：[custom-config.ts:22-125](file://internal/lint-configs/eslint-config/src/custom-config.ts#L22-L125)
