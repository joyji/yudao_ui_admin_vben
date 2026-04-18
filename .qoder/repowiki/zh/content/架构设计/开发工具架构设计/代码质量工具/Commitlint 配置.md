# Commitlint 配置

<cite>
**本文引用的文件**
- [.commitlintrc.js](file://.commitlintrc.js)
- [index.mjs（Commitlint 配置）](file://internal/lint-configs/commitlint-config/index.mjs)
- [package.json（Commitlint 配置包）](file://internal/lint-configs/commitlint-config/package.json)
- [package.json（根工作区）](file://package.json)
- [lefthook.yml](file://lefthook.yml)
- [git.ts（Git 工具）](file://internal/node-utils/src/git.ts)
- [.github/semantic.yml](file://.github/semantic.yml)
- [.changeset/config.json](file://.changeset/config.json)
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
10. [附录：提交规范与最佳实践](#附录提交规范与最佳实践)

## 简介
本文件系统化梳理 yudao-ui-admin-vben 项目中 Commitlint 的配置架构与实现原理，重点覆盖：
- 基于 Conventional Commits 的提交信息规范化规则
- 提交信息检查规则、自定义函数规则与交互式提交提示
- 与 Lefthook、Changesets、Release Drafter 等工具链的集成方式
- 提交规范示例、配置指南与团队协作最佳实践

## 项目结构
Commitlint 配置采用“内部共享配置包 + 根目录入口”的分层设计：
- 根目录通过 .commitlintrc.js 导出内部配置包的默认导出，确保所有子包复用统一规则
- 内部配置包提供基于 @commitlint/config-conventional 的扩展与函数式规则，并内置 cz-git 交互式提交提示
- Lefthook 在 commit-msg 阶段调用 commitlint 校验提交信息
- GitHub Actions 侧通过 semantic.yml 限定标题与提交类型，配合 Changesets/Release Drafter 实现版本发布与变更日志生成

```mermaid
graph TB
A[".commitlintrc.js"] --> B["internal/lint-configs/commitlint-config/index.mjs"]
B --> C["@commitlint/config-conventional"]
B --> D["commitlint-plugin-function-rules"]
E["lefthook.yml"] --> F["commit-msg 钩子<br/>执行 commitlint --edit $1"]
G["package.json根工作区"] --> A
H["internal/lint-configs/commitlint-config/package.json"] --> B
I[".github/semantic.yml"] --> J["GitHub Actions 语义化约束"]
K[".changeset/config.json"] --> L["版本与变更日志生成"]
```

图表来源
- [.commitlintrc.js:1-2](file://.commitlintrc.js#L1-L2)
- [index.mjs（Commitlint 配置）:31-33](file://internal/lint-configs/commitlint-config/index.mjs#L31-L33)
- [package.json（Commitlint 配置包）:25-32](file://internal/lint-configs/commitlint-config/package.json#L25-L32)
- [package.json（根工作区）:71-71](file://package.json#L71-L71)
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)

章节来源
- [.commitlintrc.js:1-2](file://.commitlintrc.js#L1-L2)
- [index.mjs（Commitlint 配置）:1-154](file://internal/lint-configs/commitlint-config/index.mjs#L1-L154)
- [package.json（Commitlint 配置包）:1-34](file://internal/lint-configs/commitlint-config/package.json#L1-L34)
- [package.json（根工作区）:1-110](file://package.json#L1-L110)
- [lefthook.yml:1-77](file://lefthook.yml#L1-L77)
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)

## 核心组件
- 根级配置入口：.commitlintrc.js 将内部配置包作为默认导出，保证全局一致性
- 内部配置包：index.mjs 定义规则集、函数式 scope 校验、交互式提交提示与默认 scope 推断
- Lefthook 集成：在 commit-msg 阶段自动触发 commitlint 校验
- GitHub 语义化约束：semantic.yml 限制 PR 标题与提交类型集合
- 版本与变更日志：Changesets 配置与 Release Drafter 协同生成

章节来源
- [.commitlintrc.js:1-2](file://.commitlintrc.js#L1-L2)
- [index.mjs（Commitlint 配置）:1-154](file://internal/lint-configs/commitlint-config/index.mjs#L1-L154)
- [package.json（Commitlint 配置包）:1-34](file://internal/lint-configs/commitlint-config/package.json#L1-L34)
- [package.json（根工作区）:1-110](file://package.json#L1-L110)
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)

## 架构总览
Commitlint 在本项目中的运行时路径如下：
- 开发者执行 pnpm commit 启动 cz-git 交互式提交
- 本地 Git 钩子 lefthook 在 commit-msg 阶段调用 commitlint 校验
- commitlint 读取 .commitlintrc.js 并加载内部配置包规则
- 内部配置包基于 @commitlint/config-conventional 扩展规则，并启用函数式规则插件
- 通过默认导出的 userConfig 应用规则与交互式提示

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant CLI as "pnpm commit"
participant CZG as "cz-git 交互式提交"
participant GH as "Git 钩子 lefthook"
participant CL as "commitlint"
participant CFG as "内部配置包"
Dev->>CLI : 运行提交命令
CLI->>CZG : 启动交互式提交
CZG-->>Dev : 生成符合规范的提交信息
Dev->>GH : 提交 commit-msg 钩子
GH->>CL : 调用 commitlint --edit $1
CL->>CFG : 加载 .commitlintrc.js 默认导出
CFG-->>CL : 返回 userConfig规则与提示
CL-->>Dev : 校验结果通过/失败
```

图表来源
- [package.json（根工作区）:43-43](file://package.json#L43-L43)
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)
- [.commitlintrc.js:1-2](file://.commitlintrc.js#L1-L2)
- [index.mjs（Commitlint 配置）:31-33](file://internal/lint-configs/commitlint-config/index.mjs#L31-L33)

## 详细组件分析

### 组件一：内部配置包（index.mjs）
该模块负责：
- 规则继承与扩展：基于 @commitlint/config-conventional，新增函数式规则与若干强制规则
- 函数式 scope 校验：动态允许的 scope 来源于工作区包名与预设值
- 交互式提交提示：集成 cz-git，支持别名、默认 scope 推断与中英提示切换
- 默认 scope 推断：通过 git 状态计算当前修改的默认 scope

关键点：
- 规则继承：extends 指向 @commitlint/config-conventional
- 插件启用：plugins 包含 commitlint-plugin-function-rules
- 函数式规则：function-rules/scope-enum 使用闭包校验 scope 是否在 allowedScopes 中
- 默认 scope 推断：根据 git status 输出解析 src 下的目录作为默认 scope
- 强制规则：header-max-length、subject-empty、type-empty 等

```mermaid
flowchart TD
Start(["加载内部配置包"]) --> LoadExt["继承 @commitlint/config-conventional"]
LoadExt --> EnablePlugin["启用 commitlint-plugin-function-rules"]
EnablePlugin --> BuildAllowedScopes["收集工作区包名与预设 scope"]
BuildAllowedScopes --> InferDefaultScope["解析 git 状态推断默认 scope"]
InferDefaultScope --> ApplyRules["应用规则集含函数式规则"]
ApplyRules --> Prompt["配置 cz-git 交互式提示"]
Prompt --> ExportCfg["导出 userConfig"]
ExportCfg --> End(["供 .commitlintrc.js 使用"])
```

图表来源
- [index.mjs（Commitlint 配置）:7-26](file://internal/lint-configs/commitlint-config/index.mjs#L7-L26)
- [index.mjs（Commitlint 配置）:106-116](file://internal/lint-configs/commitlint-config/index.mjs#L106-L116)
- [index.mjs（Commitlint 配置）:121-149](file://internal/lint-configs/commitlint-config/index.mjs#L121-L149)
- [index.mjs（Commitlint 配置）:31-85](file://internal/lint-configs/commitlint-config/index.mjs#L31-L85)

章节来源
- [index.mjs（Commitlint 配置）:1-154](file://internal/lint-configs/commitlint-config/index.mjs#L1-L154)

### 组件二：根级配置入口（.commitlintrc.js）
- 将内部配置包作为默认导出，确保所有仓库与子包共享同一套规则
- 无需额外本地配置即可生效，降低维护成本

章节来源
- [.commitlintrc.js:1-2](file://.commitlintrc.js#L1-L2)

### 组件三：Lefthook 集成（commit-msg 钩子）
- 在 commit-msg 阶段执行 commitlint --edit $1，对提交信息进行即时校验
- 与 cz-git 交互式提交配合，形成“提交即校验”的闭环

章节来源
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)

### 组件四：GitHub 语义化约束（semantic.yml）
- 限定 PR 标题与提交类型集合，与 Changesets/Release Drafter 协同
- 保证自动化版本与变更日志的一致性

章节来源
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)

### 组件五：Changesets 与 Release Drafter 配置
- Changesets 配置：关闭 commit 字段，启用 GitHub changelog，固定基础分支与快照模板
- Release Drafter：按标签分类汇总变更，生成完整变更日志

章节来源
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)
- [.github/release-drafter.yml:1-62](file://.github/release-drafter.yml#L1-L62)

## 依赖关系分析
- 根工作区依赖内部配置包（workspace:*），确保本地开发时可直接引用
- 内部配置包依赖 @commitlint/config-conventional、commitlint-plugin-function-rules、cz-git 等
- Lefthook 依赖 commitlint 可执行文件
- GitHub Actions 依赖 semantic.yml 与 Release Drafter 配置

```mermaid
graph LR
RootPkg["根工作区 package.json"] --> CommitlintCfg["内部配置包 package.json"]
CommitlintCfg --> CLI["@commitlint/cli"]
CommitlintCfg --> Conv["config-conventional"]
CommitlintCfg --> FuncRule["commitlint-plugin-function-rules"]
CommitlintCfg --> CZG["cz-git / czg"]
RootPkg --> Lefthook["lefthook.yml"]
Lefthook --> Commitlint["commitlint 可执行"]
GH["semantic.yml"] --> GHActions["GitHub Actions"]
Changeset[".changeset/config.json"] --> GHActions
```

图表来源
- [package.json（根工作区）:71-71](file://package.json#L71-L71)
- [package.json（Commitlint 配置包）:25-32](file://internal/lint-configs/commitlint-config/package.json#L25-L32)
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)

章节来源
- [package.json（根工作区）:1-110](file://package.json#L1-L110)
- [package.json（Commitlint 配置包）:1-34](file://internal/lint-configs/commitlint-config/package.json#L1-L34)
- [lefthook.yml:1-77](file://lefthook.yml#L1-L77)
- [.github/semantic.yml:1-14](file://.github/semantic.yml#L1-L14)
- [.changeset/config.json:1-19](file://.changeset/config.json#L1-L19)

## 性能考量
- 函数式规则仅在 commit-msg 阶段执行，开销极低
- 默认 scope 推断通过一次 git status 解析完成，避免重复 IO
- 交互式提交提示在本地执行，不引入远程网络请求
- 建议保持规则数量稳定，避免过度复杂的正则或函数逻辑

## 故障排查指南
常见问题与定位建议：
- 提交被拒绝但未显示明确错误
  - 检查 lefthook 是否正确安装与执行
  - 确认 .commitlintrc.js 是否正确导出内部配置包
- scope 校验失败
  - 确认提交信息中的 scope 是否在 allowedScopes 列表中
  - 若使用默认 scope 推断，请确认当前修改路径位于 src 下
- 交互式提交无法启动
  - 确认已安装 cz-git/czg，并在根工作区执行 pnpm commit
- 规则冲突或与编辑器插件不一致
  - 检查本地与工作区配置是否一致，优先以 .commitlintrc.js 为准

章节来源
- [index.mjs（Commitlint 配置）:106-116](file://internal/lint-configs/commitlint-config/index.mjs#L106-L116)
- [index.mjs（Commitlint 配置）:19-26](file://internal/lint-configs/commitlint-config/index.mjs#L19-L26)
- [package.json（根工作区）:43-43](file://package.json#L43-L43)
- [lefthook.yml:73-77](file://lefthook.yml#L73-L77)

## 结论
本项目的 Commitlint 配置通过“内部共享配置包 + Lefthook 钩子 + GitHub 语义化约束”的组合，实现了：
- 统一的 Conventional Commits 规范
- 可扩展的函数式规则与交互式提交体验
- 与 Changesets/Release Drafter 的无缝衔接
- 低侵入、易维护的团队协作基线

## 附录：提交规范与最佳实践

### 提交类型与说明（节选）
- feat：新功能
- fix：缺陷修复
- perf：性能优化
- docs：文档更新
- test：测试用例增改
- refactor：重构（非修复缺陷/非新增功能）
- build：构建流程、外部依赖变更
- ci：CI 配置、脚本
- chore：对构建过程或辅助工具的更改
- revert：回滚某次提交
- types：类型定义文件修改
- release：发布版本

章节来源
- [index.mjs（Commitlint 配置）:131-149](file://internal/lint-configs/commitlint-config/index.mjs#L131-L149)
- [.github/semantic.yml:2-13](file://.github/semantic.yml#L2-L13)

### 提交信息结构示例
- 简洁主题：type(scope): 主题行应简洁明了
- 详细描述：在空行后补充更详细的说明，必要时列出变更影响
- 关联问题：在尾部列出关联 Issue 或 PR 编号（可选）

### 配置指南
- 本地安装与初始化
  - 在根工作区执行安装与初始化脚本，确保 lefthook 安装成功
- 使用交互式提交
  - 执行 pnpm commit 启动 cz-git，按提示完成提交
- 自定义 scope
  - 若需要新增 scope，可在内部配置包的 allowedScopes 中添加
- 扩展规则
  - 如需新增规则，可在 rules 中追加；若为复杂逻辑，建议封装为函数式规则

章节来源
- [package.json（根工作区）:55-55](file://package.json#L55-L55)
- [package.json（根工作区）:43-43](file://package.json#L43-L43)
- [index.mjs（Commitlint 配置）:7-16](file://internal/lint-configs/commitlint-config/index.mjs#L7-L16)
- [index.mjs（Commitlint 配置）:86-150](file://internal/lint-configs/commitlint-config/index.mjs#L86-L150)

### 团队协作最佳实践
- 统一使用 pnpm commit 启动交互式提交，减少手写错误
- 严格遵守 type 与 scope 选择，避免滥用 chore/refactor
- 在 PR 描述中清晰说明变更动机与影响范围，便于自动化日志生成
- 定期同步内部配置包版本，确保规则一致性
