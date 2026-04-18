# 音乐生成 API

<cite>
**本文引用的文件**
- [apps/web-antd/src/api/ai/music/index.ts](file://apps/web-antd/src/api/ai/music/index.ts)
- [apps/web-antd/src/api/request.ts](file://apps/web-antd/src/api/request.ts)
- [apps/web-antd/src/views/ai/music/index/index.vue](file://apps/web-antd/src/views/ai/music/index/index.vue)
- [apps/web-antd/src/views/ai/music/index/mode/index.vue](file://apps/web-antd/src/views/ai/music/index/mode/index.vue)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue)
- [apps/web-antd/src/views/ai/music/index/list/index.vue](file://apps/web-antd/src/views/ai/music/index/list/index.vue)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue)
- [apps/web-antd/src/views/ai/music/index/list/songCard/index.vue](file://apps/web-antd/src/views/ai/music/index/list/songCard/index.vue)
- [packages/constants/src/biz-ai-enum.ts](file://packages/constants/src/biz-ai-enum.ts)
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
本文件为“音乐生成 API”的完整技术文档，面向希望在应用中集成智能音乐生成功能的开发者。内容覆盖音乐创作与管理、歌词与风格配置、音频合成与播放控制等能力的接口规范与实现要点，并提供参数配置、音质设置、批量生成等高级用法指导，以及音频格式支持与性能优化策略。

## 项目结构
音乐生成模块由前端页面与 API 客户端组成，核心文件分布如下：
- API 客户端与模型定义：apps/web-antd/src/api/ai/music/index.ts
- 请求客户端封装：apps/web-antd/src/api/request.ts
- 页面入口与交互编排：apps/web-antd/src/views/ai/music/index/index.vue
- 生成模式选择与表单：apps/web-antd/src/views/ai/music/index/mode/index.vue、lyric.vue
- 音乐列表与播放栏：apps/web-antd/src/views/ai/music/index/list/index.vue、audioBar/index.vue、songCard/index.vue
- 枚举常量（平台、状态等）：packages/constants/src/biz-ai-enum.ts

```mermaid
graph TB
subgraph "前端视图"
Index["index.vue<br/>页面入口"]
Mode["mode/index.vue<br/>生成模式"]
Lyric["mode/lyric.vue<br/>歌词/风格表单"]
List["list/index.vue<br/>音乐列表"]
AudioBar["list/audioBar/index.vue<br/>播放栏"]
SongCard["list/songCard/index.vue<br/>歌曲卡片"]
end
subgraph "API 层"
MusicApi["api/ai/music/index.ts<br/>音乐模型与接口"]
Request["api/request.ts<br/>请求客户端封装"]
end
subgraph "常量"
Enums["biz-ai-enum.ts<br/>平台/状态枚举"]
end
Index --> Mode
Index --> List
Mode --> Lyric
List --> SongCard
List --> AudioBar
MusicApi --> Request
Index --> MusicApi
Lyric --> MusicApi
List --> MusicApi
Enums -. 使用 .-> MusicApi
```

图表来源
- [apps/web-antd/src/views/ai/music/index/index.vue:1-29](file://apps/web-antd/src/views/ai/music/index/index.vue#L1-L29)
- [apps/web-antd/src/views/ai/music/index/mode/index.vue:1-39](file://apps/web-antd/src/views/ai/music/index/mode/index.vue#L1-L39)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue:1-103](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue#L1-L103)
- [apps/web-antd/src/views/ai/music/index/list/index.vue:1-101](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L1-L101)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:1-104](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L1-L104)
- [apps/web-antd/src/views/ai/music/index/list/songCard/index.vue:1-51](file://apps/web-antd/src/views/ai/music/index/list/songCard/index.vue#L1-L51)
- [apps/web-antd/src/api/ai/music/index.ts:1-44](file://apps/web-antd/src/api/ai/music/index.ts#L1-L44)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [packages/constants/src/biz-ai-enum.ts:1-76](file://packages/constants/src/biz-ai-enum.ts#L1-L76)

章节来源
- [apps/web-antd/src/views/ai/music/index/index.vue:1-29](file://apps/web-antd/src/views/ai/music/index/index.vue#L1-L29)
- [apps/web-antd/src/api/ai/music/index.ts:1-44](file://apps/web-antd/src/api/ai/music/index.ts#L1-L44)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [packages/constants/src/biz-ai-enum.ts:1-76](file://packages/constants/src/biz-ai-enum.ts#L1-L76)

## 核心组件
- 音乐模型与接口
  - 模型字段包含：标题、歌词、封面、音频、视频、状态、平台、模型、生成模式、风格标签、时长、公开状态、任务 ID、错误信息等。
  - 接口包括：分页查询、更新、删除。
- 请求客户端
  - 统一封装请求头、鉴权、加密、响应格式、错误处理与刷新 Token 逻辑。
- 生成模式
  - 支持“歌词模式”和“描述模式”，歌词模式提供风格标签与自定义风格输入、歌曲名称与版本选择。
- 音乐列表与播放
  - 列表页包含“我的创作”和“试听广场”两个标签页；播放栏支持播放/暂停、音量、进度条与静音控制。

章节来源
- [apps/web-antd/src/api/ai/music/index.ts:5-27](file://apps/web-antd/src/api/ai/music/index.ts#L5-L27)
- [apps/web-antd/src/api/ai/music/index.ts:29-44](file://apps/web-antd/src/api/ai/music/index.ts#L29-L44)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue:1-103](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue#L1-L103)
- [apps/web-antd/src/views/ai/music/index/list/index.vue:1-101](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L1-L101)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:1-104](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L1-L104)

## 架构总览
下图展示从页面到 API 的调用链路与播放控制流程：

```mermaid
sequenceDiagram
participant U as "用户"
participant V as "页面组件(index.vue)"
participant M as "模式组件(mode/index.vue)"
participant L as "列表组件(list/index.vue)"
participant A as "播放栏(audioBar/index.vue)"
participant API as "音乐API(api/ai/music/index.ts)"
participant REQ as "请求客户端(api/request.ts)"
U->>V : 打开音乐生成页
V->>M : 选择生成模式并填写参数
U->>M : 点击“创作音乐”
M-->>V : 返回表单数据
V->>L : 调用 generateMusic(formData)
L->>REQ : 发送生成请求含鉴权/加密
REQ-->>API : 转发至后端
API-->>REQ : 返回结果分页/列表
REQ-->>L : 返回数据
L-->>U : 展示音乐列表
U->>A : 点击播放/暂停/调节音量
A->>A : 控制 HTMLAudioElement
```

图表来源
- [apps/web-antd/src/views/ai/music/index/index.vue:13-17](file://apps/web-antd/src/views/ai/music/index/index.vue#L13-L17)
- [apps/web-antd/src/views/ai/music/index/mode/index.vue:19-21](file://apps/web-antd/src/views/ai/music/index/mode/index.vue#L19-L21)
- [apps/web-antd/src/views/ai/music/index/list/index.vue:20-46](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L20-L46)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:23-37](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L23-L37)
- [apps/web-antd/src/api/ai/music/index.ts:29-44](file://apps/web-antd/src/api/ai/music/index.ts#L29-L44)
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

## 详细组件分析

### 音乐模型与 API 接口
- 数据模型
  - 字段覆盖音乐元数据、生成参数、平台与模型信息、状态与错误信息等，便于统一管理与扩展。
- 接口方法
  - 分页查询：用于加载音乐列表。
  - 更新/删除：用于管理已生成的音乐资源。
- 参数与返回
  - 请求通过统一客户端发送，响应按约定格式解析，错误统一拦截处理。

```mermaid
classDiagram
class AiMusicApi_Music {
+number id
+number userId
+string title
+string lyric
+string imageUrl
+string audioUrl
+string videoUrl
+number status
+string gptDescriptionPrompt
+string prompt
+string platform
+string model
+number generateMode
+string tags
+number duration
+boolean publicStatus
+string taskId
+string errorMessage
}
class AiMusicApi {
+getMusicPage(params)
+updateMusic(data)
+deleteMusic(id)
}
AiMusicApi --> AiMusicApi_Music : "返回/提交"
```

图表来源
- [apps/web-antd/src/api/ai/music/index.ts:5-27](file://apps/web-antd/src/api/ai/music/index.ts#L5-L27)
- [apps/web-antd/src/api/ai/music/index.ts:29-44](file://apps/web-antd/src/api/ai/music/index.ts#L29-L44)

章节来源
- [apps/web-antd/src/api/ai/music/index.ts:5-27](file://apps/web-antd/src/api/ai/music/index.ts#L5-L27)
- [apps/web-antd/src/api/ai/music/index.ts:29-44](file://apps/web-antd/src/api/ai/music/index.ts#L29-L44)

### 请求客户端与鉴权/加密
- 请求头注入
  - 自动附加 Authorization、Accept-Language、租户 ID 等头部。
- 缓存控制
  - 对 GET 请求添加 no-cache 头以避免缓存问题。
- 加密与解密
  - 支持请求体加密与响应解密，确保敏感数据安全。
- 响应格式与错误处理
  - 统一 code/data 字段映射；认证失效自动刷新 Token；通用错误消息提示。
- 二进制响应
  - 对 blob/arraybuffer 类型响应直接透传，便于导出或下载场景。

```mermaid
flowchart TD
Start(["发起请求"]) --> AddHeaders["注入请求头<br/>Authorization/租户/语言"]
AddHeaders --> CheckGet["是否GET请求?"]
CheckGet --> |是| NoCache["添加no-cache头"]
CheckGet --> |否| EncryptCheck["是否启用加密?"]
NoCache --> EncryptCheck
EncryptCheck --> |是| EncryptReq["加密请求体并设置加密头"]
EncryptCheck --> |否| Send["发送请求"]
EncryptReq --> Send
Send --> Resp["接收响应"]
Resp --> IsBinary{"是否二进制响应?"}
IsBinary --> |是| ReturnBlob["直接返回二进制数据"]
IsBinary --> |否| DecryptResp["若需解密则解密响应"]
DecryptResp --> Format["统一响应格式(code/data)"]
Format --> AuthCheck["认证拦截: 刷新Token/重新登录"]
AuthCheck --> ErrorHandle["通用错误处理: message提示"]
ErrorHandle --> End(["完成"])
ReturnBlob --> End
```

图表来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

章节来源
- [apps/web-antd/src/api/request.ts:74-184](file://apps/web-antd/src/api/request.ts#L74-L184)

### 生成模式与参数配置
- 模式切换
  - “歌词模式”与“描述模式”通过单选按钮切换。
- 歌词模式参数
  - 歌词文本、风格标签（内置）、自定义风格（英文描述）、歌曲名称、版本（V3/V2）。
- 生成流程
  - 页面通过事件将表单数据传递给列表组件，列表组件触发生成逻辑并更新列表。

```mermaid
sequenceDiagram
participant U as "用户"
participant M as "模式组件"
participant V as "页面组件"
participant L as "列表组件"
U->>M : 选择模式/填写参数
M-->>V : 暴露formData
U->>M : 点击“创作音乐”
M-->>V : 触发generateMusic事件
V->>L : 调用generateMusic(formData)
L-->>U : 展示生成的音乐列表
```

图表来源
- [apps/web-antd/src/views/ai/music/index/mode/index.vue:13-21](file://apps/web-antd/src/views/ai/music/index/mode/index.vue#L13-L21)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue:14-23](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue#L14-L23)
- [apps/web-antd/src/views/ai/music/index/index.vue:13-17](file://apps/web-antd/src/views/ai/music/index/index.vue#L13-L17)

章节来源
- [apps/web-antd/src/views/ai/music/index/mode/index.vue:1-39](file://apps/web-antd/src/views/ai/music/index/mode/index.vue#L1-L39)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue:1-103](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue#L1-L103)
- [apps/web-antd/src/views/ai/music/index/index.vue:1-29](file://apps/web-antd/src/views/ai/music/index/index.vue#L1-L29)

### 音乐列表与播放控制
- 列表页
  - “我的创作”和“试听广场”两个标签页；加载时显示 loading；空态展示“暂无音乐”。
- 播放栏
  - 支持播放/暂停、上一首/下一首、进度条、音量与静音控制；实时更新当前播放时间。
- 卡片交互
  - 点击封面图标切换播放状态；与播放栏共享当前歌曲上下文。

```mermaid
sequenceDiagram
participant U as "用户"
participant C as "歌曲卡片(songCard)"
participant L as "列表(list)"
participant A as "播放栏(audioBar)"
U->>C : 点击封面图标
C-->>L : 触发play事件
L-->>A : 提供currentSong上下文
U->>A : 点击播放/暂停/调节音量
A->>A : 控制HTMLAudioElement
A-->>U : 实时更新currentTime/duration
```

图表来源
- [apps/web-antd/src/views/ai/music/index/list/songCard/index.vue:17-23](file://apps/web-antd/src/views/ai/music/index/list/songCard/index.vue#L17-L23)
- [apps/web-antd/src/views/ai/music/index/list/index.vue:48-50](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L48-L50)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:23-37](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L23-L37)

章节来源
- [apps/web-antd/src/views/ai/music/index/list/index.vue:1-101](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L1-L101)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:1-104](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L1-L104)
- [apps/web-antd/src/views/ai/music/index/list/songCard/index.vue:1-51](file://apps/web-antd/src/views/ai/music/index/list/songCard/index.vue#L1-L51)

### 音频格式支持与播放控制
- 播放器基础
  - 使用原生 HTMLAudioElement，支持 autoplay/paused/currentTime/volume/muted 等属性。
- 控制项
  - 播放/暂停、上一首/下一首、进度条拖动、音量滑块、静音切换。
- 时间显示
  - 通过时间更新事件计算并格式化当前播放时间。

章节来源
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:14-37](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L14-L37)

## 依赖关系分析
- 组件耦合
  - 页面组件通过事件向列表组件传递参数；列表组件通过 API 客户端访问后端；播放栏通过上下文共享当前歌曲。
- 外部依赖
  - 请求客户端封装统一的鉴权、加密、响应格式与错误处理，降低各页面的重复实现。
- 平台与状态
  - 枚举常量提供平台与状态的统一定义，便于扩展与维护。

```mermaid
graph LR
Index["index.vue"] --> Mode["mode/index.vue"]
Mode --> Lyric["mode/lyric.vue"]
Index --> List["list/index.vue"]
List --> SongCard["songCard/index.vue"]
List --> AudioBar["audioBar/index.vue"]
List --> MusicApi["api/ai/music/index.ts"]
MusicApi --> Request["api/request.ts"]
Enums["biz-ai-enum.ts"] -. 引用 .-> MusicApi
```

图表来源
- [apps/web-antd/src/views/ai/music/index/index.vue:1-29](file://apps/web-antd/src/views/ai/music/index/index.vue#L1-L29)
- [apps/web-antd/src/views/ai/music/index/mode/index.vue:1-39](file://apps/web-antd/src/views/ai/music/index/mode/index.vue#L1-L39)
- [apps/web-antd/src/views/ai/music/index/mode/lyric.vue:1-103](file://apps/web-antd/src/views/ai/music/index/mode/lyric.vue#L1-L103)
- [apps/web-antd/src/views/ai/music/index/list/index.vue:1-101](file://apps/web-antd/src/views/ai/music/index/list/index.vue#L1-L101)
- [apps/web-antd/src/views/ai/music/index/list/songCard/index.vue:1-51](file://apps/web-antd/src/views/ai/music/index/list/songCard/index.vue#L1-L51)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:1-104](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L1-L104)
- [apps/web-antd/src/api/ai/music/index.ts:1-44](file://apps/web-antd/src/api/ai/music/index.ts#L1-L44)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [packages/constants/src/biz-ai-enum.ts:1-76](file://packages/constants/src/biz-ai-enum.ts#L1-L76)

章节来源
- [apps/web-antd/src/api/ai/music/index.ts:1-44](file://apps/web-antd/src/api/ai/music/index.ts#L1-L44)
- [apps/web-antd/src/api/request.ts:1-208](file://apps/web-antd/src/api/request.ts#L1-L208)
- [packages/constants/src/biz-ai-enum.ts:1-76](file://packages/constants/src/biz-ai-enum.ts#L1-L76)

## 性能考虑
- 请求缓存规避
  - 对 GET 请求添加 no-cache 头，避免浏览器缓存导致的数据陈旧。
- 二进制响应直传
  - 对导出/下载类场景，直接透传 Blob/ArrayBuffer，减少中间处理开销。
- 播放器优化
  - 使用原生音频元素，避免复杂库带来的额外体积；仅在需要时更新播放状态与时间。
- 列表渲染
  - 使用虚拟滚动或分页加载，避免一次性渲染大量节点造成卡顿。

## 故障排查指南
- 鉴权失败
  - 若出现认证拦截逻辑触发，请检查 Token 是否有效或刷新机制是否正常工作。
- 加密异常
  - 若加密/解密失败，请确认加密开关与响应头一致，并检查服务端返回格式。
- 错误提示
  - 通用错误拦截会根据响应中的错误字段进行提示；若为空则依据状态码提示。
- 播放异常
  - 检查音频 URL 是否可用、浏览器是否允许自动播放、静音状态是否影响播放。

章节来源
- [apps/web-antd/src/api/request.ts:159-184](file://apps/web-antd/src/api/request.ts#L159-L184)
- [apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue:23-37](file://apps/web-antd/src/views/ai/music/index/list/audioBar/index.vue#L23-L37)

## 结论
本音乐生成 API 通过清晰的组件划分与统一的请求客户端，提供了从参数配置、生成调用到播放控制的完整能力。结合平台与状态枚举，开发者可快速扩展更多模型与风格选项，并在保证安全性与性能的前提下，集成高质量的智能音乐生成功能。

## 附录

### API 接口清单（按文件）
- 分页查询音乐
  - 方法路径：getMusicPage(params)
  - 作用：获取音乐分页数据
  - 文件：apps/web-antd/src/api/ai/music/index.ts
- 更新音乐
  - 方法路径：updateMusic(data)
  - 作用：更新音乐信息
  - 文件：apps/web-antd/src/api/ai/music/index.ts
- 删除音乐
  - 方法路径：deleteMusic(id)
  - 作用：删除指定音乐
  - 文件：apps/web-antd/src/api/ai/music/index.ts

章节来源
- [apps/web-antd/src/api/ai/music/index.ts:29-44](file://apps/web-antd/src/api/ai/music/index.ts#L29-L44)

### 参数与配置建议
- 音乐风格
  - 使用内置风格标签或自定义英文描述；避免使用具体艺人名，优先描述流派与氛围。
- 版本选择
  - V3/V2 版本在不同平台表现可能差异，建议按平台特性选择。
- 音质与格式
  - 播放器基于原生音频元素，推荐使用广泛兼容的音频格式；如需导出请通过二进制响应处理。
- 批量生成
  - 建议采用分页与异步队列方式，避免阻塞 UI；对失败任务记录错误信息以便重试。

### 平台与状态枚举参考
- 平台枚举
  - 包含 Suno、OpenAI、Ollama、StableDiffusion、Midjourney 等平台键值
- 音乐状态枚举
  - 进行中、已完成、已失败
- 模型类型枚举
  - 语音/音频模型类型可用于区分不同生成能力

章节来源
- [packages/constants/src/biz-ai-enum.ts:4-16](file://packages/constants/src/biz-ai-enum.ts#L4-L16)
- [packages/constants/src/biz-ai-enum.ts:61-68](file://packages/constants/src/biz-ai-enum.ts#L61-L68)
- [packages/constants/src/biz-ai-enum.ts:18-25](file://packages/constants/src/biz-ai-enum.ts#L18-L25)