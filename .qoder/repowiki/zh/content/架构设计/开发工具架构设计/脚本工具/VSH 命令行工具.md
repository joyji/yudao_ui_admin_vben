# VSH 命令行工具

<cite>
**本文引用的文件**
- [scripts/vsh/package.json](file://scripts/vsh/package.json)
- [scripts/vsh/README.md](file://scripts/vsh/README.md)
- [scripts/vsh/bin/vsh.mjs](file://scripts/vsh/bin/vsh.mjs)
- [scripts/vsh/src/index.ts](file://scripts/vsh/src/index.ts)
- [scripts/vsh/src/check-circular/index.ts](file://scripts/vsh/src/check-circular/index.ts)
- [scripts/vsh/src/check-dep/index.ts](file://scripts/vsh/src/check-dep/index.ts)
- [scripts/vsh/src/code-workspace/index.ts](file://scripts/vsh/src/code-workspace/index.ts)
- [scripts/vsh/src/lint/index.ts](file://scripts/vsh/src/lint/index.ts)
- [scripts/vsh/src/publint/index.ts](file://scripts/vsh/src/publint/index.ts)
- [internal/node-utils/src/index.ts](file://internal/node-utils/src/index.ts)
- [internal/node-utils/src/git.ts](file://internal/node-utils/src/git.ts)
- [internal/node-utils/src/fs.ts](file://internal/node-utils/src/fs.ts)
- [internal/node-utils/src/path.ts](file://internal/node-utils/src/path.ts)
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
10. [附录：使用示例与自动化集成](#附录使用示例与自动化集成)

## 简介
VSH 是 yudao-ui-admin-vben 仓库内提供的命令行工具集，面向 Vue Vben Admin 项目的开发与管理，提供以下能力：
- 循环依赖检查：基于第三方扫描器对项目进行循环依赖检测，并支持仅检查暂存区文件。
- 依赖检查：对 monorepo 内各包执行未使用依赖分析，过滤常见开发与工具链依赖。
- 代码工作区管理：自动生成或更新 VS Code 多根工作区配置文件，并可选自动提交。
- 代码规范检查：统一调度多类 linter（格式化与静态检查），支持批量并行与修复模式。
- 发布检查：对 package.json 进行发布合规性检查，带缓存与分级输出。

## 项目结构
VSH 位于 scripts/vsh 目录，采用模块化子命令组织方式，入口通过二进制包装脚本分发，核心逻辑集中在 src 下的各子命令模块中；内部工具库位于 internal/node-utils，提供文件系统、Git、路径转换、缓存等通用能力。

```mermaid
graph TB
subgraph "VSH 包"
BIN["bin/vsh.mjs"]
PKG["package.json"]
IDX["src/index.ts"]
CC["src/check-circular/index.ts"]
CD["src/check-dep/index.ts"]
CW["src/code-workspace/index.ts"]
LINT["src/lint/index.ts"]
PUBLINT["src/publint/index.ts"]
end
subgraph "内部工具库"
NU_IDX["internal/node-utils/src/index.ts"]
NU_GIT["internal/node-utils/src/git.ts"]
NU_FS["internal/node-utils/src/fs.ts"]
NU_PATH["internal/node-utils/src/path.ts"]
end
BIN --> IDX
PKG --> BIN
IDX --> CC
IDX --> CD
IDX --> CW
IDX --> LINT
IDX --> PUBLINT
CC --> NU_GIT
CC --> NU_IDX
CD --> NU_IDX
CW --> NU_IDX
CW --> NU_FS
CW --> NU_PATH
LINT --> NU_IDX
PUBLINT --> NU_IDX
PUBLINT --> NU_FS
```

图表来源
- [scripts/vsh/bin/vsh.mjs:1-4](file://scripts/vsh/bin/vsh.mjs#L1-L4)
- [scripts/vsh/package.json:1-32](file://scripts/vsh/package.json#L1-L32)
- [scripts/vsh/src/index.ts:1-78](file://scripts/vsh/src/index.ts#L1-L78)
- [scripts/vsh/src/check-circular/index.ts:1-218](file://scripts/vsh/src/check-circular/index.ts#L1-L218)
- [scripts/vsh/src/check-dep/index.ts:1-194](file://scripts/vsh/src/check-dep/index.ts#L1-L194)
- [scripts/vsh/src/code-workspace/index.ts:1-79](file://scripts/vsh/src/code-workspace/index.ts#L1-L79)
- [scripts/vsh/src/lint/index.ts:1-55](file://scripts/vsh/src/lint/index.ts#L1-L55)
- [scripts/vsh/src/publint/index.ts:1-186](file://scripts/vsh/src/publint/index.ts#L1-L186)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/src/git.ts:1-35](file://internal/node-utils/src/git.ts#L1-L35)
- [internal/node-utils/src/fs.ts:1-40](file://internal/node-utils/src/fs.ts#L1-L40)
- [internal/node-utils/src/path.ts:1-12](file://internal/node-utils/src/path.ts#L1-L12)

章节来源
- [scripts/vsh/package.json:1-32](file://scripts/vsh/package.json#L1-L32)
- [scripts/vsh/README.md:1-57](file://scripts/vsh/README.md#L1-L57)
- [scripts/vsh/bin/vsh.mjs:1-4](file://scripts/vsh/bin/vsh.mjs#L1-L4)
- [scripts/vsh/src/index.ts:1-78](file://scripts/vsh/src/index.ts#L1-L78)

## 核心组件
- 命令注册与路由：在入口文件中集中注册所有子命令，统一帮助、版本与未知命令处理。
- 子命令模块：每个子命令独立实现，职责单一，便于维护与扩展。
- 内部工具库：封装常用操作（文件读写、Git 操作、路径转换、内容哈希）以复用。

章节来源
- [scripts/vsh/src/index.ts:24-78](file://scripts/vsh/src/index.ts#L24-L78)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

## 架构总览
VSH 采用“入口统一注册 + 子命令模块化”的架构。入口负责解析参数、校验命令存在性并运行匹配命令；各子命令通过内部工具库完成文件系统、Git、路径等基础能力调用；部分命令依赖外部扫描器或 linter。

```mermaid
sequenceDiagram
participant U as "用户"
participant BIN as "二进制入口<br/>bin/vsh.mjs"
participant IDX as "入口注册<br/>src/index.ts"
participant CMD as "子命令实现"
participant NU as "内部工具库<br/>internal/node-utils"
U->>BIN : 执行 vsh <command> [options]
BIN->>IDX : 加载 dist/index.mjs
IDX->>IDX : 解析参数/注册命令
IDX->>CMD : runMatchedCommand()
CMD->>NU : 文件/路径/Git/缓存等操作
CMD-->>U : 输出结果/日志
```

图表来源
- [scripts/vsh/bin/vsh.mjs:1-4](file://scripts/vsh/bin/vsh.mjs#L1-L4)
- [scripts/vsh/src/index.ts:24-78](file://scripts/vsh/src/index.ts#L24-L78)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

## 详细组件分析

### 循环依赖检查（check-circular）
- 功能概述：扫描项目中的循环依赖，支持仅检查暂存区文件、自定义忽略目录与扩展名、阈值控制与缓存优化。
- 关键流程：
  - 合并默认配置与用户传入配置，生成忽略模式。
  - 临时目录执行第三方扫描器，产出 JSON 结果。
  - 若启用暂存区模式，先获取暂存文件列表，再过滤出与循环依赖结果相关的文件。
  - 缓存命中则直接返回，否则写入缓存并按需打印详细结果。
  - 发现循环依赖时输出警告信息。

```mermaid
flowchart TD
START(["开始"]) --> MERGE["合并默认配置与用户配置"]
MERGE --> GENPAT["生成忽略模式字符串"]
GENPAT --> CACHEQ{"缓存命中？"}
CACHEQ --> |是| PRINT["按需打印缓存结果"] --> END(["结束"])
CACHEQ --> |否| SCAN["执行扫描器并生成临时结果文件"]
SCAN --> READ["读取临时结果(JSON)"]
READ --> STAGED{"是否仅检查暂存区？"}
STAGED --> |是| FILTER["过滤暂存文件并匹配循环依赖"] --> SAVE["写入缓存"]
STAGED --> |否| SAVE
SAVE --> PRINT2["按需打印结果"]
PRINT2 --> WARN{"是否存在循环依赖？"}
WARN --> |是| LOGWARN["输出警告"] --> END
WARN --> |否| LOGOK["输出无循环依赖"] --> END
```

图表来源
- [scripts/vsh/src/check-circular/index.ts:112-187](file://scripts/vsh/src/check-circular/index.ts#L112-L187)
- [internal/node-utils/src/git.ts:10-32](file://internal/node-utils/src/git.ts#L10-L32)

章节来源
- [scripts/vsh/src/check-circular/index.ts:1-218](file://scripts/vsh/src/check-circular/index.ts#L1-L218)
- [internal/node-utils/src/git.ts:1-35](file://internal/node-utils/src/git.ts#L1-L35)

### 依赖检查（check-dep）
- 功能概述：对 monorepo 内各包执行未使用依赖分析，过滤常见开发与工具链依赖，输出缺失依赖、未使用依赖与未使用开发依赖。
- 关键流程：
  - 合并默认忽略项（包名、匹配模式、文件模式）。
  - 并行遍历各包，跳过显式忽略的包。
  - 对每个包执行依赖检查，清理无效条目后格式化输出。
  - 统计是否有问题，若无问题输出成功信息。

```mermaid
sequenceDiagram
participant IDX as "入口"
participant CD as "依赖检查模块"
participant NU as "内部工具库"
participant DEPCHECK as "depcheck 扫描器"
IDX->>CD : 解析参数并调用 runDepcheck
CD->>NU : 获取 monorepo 包列表
loop 遍历每个包
CD->>DEPCHECK : depcheck(dir, { 忽略项 })
DEPCHECK-->>CD : unused 结果
CD->>CD : 清理无效条目/格式化输出
end
CD-->>IDX : 输出汇总/成功提示
```

图表来源
- [scripts/vsh/src/check-dep/index.ts:114-160](file://scripts/vsh/src/check-dep/index.ts#L114-L160)
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)

章节来源
- [scripts/vsh/src/check-dep/index.ts:1-194](file://scripts/vsh/src/check-dep/index.ts#L1-L194)

### 代码工作区管理（code-workspace）
- 功能概述：根据 monorepo 包动态生成 VS Code 多根工作区配置文件，支持指定缩进空格数与自动提交。
- 关键流程：
  - 获取包列表与根目录，计算相对路径并转为 POSIX 风格。
  - 输出到 monorepo 根目录下的工作区文件，格式化 JSON。
  - 可选自动提交到 Git。

```mermaid
flowchart TD
START(["开始"]) --> GETPKGS["获取包列表与根目录"]
GETPKGS --> MAPFOLDERS["映射包为工作区文件夹项"]
MAPFOLDERS --> ROOT["定位 monorepo 根目录"]
ROOT --> WRITE["输出并格式化工作区文件"]
WRITE --> COMMIT{"是否自动提交？"}
COMMIT --> |是| GITADD["git add 工作区文件"] --> END(["结束"])
COMMIT --> |否| LOG["输出更新提示"] --> END
```

图表来源
- [scripts/vsh/src/code-workspace/index.ts:23-63](file://scripts/vsh/src/code-workspace/index.ts#L23-L63)
- [internal/node-utils/src/fs.ts:4-18](file://internal/node-utils/src/fs.ts#L4-L18)
- [internal/node-utils/src/path.ts:7-9](file://internal/node-utils/src/path.ts#L7-L9)

章节来源
- [scripts/vsh/src/code-workspace/index.ts:1-79](file://scripts/vsh/src/code-workspace/index.ts#L1-L79)
- [internal/node-utils/src/fs.ts:1-40](file://internal/node-utils/src/fs.ts#L1-L40)
- [internal/node-utils/src/path.ts:1-12](file://internal/node-utils/src/path.ts#L1-L12)

### 代码规范检查（lint）
- 功能概述：统一调度多类 linter（格式化与静态检查），支持并行执行与修复模式。
- 关键流程：
  - 修复模式：依次执行样式格式化、代码格式化、语法检查、ESLint 修复。
  - 非修复模式：并发执行各 linter 的检查任务，避免阻塞。

```mermaid
flowchart TD
START(["开始"]) --> MODE{"是否修复模式？"}
MODE --> |是| FIX["顺序执行：样式格式化 -> 代码格式化 -> 语法检查 -> ESLint 修复"]
MODE --> |否| CHECK["并发执行：代码格式化检查 + 语法检查 + ESLint + 样式检查"]
FIX --> END(["结束"])
CHECK --> END
```

图表来源
- [scripts/vsh/src/lint/index.ts:12-44](file://scripts/vsh/src/lint/index.ts#L12-L44)

章节来源
- [scripts/vsh/src/lint/index.ts:1-55](file://scripts/vsh/src/lint/index.ts#L1-L55)

### 发布检查（publint）
- 功能概述：对 monorepo 内各包的 package.json 进行发布合规性检查，支持指定文件、缓存与分级输出。
- 关键流程：
  - 收集待检查的 package.json（全部或指定文件）。
  - 读取缓存，对未变更的包跳过检查。
  - 对每个包执行发布检查，记录结果与内容哈希。
  - 统计并打印各类消息（错误/警告/建议），按配置决定是否退出。

```mermaid
sequenceDiagram
participant IDX as "入口"
participant PL as "发布检查模块"
participant FS as "文件系统"
participant PUBLINT as "publint 扫描器"
IDX->>PL : 解析参数并调用 runPublint(files, { check })
PL->>FS : 读取/确保缓存文件
PL->>PL : 计算包清单与内容哈希
loop 遍历每个包
PL->>PUBLINT : publint(pkgDir, { level, strict })
PUBLINT-->>PL : messages
PL->>FS : 写入缓存
end
PL-->>IDX : 打印统计与结果/按需退出
```

图表来源
- [scripts/vsh/src/publint/index.ts:68-113](file://scripts/vsh/src/publint/index.ts#L68-L113)
- [internal/node-utils/src/fs.ts:4-18](file://internal/node-utils/src/fs.ts#L4-L18)

章节来源
- [scripts/vsh/src/publint/index.ts:1-186](file://scripts/vsh/src/publint/index.ts#L1-L186)

## 依赖关系分析
- 运行时依赖：
  - @vben/node-utils：提供文件系统、Git、路径转换、缓存等通用能力。
  - cac：命令行参数解析与子命令框架。
  - circular-dependency-scanner：循环依赖扫描器。
  - depcheck：未使用依赖扫描器。
  - publint：发布合规性检查工具。
- 二进制入口：通过 bin/vsh.mjs 加载打包后的入口模块，实现跨平台可执行。

```mermaid
graph LR
PKG["scripts/vsh/package.json"]
BIN["bin/vsh.mjs"]
IDX["src/index.ts"]
CC["check-circular"]
CD["check-dep"]
CW["code-workspace"]
LINT["lint"]
PUBLINT["publint"]
PKG --> BIN
BIN --> IDX
IDX --> CC
IDX --> CD
IDX --> CW
IDX --> LINT
IDX --> PUBLINT
CC --> NU["@vben/node-utils"]
CD --> NU
CW --> NU
LINT --> NU
PUBLINT --> NU
```

图表来源
- [scripts/vsh/package.json:24-30](file://scripts/vsh/package.json#L24-L30)
- [scripts/vsh/bin/vsh.mjs:1-4](file://scripts/vsh/bin/vsh.mjs#L1-L4)
- [scripts/vsh/src/index.ts:1-11](file://scripts/vsh/src/index.ts#L1-L11)

章节来源
- [scripts/vsh/package.json:1-32](file://scripts/vsh/package.json#L1-L32)
- [scripts/vsh/bin/vsh.mjs:1-4](file://scripts/vsh/bin/vsh.mjs#L1-L4)
- [scripts/vsh/src/index.ts:1-11](file://scripts/vsh/src/index.ts#L1-L11)

## 性能考量
- 并行化：依赖检查与规范检查均采用并发执行，减少整体耗时。
- 缓存：循环依赖与发布检查均内置缓存机制，避免重复扫描。
- 选择性扫描：支持仅扫描暂存区文件，降低 CI 场景下的扫描范围。
- I/O 优化：统一通过内部工具库进行文件读写与格式化，减少重复实现。

## 故障排查指南
- 未知命令：入口会列出可用命令并提示错误，确认拼写与可用命令列表。
- 扫描器失败：循环依赖扫描器在无结果时返回空，不会抛错；若出现异常请检查输入路径与忽略模式。
- 依赖检查报错：确认 monorepo 包结构与权限，必要时调整忽略项。
- 发布检查退出：非检查模式下若有错误会退出进程；如需仅收集问题可在命令中使用相应选项。
- Git 相关：获取暂存区文件失败时会回退为空列表，请检查 Git 环境与权限。

章节来源
- [scripts/vsh/src/index.ts:44-56](file://scripts/vsh/src/index.ts#L44-L56)
- [scripts/vsh/src/check-circular/index.ts:77-84](file://scripts/vsh/src/check-circular/index.ts#L77-L84)
- [scripts/vsh/src/publint/index.ts:171-174](file://scripts/vsh/src/publint/index.ts#L171-L174)
- [internal/node-utils/src/git.ts:28-31](file://internal/node-utils/src/git.ts#L28-L31)

## 结论
VSH 以模块化设计实现了从循环依赖、依赖检查、工作区管理、规范检查到发布检查的全链路工具集，结合内部工具库与外部扫描器，既保证了易用性也兼顾了性能与可维护性。推荐在本地开发与 CI 流水线中配合使用，以提升代码质量与发布稳定性。

## 附录：使用示例与自动化集成
- 安装与全局使用
  - 通过包管理器安装后，使用 vsh 命令调用各子命令。
- 本地使用
  - 在项目脚本中添加 vsh 命令，通过包管理器脚本运行。
- 子命令速览
  - vsh check-circular [--staged] [--verbose] [--threshold N] [--ignore-dirs a,b,c]
  - vsh check-dep [--ignore-packages pkg1,pkg2] [--ignore-matches match1,match2] [--ignore-patterns p1,p2]
  - vsh code-workspace [--spaces N] [--auto-commit]
  - vsh lint [--format]
  - vsh publint [...files] [--check]
- 自动化集成建议
  - 在 CI 中优先使用非修复模式进行快速检查；在本地或 PR 合并前使用修复模式进行格式化与修复。
  - 将发布检查纳入发布前检查步骤，确保 package.json 符合发布标准。
  - 利用暂存区扫描在提交钩子中快速反馈循环依赖问题。

章节来源
- [scripts/vsh/README.md:13-57](file://scripts/vsh/README.md#L13-L57)
- [scripts/vsh/src/index.ts:13-19](file://scripts/vsh/src/index.ts#L13-L19)
- [scripts/vsh/src/check-circular/index.ts:193-215](file://scripts/vsh/src/check-circular/index.ts#L193-L215)
- [scripts/vsh/src/check-dep/index.ts:166-191](file://scripts/vsh/src/check-dep/index.ts#L166-L191)
- [scripts/vsh/src/code-workspace/index.ts:65-76](file://scripts/vsh/src/code-workspace/index.ts#L65-L76)
- [scripts/vsh/src/lint/index.ts:46-52](file://scripts/vsh/src/lint/index.ts#L46-L52)
- [scripts/vsh/src/publint/index.ts:177-183](file://scripts/vsh/src/publint/index.ts#L177-L183)
