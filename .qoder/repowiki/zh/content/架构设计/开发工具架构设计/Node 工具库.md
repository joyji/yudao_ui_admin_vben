# Node 工具库

<cite>
**本文引用的文件**
- [internal/node-utils/src/index.ts](file://internal/node-utils/src/index.ts)
- [internal/node-utils/src/path.ts](file://internal/node-utils/src/path.ts)
- [internal/node-utils/src/git.ts](file://internal/node-utils/src/git.ts)
- [internal/node-utils/src/fs.ts](file://internal/node-utils/src/fs.ts)
- [internal/node-utils/src/hash.ts](file://internal/node-utils/src/hash.ts)
- [internal/node-utils/src/formatter.ts](file://internal/node-utils/src/formatter.ts)
- [internal/node-utils/src/date.ts](file://internal/node-utils/src/date.ts)
- [internal/node-utils/src/monorepo.ts](file://internal/node-utils/src/monorepo.ts)
- [internal/node-utils/src/spinner.ts](file://internal/node-utils/src/spinner.ts)
- [internal/node-utils/src/constants.ts](file://internal/node-utils/src/constants.ts)
- [internal/node-utils/package.json](file://internal/node-utils/package.json)
- [internal/node-utils/src/__tests__/path.test.ts](file://internal/node-utils/src/__tests__/path.test.ts)
- [internal/node-utils/src/__tests__/hash.test.ts](file://internal/node-utils/src/__tests__/hash.test.ts)
- [internal/node-utils/tsconfig.json](file://internal/node-utils/tsconfig.json)
- [internal/node-utils/tsconfig.build.json](file://internal/node-utils/tsconfig.build.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性](#性能与可靠性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：扩展与自定义指南](#附录扩展与自定义指南)

## 简介
本文件面向 yudao-ui-admin-vben 内部的 Node 工具库（@vben/node-utils），系统性梳理其功能模块与实现原理，覆盖路径处理、Git 操作、文件系统操作、哈希计算、格式化、日期与时区、单测策略与质量保障、以及在多包仓库中的定位与读取能力。文档同时提供调用流程图、类图与数据流图，帮助开发者快速理解与扩展该工具库。

## 项目结构
内部工具库位于 internal/node-utils，采用按职责分层的源码组织方式：
- 核心导出入口：统一从 index.ts 导出各模块能力，并再导出常用外部依赖（如 chalk、consola、execa 等）。
- 功能模块：path、git、fs、hash、formatter、date、monorepo、spinner、constants 等。
- 测试：src/__tests__ 下包含 path 与 hash 的单元测试。
- 构建与类型配置：tsconfig.json 与 tsconfig.build.json 分别用于开发与构建时排除测试目录。

```mermaid
graph TB
A["index.ts<br/>统一导出入口"] --> B["path.ts<br/>路径转POSIX"]
A --> C["git.ts<br/>Git 操作暂存区文件"]
A --> D["fs.ts<br/>文件系统辅助JSON读写/确保文件"]
A --> E["hash.ts<br/>内容哈希MD5"]
A --> F["formatter.ts<br/>文件格式化oxfmt"]
A --> G["date.ts<br/>时区/时间工具"]
A --> H["monorepo.ts<br/>多包仓库定位/读取"]
A --> I["spinner.ts<br/>加载动画封装"]
A --> J["constants.ts<br/>符号常量"]
K["package.json<br/>依赖与导出配置"] --> A
```

图表来源
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/package.json:1-43](file://internal/node-utils/package.json#L1-L43)

章节来源
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/package.json:1-43](file://internal/node-utils/package.json#L1-L43)
- [internal/node-utils/tsconfig.json:1-7](file://internal/node-utils/tsconfig.json#L1-L7)
- [internal/node-utils/tsconfig.build.json:1-9](file://internal/node-utils/tsconfig.build.json#L1-L9)

## 核心组件
- 路径处理：提供 toPosixPath，将 Windows 风格路径转换为 POSIX 风格，便于跨平台一致处理。
- Git 操作：提供 getStagedFiles，通过 git 命令行获取暂存区变更文件列表，并进行去重与绝对路径规范化。
- 文件系统：提供 outputJSON、ensureFile、readJSON，封装 JSON 写入、文件确保存在与 JSON 解析。
- 哈希计算：提供 generatorContentHash，基于内容生成 MD5 哈希，支持截断长度。
- 文件格式化：提供 formatFile，调用 oxfmt 对目标文件进行格式化并返回格式化后的文本。
- 日期与时区：基于 dayjs 扩展 UTC 与时区插件，默认设置为 Asia/Shanghai，提供 dateUtil。
- 多包仓库：提供 findMonorepoRoot、getPackages、getPackagesSync、getPackage，基于 @manypkg/get-packages 定位 pnpm 锁文件并解析包信息。
- 加载动画：提供 spinner，包装 ora，统一成功/失败文案与生命周期管理。
- 常量：提供 UNICODE 成功/失败符号常量，便于日志输出。

章节来源
- [internal/node-utils/src/path.ts:1-12](file://internal/node-utils/src/path.ts#L1-L12)
- [internal/node-utils/src/git.ts:1-35](file://internal/node-utils/src/git.ts#L1-L35)
- [internal/node-utils/src/fs.ts:1-40](file://internal/node-utils/src/fs.ts#L1-L40)
- [internal/node-utils/src/hash.ts:1-19](file://internal/node-utils/src/hash.ts#L1-L19)
- [internal/node-utils/src/formatter.ts:1-14](file://internal/node-utils/src/formatter.ts#L1-L14)
- [internal/node-utils/src/date.ts:1-13](file://internal/node-utils/src/date.ts#L1-L13)
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)
- [internal/node-utils/src/spinner.ts:1-27](file://internal/node-utils/src/spinner.ts#L1-L27)
- [internal/node-utils/src/constants.ts:1-7](file://internal/node-utils/src/constants.ts#L1-L7)

## 架构总览
下图展示工具库的模块间关系与对外导出情况：

```mermaid
graph LR
subgraph "工具库模块"
P["path.ts"]
G["git.ts"]
FS["fs.ts"]
H["hash.ts"]
F["formatter.ts"]
D["date.ts"]
M["monorepo.ts"]
S["spinner.ts"]
C["constants.ts"]
end
IDX["index.ts<br/>统一导出"] --> P
IDX --> G
IDX --> FS
IDX --> H
IDX --> F
IDX --> D
IDX --> M
IDX --> S
IDX --> C
PKG["package.json<br/>依赖与导出映射"] --> IDX
```

图表来源
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/package.json:1-43](file://internal/node-utils/package.json#L1-L43)

## 详细组件分析

### 路径处理（toPosixPath）
- 功能：将输入路径中的反斜杠替换为 POSIX 分隔符，保持原路径语义不变。
- 典型场景：在 CI 或跨平台脚本中统一路径风格；避免 Windows 与 Unix 行为差异。
- 参数与返回：接收原始路径字符串，返回 POSIX 风格路径字符串。
- 复杂度：O(n)，n 为路径长度。
- 边界处理：对空串、仅分隔符、混合分隔符、起止分隔符、非法字符等均有测试覆盖。

```mermaid
flowchart TD
Start(["函数入口"]) --> Split["按反斜杠拆分路径"]
Split --> Join["以 POSIX 分隔符拼接"]
Join --> End(["返回结果"])
```

图表来源
- [internal/node-utils/src/path.ts:7-9](file://internal/node-utils/src/path.ts#L7-L9)

章节来源
- [internal/node-utils/src/path.ts:1-12](file://internal/node-utils/src/path.ts#L1-L12)
- [internal/node-utils/src/__tests__/path.test.ts:1-68](file://internal/node-utils/src/__tests__/path.test.ts#L1-L68)

### Git 操作（getStagedFiles）
- 功能：通过 execa 调用 git 命令，获取暂存区变更文件列表，过滤子模块，按 NUL 分隔解析，解析为绝对路径并去重。
- 关键点：禁用子模块递归、使用 --ignore-submodules、-z 输出以支持含空格/特殊字符的文件名。
- 返回值：字符串数组（绝对路径），异常时记录错误并返回空数组。
- 复杂度：近似 O(k)，k 为输出文件数量；I/O 主导。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Execa as "execa"
participant Git as "git 命令"
participant Path as "path.resolve"
Caller->>Execa : "执行 git diff --staged ... -z"
Execa->>Git : "传入参数禁用子模块/过滤器/分隔符"
Git-->>Execa : "stdoutNUL 分隔的文件名列表"
Execa-->>Caller : "返回 stdout"
Caller->>Path : "逐项解析为绝对路径"
Path-->>Caller : "返回去重后的绝对路径数组"
```

图表来源
- [internal/node-utils/src/git.ts:10-32](file://internal/node-utils/src/git.ts#L10-L32)

章节来源
- [internal/node-utils/src/git.ts:1-35](file://internal/node-utils/src/git.ts#L1-L35)

### 文件系统（outputJSON / ensureFile / readJSON）
- 功能：
  - outputJSON：确保目录存在后，序列化数据并写入 UTF-8 文件。
  - ensureFile：确保文件存在（空文件或追加），自动创建父目录。
  - readJSON：读取并解析 UTF-8 文本为 JSON。
- 异常处理：均捕获错误并抛出，便于上层统一处理。
- 复杂度：I/O 为主，mkdir 递归为 O(h)（h 为层级数），其余 O(1)。

```mermaid
flowchart TD
A["outputJSON(filePath,data,spaces)"] --> B["提取目录并递归创建"]
B --> C["序列化数据为 JSON 字符串"]
C --> D["写入文件UTF-8"]
E["ensureFile(filePath)"] --> F["递归创建目录"]
F --> G["以追加模式创建/确保文件存在"]
H["readJSON(filePath)"] --> I["读取 UTF-8 文本"]
I --> J["JSON.parse 解析"]
```

图表来源
- [internal/node-utils/src/fs.ts:4-39](file://internal/node-utils/src/fs.ts#L4-L39)

章节来源
- [internal/node-utils/src/fs.ts:1-40](file://internal/node-utils/src/fs.ts#L1-L40)

### 哈希计算（generatorContentHash）
- 功能：基于内容生成 MD5 哈希，支持截断长度。
- 参数与行为：
  - content：待哈希字符串。
  - hashLSize：可选，截断长度；未提供则返回完整十六进制哈希。
- 复杂度：O(n)，n 为内容长度。
- 测试覆盖：全量哈希、截断长度、空内容等。

```mermaid
flowchart TD
Start(["函数入口"]) --> Hash["对 content 进行 MD5 哈希"]
Hash --> Len{"是否提供长度参数？"}
Len --> |是| Slice["截取前 N 位"]
Len --> |否| Keep["保留完整哈希"]
Slice --> End(["返回结果"])
Keep --> End
```

图表来源
- [internal/node-utils/src/hash.ts:8-16](file://internal/node-utils/src/hash.ts#L8-L16)

章节来源
- [internal/node-utils/src/hash.ts:1-19](file://internal/node-utils/src/hash.ts#L1-L19)
- [internal/node-utils/src/__tests__/hash.test.ts:1-53](file://internal/node-utils/src/__tests__/hash.test.ts#L1-L53)

### 文件格式化（formatFile）
- 功能：调用 oxfmt 对目标文件进行格式化，并返回格式化后的文件内容。
- 注意：需要本地安装 oxfmt 并确保 PATH 可用。
- 复杂度：I/O 为主，取决于文件大小与格式化工具性能。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Oxfmt as "oxfmt"
participant FS as "文件系统"
Caller->>Oxfmt : "格式化 filepath"
Oxfmt-->>Caller : "格式化完成"
Caller->>FS : "读取格式化后的文件内容"
FS-->>Caller : "返回文本"
```

图表来源
- [internal/node-utils/src/formatter.ts:5-11](file://internal/node-utils/src/formatter.ts#L5-L11)

章节来源
- [internal/node-utils/src/formatter.ts:1-14](file://internal/node-utils/src/formatter.ts#L1-L14)

### 日期与时区（dateUtil）
- 功能：基于 dayjs 启用 UTC 与时区插件，默认时区设为 Asia/Shanghai，导出 dateUtil。
- 使用建议：统一时间处理，避免本地时区差异导致的问题。

章节来源
- [internal/node-utils/src/date.ts:1-13](file://internal/node-utils/src/date.ts#L1-L13)

### 多包仓库（monorepo）
- 功能：
  - findMonorepoRoot：向上查找 pnpm-lock.yaml 所在目录作为根。
  - getPackages / getPackagesSync：读取所有包信息。
  - getPackage：按包名查找指定包。
- 依赖：@manypkg/get-packages；基于工作目录解析。
- 复杂度：主要为文件系统遍历与 JSON 解析，受包数量与层级影响。

```mermaid
flowchart TD
A["findMonorepoRoot(cwd)"] --> B{"当前目录存在 pnpm-lock.yaml？"}
B --> |是| R["返回当前目录为根"]
B --> |否| P["切换到父目录"]
P --> B
R --> End(["根目录"])
C["getPackages()/getPackagesSync()"] --> D["读取根目录并解析包集合"]
E["getPackage(pkgName)"] --> F["在包集合中按 name 匹配"]
```

图表来源
- [internal/node-utils/src/monorepo.ts:14-54](file://internal/node-utils/src/monorepo.ts#L14-L54)

章节来源
- [internal/node-utils/src/monorepo.ts:1-57](file://internal/node-utils/src/monorepo.ts#L1-L57)

### 加载动画（spinner）
- 功能：封装 ora，统一标题、成功/失败文案与生命周期，支持回调异常冒泡。
- 适用场景：长耗时任务、CI 步骤、批量处理等。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Spinner as "spinner"
participant Ora as "ora"
Caller->>Spinner : "传入标题与回调"
Spinner->>Ora : "开始加载"
alt 回调成功
Spinner->>Ora : "标记成功"
Ora-->>Caller : "返回结果"
else 回调失败
Spinner->>Ora : "标记失败"
Ora-->>Caller : "抛出错误"
finally
Spinner->>Ora : "停止"
end
```

图表来源
- [internal/node-utils/src/spinner.ts:10-26](file://internal/node-utils/src/spinner.ts#L10-L26)

章节来源
- [internal/node-utils/src/spinner.ts:1-27](file://internal/node-utils/src/spinner.ts#L1-L27)

### 常量（UNICODE）
- 功能：提供成功与失败的 Unicode 符号常量，便于在日志中直观提示。
- 使用建议：结合 consola 或 chalk 输出更友好的 CLI 日志。

章节来源
- [internal/node-utils/src/constants.ts:1-7](file://internal/node-utils/src/constants.ts#L1-L7)

## 依赖关系分析
- 内部导出：index.ts 统一 re-export 各模块与外部依赖，形成稳定 API 面。
- 外部依赖：@changesets/git、@manypkg/get-packages、chalk、consola、dayjs、execa、ora、pkg-types、rimraf 等。
- 导出配置：package.json 中对 types/import/default 的导出映射，确保 ESM 场景可用。

```mermaid
graph TB
IDX["index.ts"] --> EXT["@changesets/git"]
IDX --> MP["@manypkg/get-packages"]
IDX --> CK["chalk"]
IDX --> CL["consola"]
IDX --> DJ["dayjs"]
IDX --> EX["execa"]
IDX --> OR["ora"]
IDX --> PT["pkg-types"]
IDX --> RF["rimraf"]
```

图表来源
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/package.json:30-41](file://internal/node-utils/package.json#L30-L41)

章节来源
- [internal/node-utils/src/index.ts:1-20](file://internal/node-utils/src/index.ts#L1-L20)
- [internal/node-utils/package.json:1-43](file://internal/node-utils/package.json#L1-L43)

## 性能与可靠性
- I/O 密集：fs、git、formatter 等均以文件系统与外部命令为主，性能瓶颈通常在磁盘与子进程启动开销。
- 缓存与幂等：git 与 fs 操作已具备去重与幂等（ensureFile、readJSON）特性，减少重复写入。
- 异常处理：各模块均捕获错误并抛出，便于上层统一处理；spinner 在 finally 中确保停止，避免资源泄漏。
- 可观测性：结合 consola 与 chalk 输出状态与颜色，配合 spinner 提升可观测性。

[本节为通用指导，无需具体文件引用]

## 故障排查指南
- getStagedFiles 返回空数组
  - 检查当前目录是否为 Git 仓库，是否存在暂存区文件。
  - 确认 git 命令可用且无权限问题。
  - 参考实现与错误分支：[internal/node-utils/src/git.ts:28-31](file://internal/node-utils/src/git.ts#L28-L31)
- outputJSON/ensureFile/readJSON 抛错
  - 检查文件路径权限、磁盘空间、JSON 格式合法性。
  - 参考错误捕获与抛出逻辑：[internal/node-utils/src/fs.ts:14-17](file://internal/node-utils/src/fs.ts#L14-L17)、[internal/node-utils/src/fs.ts:25-28](file://internal/node-utils/src/fs.ts#L25-L28)、[internal/node-utils/src/fs.ts:35-38](file://internal/node-utils/src/fs.ts#L35-L38)
- formatFile 无法格式化
  - 确认 oxfmt 已安装且可执行。
  - 参考调用与读取流程：[internal/node-utils/src/formatter.ts:5-11](file://internal/node-utils/src/formatter.ts#L5-L11)
- monorepo 解析失败
  - 确认 pnpm-lock.yaml 存在且可读。
  - 参考根目录查找与包读取逻辑：[internal/node-utils/src/monorepo.ts:14-46](file://internal/node-utils/src/monorepo.ts#L14-L46)

章节来源
- [internal/node-utils/src/git.ts:28-31](file://internal/node-utils/src/git.ts#L28-L31)
- [internal/node-utils/src/fs.ts:14-17](file://internal/node-utils/src/fs.ts#L14-L17)
- [internal/node-utils/src/fs.ts:25-28](file://internal/node-utils/src/fs.ts#L25-L28)
- [internal/node-utils/src/fs.ts:35-38](file://internal/node-utils/src/fs.ts#L35-L38)
- [internal/node-utils/src/formatter.ts:5-11](file://internal/node-utils/src/formatter.ts#L5-L11)
- [internal/node-utils/src/monorepo.ts:14-46](file://internal/node-utils/src/monorepo.ts#L14-L46)

## 结论
该 Node 工具库围绕“路径、Git、文件系统、哈希、格式化、日期、多包仓库、加载动画”等核心能力，提供了简洁稳定的 API。通过统一导出与完善的测试覆盖，能够有效支撑多包工程与自动化流程。建议在扩展新功能时遵循现有命名与导出风格，并补充单元测试与边界用例。

[本节为总结，无需具体文件引用]

## 附录：扩展与自定义指南
- 新增工具函数
  - 在对应模块文件中新增函数，并在 index.ts 中导出，保持 API 稳定。
  - 若涉及外部命令，优先使用 execa 并处理异常与超时。
- 质量保障
  - 为新增函数编写单元测试，覆盖正常与异常路径。
  - 使用 Vitest 的 describe/it/matchers 组织测试。
- 类型与构建
  - 在 tsconfig.build.json 中确保排除测试目录，避免打包测试文件。
  - 如需导出类型，请在 index.ts 中显式导出类型别名或接口。
- 最佳实践
  - I/O 操作统一 try/catch 并抛出，便于上层统一处理。
  - 跨平台兼容优先使用 POSIX 风格路径（参考 toPosixPath）。
  - 使用 spinner 包裹长耗时任务，提升可观测性。

[本节为通用指导，无需具体文件引用]
