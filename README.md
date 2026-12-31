# JAV Shelf 插件

这里维护 [JAV Shelf 桌面端](https://github.com/kangjian-haha/jav-shelf)的官方插件目录、版本化 JSON 插件包和 FFmpeg 运行库清单。使用插件只需打开桌面端的 **插件中心 → 发现插件**，无需克隆本仓库。

[可安装插件](#可安装插件) · [尚未实现的插件](#尚未实现的插件) · [安装与管理](#安装与管理) · [常见问题](#常见问题) · [开发和发布插件](#开发和发布插件)

## 可安装插件

当前[官方目录](./catalog-v1.json)收录 3 个插件。表中的接口版本是插件需要的主程序能力，和插件自身版本、FFmpeg 版本分别管理。

| 插件包 | 插件版本 | 接口 | 主要用途 | 依赖 |
| --- | --- | --- | --- | --- |
| [FFmpeg 视频工具](./packages/javshelf.ffmpeg/1.0.0.json) | 1.0.0 | v1 | 转码、压缩、转封装、提取音频和内嵌文字字幕 | 共享 FFmpeg 和 FFprobe |
| [AI 字幕](./packages/javshelf.subtitle/1.0.0.json) | 1.0.0 | v2 | 在本机识别对白，生成带时间轴的原文 SRT | 共享 FFmpeg 和 FFprobe、Whisper 模型 |
| [AI 翻译](./packages/javshelf.translate/1.0.0.json) | 1.0.0 | v2 | 翻译影片标题、简介及 UTF-8 SRT，导出简体中文或双语字幕 | 已配置的 AI 服务和翻译模型 |

**按输入选择工具**

- 视频里已有可提取的文字字幕轨，用 [FFmpeg 视频工具](#ffmpeg-视频工具)直接导出。
- 视频只有对白，先用 [AI 字幕](#ai-字幕)识别。只需要原文时，全程可在本地完成。
- 已有 SRT，用 [AI 翻译](#ai-翻译)直接处理，无需再提取音频或识别视频。
- 想从视频直接生成中文字幕，同时启用 AI 字幕和 AI 翻译。AI 字幕使用共享 FFmpeg 运行库提取音频，AI 翻译只处理文本。无需安装 FFmpeg 视频工具插件。

## 尚未实现的插件

以下 3 个插件处于规划阶段，**目前不能安装，也没有确定的发布日期**。它们不会出现在「发现插件」中。

| 规划项目 | 希望解决的问题 | 计划输出 | 与现有功能的区别 |
| --- | --- | --- | --- |
| 视频预览 | 不逐个打开长视频也能快速了解内容 | 从指定版本的多个时间点生成截图、拼图或短片段，可单独清理 | 当前可网页播放，也可截帧补封面，尚不能批量生成预览图集 |
| 文件去重 | 找出跨目录、文件名不同但内容完全相同的副本 | 副本位置、文件大小、可释放空间，离线文件标为待核查，不自动删除 | 当前「重复影片核查」按番号和分段归组，无法据此判断文件内容完全相同 |
| 资源管理 | 按番号、演员或年份批量整理片库 | 预览目录和命名结果、提示冲突、导出整理后的副本，保留原视频和字幕 | 当前「迁移目录」只更新索引指向，仍需用户自行搬移文件 |

后续范围见 [ROADMAP.md](./ROADMAP.md)。[提取音频示例](./examples/audio.json)用于演示本地导入，未列入官方目录。

## 安装与管理

1. 在 Windows x64 桌面端打开「插件中心 → 发现插件」。需要刷新目录时点「检查更新」。
2. 点击「安装插件」，核对来源、版本、处理方式和输出范围。离线安装可从「导入插件」选择 JSON 原始文件。官方包请保留原始字节，改动空格、换行或编码都会改变校验结果。
3. 打开「我的插件」。状态为「待配置」时，进入插件主页补齐依赖。「设置 → 插件设置」显示已启用且兼容的插件。
4. 处理片库中的文件时，在影片详情勾选具体播放版本，点击「播放文件 → 插件」。菜单会显示当前文件名和所属片库。处理片库外的文件时，从插件主页直接选择。

任务会依次执行，支持取消和打开输出位置。关闭窗口到托盘后任务继续。完全退出会停止未完成的任务并清空本次队列记录。插件有任务排队或执行时，请等任务结束或先取消，再停用、更新或卸载。

**卸载与清理**　停用保留插件包。卸载移除插件及其入口，保留原片、已生成的字幕、译文、共享运行库和模型。要释放模型与加速包空间，请在卸载前打开「设置 → 插件设置 → AI 字幕」移除相应资源。

### 资源放在哪里

在「设置 → 存储与扫描 → 插件与模型存储目录」查看当前路径和分类占用。默认目录是桌面端用户数据目录下的 `plugins`。

| 相对路径 | 内容 |
| --- | --- |
| `installed/` | 已安装的插件定义、版本和启用状态 |
| `ffmpeg.json`、`ffmpeg-<摘要>/` | 运行库记录和由应用托管的 FFmpeg 程序 |
| `speech/*.bin` | 已下载的 Whisper 语音模型 |
| `speech/whisper.cpp-*/` | 基础识别程序、人声检测组件和可选的 GPU 加速程序 |

选择空目录后点击「迁移并切换目录」。程序会先复制并校验，切换后清理旧副本，新下载也会使用新路径。支持取消和恢复默认。影片、数据库、AI 服务密钥和关联的外部程序保持原位。

## FFmpeg 视频工具

### 先配置共享运行库

打开「设置 → 播放与媒体 → FFmpeg 运行库」。这里的配置也供扫描、截帧、兼容播放和 AI 字幕使用。插件页提示缺少依赖时，点击「前往配置」，完成后可返回原任务继续操作。

| 配置方式 | 适用情况 |
| --- | --- |
| 下载并安装 | 客户端下载[运行库清单](./plugins.json)指定的 ZIP，校验后提取 FFmpeg、FFprobe 和许可文件 |
| 导入离线 ZIP | 从「高级设置 → 下载指定 ZIP」获取原包，复制到目标电脑后导入。请勿重新压缩 |
| 关联本机程序 | 选择已有的 `ffmpeg.exe`，同目录需有 `ffprobe.exe`。解除关联不会删除本机程序 |
| 高级设置 | 两个程序可分别指定完整路径。「验证并应用」会先检查两者，验证失败保留原配置 |

自定义路径优先。恢复自动选择后，会使用已有的托管或关联程序。没有安装记录时检测系统 PATH。插件更新和运行库更新分别在「插件中心」与「播放与媒体」中检查。

### 导出选项

| 处理方式 | 输出与限制 |
| --- | --- |
| H.264 / H.265 转码 | MP4 或 MKV，可调整画质、分辨率上限、帧率及编码器 |
| 仅转封装 | 保留原始音视频编码，目标容器需要兼容这些编码 |
| 提取音频 | 将第一条音轨导出为 AAC 编码的 M4A |
| 提取字幕 | 将第一条字幕轨转换为 SRT，需要文字字幕轨，图片字幕无法直接转换 |

- 分辨率默认跟随原视频。可选 4K UHD、1080p、720p 或 480p。4K 上限按横竖屏方向适配，低分辨率视频不会被放大。
- 帧率默认跟随原视频。固定帧率可选 15、23.976、24、25、29.97、30、48、50、59.94、60 或 120 fps，通过丢帧或重复帧调整。
- 编码器可选 CPU、NVIDIA NVENC、Intel QSV 或 AMD AMF。硬件编码需要显卡、驱动和运行库支持。面向 iPhone 可选择 H.265 + MP4，使用 `hvc1`、8 位 HEVC Main、AAC-LC 立体声和快速起播，实际播放能力取决于机型。
- 转码和转封装保留第一条视频轨及可用的第一条音轨。需要字幕时请单独导出。
- 默认将每份结果写到对应视频旁，也可以整批另选目录。为避免自动收录导出的视频副本，可选择片库监听范围之外的目录。遇到同名文件会停止并提示。

## AI 字幕

### 先试生成，再处理全片

1. 配好共享 FFmpeg，在「设置 → 插件设置 → AI 字幕」或插件主页的「管理模型」下载一个多语种模型。首次下载会同时安装基础识别程序和 Silero 人声检测组件。
2. 选中具体版本，打开 AI 字幕。原声语言支持日语、英语、中文和自动识别。可开启人声检测，跳过非语音片段。
3. 点击「试生成 3 分钟」，检查时间轴、对白和速度。仅原文试生成且视频超过 3 分钟时，队列会按样本耗时估算全片处理时间。实际耗时受对白密度和首次加载影响。
4. 选择仅原文、简体中文或中外双语，确认后加入队列。中文和双语输出需额外启用 AI 翻译。原文字幕会保留，翻译失败可单独重试。

### 模型和计算设备

| Whisper 模型 | 下载大小约值 | 选择建议 |
| --- | ---: | --- |
| Tiny | 74 MiB | 快速试跑，先验证流程 |
| Base | 141 MiB | CPU 或可用内存较少时先试 |
| Small | 465 MiB | 多核 CPU 的日常识别 |
| Large V3 Turbo Q5 | 547 MiB | 希望降低模型体积和显存占用时先试 |
| Large V3 Turbo | 1.51 GiB | 显存相对充足时优先试用 |
| Large V3 | 2.88 GiB | 完整模型，建议先比较耗时与识别效果 |

下载大小与运行内存、显存占用是不同指标。设置页会根据设备信息给出试用建议。各设备共用同一份模型，具体版本、下载地址和校验值见[主程序的语音资源清单](https://github.com/kangjian-haha/jav-shelf/blob/main/electron/speech-models.json)。

| 设备 | 适用场景 | 运行程序 |
| --- | --- | --- |
| 自动选择 | 默认按 CUDA、Vulkan、CPU 的顺序选择已安装且检测可用的设备 | 不会自动下载 GPU 包 |
| NVIDIA CUDA | 带兼容驱动的 NVIDIA 显卡，首次启动可能较慢 | [whisper.cpp 1.8.3 官方 CUDA 12.4 构建](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.8.3)，约 439 MiB |
| Vulkan | 支持 Vulkan 的显卡，安装模型后检测，优先选独显 | [Mark-Ohler 社区构建](https://github.com/Mark-Ohler/whisper-vulkan-windows/releases/tag/whisper-vulkan-v1.9.5)，约 14.6 MiB，可查阅[构建流程](https://github.com/Mark-Ohler/whisper-vulkan-windows/blob/aad43b203c99c383cda6b6739934b3690737dd97/.github/workflows/build.yml) |
| CPU | 无需额外的 GPU 包 | 随模型安装的基础程序 |

默认设备在插件设置中保存，任务页可临时切换。任务队列会显示实际识别设备。手动选择的 GPU 未生效时会报错。人声检测可以单独使用 CPU。

### 输出示例

假设目录里有 `IPX-127.mp4` 和 `IPX-127-LTX.mp4`。选中后者，原声语言选日语。下表列出不同任务会用到的文件名，单次任务只生成所选输出及保留的原文。

| 文件 | 内容 |
| --- | --- |
| `IPX-127-LTX.preview.ja.srt` | 前 3 分钟的日语试生成结果 |
| `IPX-127-LTX.ja.srt` | 全片日语原文，自动识别语言时后缀为 `.original.srt` |
| `IPX-127-LTX.zh-CN.srt` | 简体中文字幕 |
| `IPX-127-LTX.bilingual.srt` | 中文和原文同屏显示的双语字幕 |

默认保存在视频旁，也可另选目录。内置播放器优先匹配最长的视频文件名。外部播放器的自动加载取决于自身设置，必要时手动选择对应 SRT。

## AI 翻译

在「设置 → AI 服务」配置 DeepSeek、OpenAI 兼容服务或本机 Ollama。点击「测试连接并获取模型」，选择默认模型后点「保存 AI 服务」。服务不提供模型列表时，可以手动填写模型 ID。

兼容服务需要支持 Chat Completions 与 JSON 对象输出。可参考 [DeepSeek JSON 输出](https://api-docs.deepseek.com/guides/json_mode/)和 [Ollama 兼容接口](https://docs.ollama.com/api/openai-compatibility)。远程地址使用 HTTPS。本机 Ollama 可填 `http://127.0.0.1:11434/v1`。

| 任务 | 操作 |
| --- | --- |
| 翻译一部影片 | 详情页点「翻译资料」，选择是否包含简介。生成译文后可编辑，点击「保存译文」才会写入片库 |
| 批量翻译 | 在「全部影片 → 批量操作」勾选影片，点击「批量翻译」。会跳过已有译文的影片 |
| 翻译已有字幕 | 在插件主页选择一个或多个 UTF-8 SRT 文件，输出中文或双语 SRT，保留原字幕编号与时间轴 |
| 调整显示方式 | 「设置 → 插件设置 → AI 翻译」可选中文优先、原文优先或双语显示。中文标题可以搜索 |

本地语音识别不需要 API Key。使用在线翻译时，确认后会把所选文本发送给服务商，可能产生费用。密钥由桌面主程序加密保存。请勿将密钥写入插件包或公开的错误报告。

## 常见问题

| 现象 | 如何处理 |
| --- | --- |
| 发现页提示「需要接口 v2」 | 更新到支持 v2 的桌面客户端。刷新目录只能获取插件信息，无法为旧客户端增加新的执行能力 |
| 插件已安装，却显示「待配置」 | 视频工具检查 FFmpeg 和 FFprobe。AI 字幕还要下载本地模型。AI 翻译检查服务商和模型设置 |
| 影片详情里没有插件按钮 | 确认正在使用桌面端，并启用了带文件动作的插件。仅安装 AI 翻译时，从「翻译资料」或插件主页进入 |
| 已经生成原文，再生成双语时提示文件存在 | 直接在 AI 翻译中选择已有原文 SRT，或改用新的输出目录 |
| 离线 ZIP 校验失败 | 从「播放与媒体 → FFmpeg 运行库 → 高级设置」下载指定 ZIP。确认文件完整且未重新压缩 |

## 开发和发布插件

插件包是 UTF-8 JSON 文件。主程序提供页面、文件选择、输入校验和队列。插件只声明允许使用的能力，不能注入脚本、执行程序或自定义命令行。完整约定见[插件规范](https://github.com/kangjian-haha/jav-shelf/blob/main/docs/PLUGIN_SPEC.md)。

### 从示例开始

复制 [examples/audio.json](./examples/audio.json)，修改 `id` 和 `name`，再通过「导入插件」测试。示例将任务限制为提取音频，即使 FFmpeg 视频工具插件已卸载，也能使用共享运行库。

```json
{
  "apiVersion": 1,
  "id": "example.audio",
  "version": "1.0.0",
  "name": "提取音频",
  "contributes": {
    "movie.file.actions": [
      { "command": "open", "label": "提取音频" }
    ]
  },
  "page": {
    "type": "media.export",
    "modes": ["audio"],
    "defaultMode": "audio"
  }
}
```

- **身份和版本**　`id` 采用 `发布者.插件名`，两段都以小写英文字母开头，其余字符可用小写字母、数字或短横线。`javshelf.` 为保留前缀。`version` 使用三段非负整数。同一来源的同 ID 更新必须提高版本号，更新保留原启用状态。
- **v1 媒体导出**　第三方包使用 `apiVersion: 1` 和 `media.export`。`modes` 是 `h264`、`hevc`、`copy`、`audio`、`subtitle` 的非空无重复子集。`defaultMode` 必须包含在内。
- **文件入口**　可在 `contributes.movie.file.actions` 声明一个 `open` 动作。菜单显示插件名，`label` 用作搜索别名。省略整个 `contributes` 时只能从插件中心打开。
- **v2 AI 页面**　目前仅开放给与官方目录校验一致的 `javshelf.subtitle` 和 `javshelf.translate`。更改本地包的接口版本不能获得 AI 权限。

### 维护清单

| 文件 | 维护内容 |
| --- | --- |
| [catalog-v1.json](./catalog-v1.json) | 官方插件目录。每项包含 `id`、`name`、`description`、`version`、`apiVersion`、`path`、`size`、`sha256` |
| [packages](./packages) | 按 `packages/<id>/<version>.json` 存放插件包。目录格式版本与包的接口版本独立 |
| [plugins.json](./plugins.json) | Windows x64 的 FFmpeg 运行库清单，沿用旧版文件名。保存构建号、平台、ZIP 地址、字节数和 SHA-256 |
| [examples](./examples) | 可本地导入的开发示例，独立于官方目录 |

发布新版本时创建新的包文件，保持 UTF-8 和 LF 换行。先确认包文件可获取，再更新目录。不要原地修改已有的版本文件。目录中的 ID、名称、版本和接口版本必须与包一致。

在本仓库根目录运行以下 PowerShell 命令，可逐项核对文件长度和摘要。

```powershell
$ErrorActionPreference = 'Stop'
$catalog = Get-Content -LiteralPath .\catalog-v1.json -Raw -Encoding UTF8 | ConvertFrom-Json
foreach ($item in $catalog.plugins) {
    $file = Get-Item -LiteralPath $item.path
    $hash = (Get-FileHash -LiteralPath $file.FullName -Algorithm SHA256).Hash.ToLowerInvariant()
    if ($file.Length -ne $item.size -or $hash -cne $item.sha256) {
        throw "插件包与目录不一致 $($item.path)"
    }
    Write-Output "通过 $($item.id) $($item.version)"
}
```

维护 FFmpeg 运行库时，使用主程序支持的 [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) Windows x64 GPL 静态 ZIP。核对下载地址、文件长度、SHA-256，以及 ZIP 顶层目录中的 `bin/ffmpeg.exe`、`bin/ffprobe.exe` 和 `LICENSE.txt`。顶层目录名应与 ZIP 去掉扩展名后的文件名一致。发布前检查上游文件保留期限和 [FFmpeg 许可说明](https://ffmpeg.org/legal.html)。

### 本地联调

将本仓库和主程序放在同一父目录。

```text
workspace/
├── jav-shelf/
└── jav-shelf-plugins/
```

1. 在 `jav-shelf` 根目录执行 `npm ci`，再运行 `npm run dev:electron`。
2. 在「插件中心 → 检查更新」读取本地插件目录，安装或更新插件。在「设置 → 播放与媒体」单独检查运行库更新。
3. 验证安装、启停、升级和卸载。用同一番号的两个文件检查输入是否正确，卸载其中一个插件后，确认另一个仍能使用共享运行库。
4. 发布桌面端前，在本仓库根目录同步两份快照，再到主仓库运行类型检查、测试和构建。

```powershell
Copy-Item -LiteralPath .\catalog-v1.json -Destination ..\jav-shelf\electron\catalog-v1.json
Copy-Item -LiteralPath .\plugins.json -Destination ..\jav-shelf\electron\plugins.json
```

安装版从本仓库的 `main` 分支读取更新。仅修改本地文件不会改变其他用户看到的插件目录。
