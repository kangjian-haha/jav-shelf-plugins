# JAV Shelf 插件清单

[catalog-v1.json](./catalog-v1.json) 是官方插件目录，目前收录 [FFmpeg 视频工具](./packages/javshelf.ffmpeg/1.0.0.json)、[AI 字幕](./packages/javshelf.subtitle/1.0.0.json)和 [AI 翻译](./packages/javshelf.translate/1.0.0.json)。[plugins.json](./plugins.json) 单独维护 Windows x64 的 FFmpeg 运行库，也供旧版客户端读取。插件与运行库可独立更新、移除。

两个 AI 插件要求主程序支持接口 v2。视频预览、文件去重和资源管理见[插件路线图](./ROADMAP.md)。

## 安装

在支持 v1 的桌面端进入「插件中心 → 发现插件」，点击「安装插件」。也可用「导入插件」选择本地 JSON。安装前会显示来源、版本、处理模式与输出范围。「我的插件」可停用或卸载插件，卸载后保留共享运行库和导出文件。

AI 翻译可在影片详情翻译标题、简介，也可批量翻译资料或直接翻译 UTF-8 SRT。先在「设置 → AI 服务」配置 DeepSeek、OpenAI 兼容服务或本地 Ollama。密钥由主程序管理，请勿写入插件包。

AI 字幕可以本地识别视频对白，生成原文 SRT。首次使用需要共享 FFmpeg 运行库和本地语音模型。生成中文或双语字幕还需要启用 AI 翻译。卸载插件后保留模型、已保存译文和字幕。若要释放模型空间，请在卸载前进入「设置 → 插件设置 → AI 字幕」移除模型。

新版主程序在「AI 字幕」设置中提供默认计算设备。自动模式优先使用已安装且可用的 CUDA、Vulkan，最后选择 CPU。可选的 [CUDA 官方构建](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.8.3) 和 [Vulkan 社区构建](https://github.com/Mark-Ohler/whisper-vulkan-windows/releases/tag/whisper-vulkan-v1.9.5) 单独下载，复用同一套模型。任务页可以临时切换设备，识别完成后可在队列查看实际使用的后端。

「插件设置」仅列出已启用且兼容的插件，也可从插件卡片的设置图标进入。视频导出插件可设置默认处理方式和输出位置，AI 翻译可设置译文显示偏好。

在桌面端「设置 → 存储与扫描 → 插件与模型存储目录」查看占用，或将插件、托管运行库和已下载的模型一起迁移到空目录。迁移后立即生效，已关联的外部程序仍保留在原位置。

在「设置 → 播放与媒体 → FFmpeg 运行库」统一配置共享程序。插件缺少依赖时可以直接点击「前往配置」，完成后返回原来的插件。扫描、截帧、兼容播放、视频工具和 AI 字幕使用同一对程序。未安装或关联时自动检测系统 PATH。

- **下载并安装**　客户端从 [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) 下载清单指定的 ZIP，核对 SHA-256 后解出 FFmpeg、FFprobe 和许可文件。
- **导入离线 ZIP**　点击「下载指定 ZIP」，将获取的原版压缩包复制到目标电脑，然后导入。重新压缩会改变校验值。
- **关联本机程序**　选择可信的 `ffmpeg.exe`，同目录需要有 `ffprobe.exe`。解除关联不会删除本机的程序。
- **高级设置**　分别指定两个程序的路径，验证成功后优先使用。恢复自动选择后重新使用原有托管、关联或系统程序。

## 开发和发布插件

从 [提取音频示例](./examples/audio.json) 开始，直接导入即可测试。示例不在官方目录中，可以独立使用共享运行库。将 `id` 改成自己的 `发布者.插件名`，使用小写字母开头，可含数字和短横线。`javshelf.` 是保留命名空间。

- `apiVersion` 为 1，插件 `version` 为三段数字。同 ID 更新必须版本更高，确认更新后保留原启用状态。
- `page.type` 为 `media.export`，`modes` 可选择 `h264`、`hevc`、`copy`、`audio`、`subtitle`，`defaultMode` 必须在所选范围中。
- 可在 `contributes.movie.file.actions` 声明一个 `open` 动作。它会出现在影片详情的「播放文件 → 插件」菜单中，输入为当前选中的文件。菜单显示插件名，动作的 `label` 可用于搜索。省略整个 `contributes` 时仅从插件中心打开。v1 不接受脚本、可执行文件或自定义命令行。
- 官方包保存为 `packages/<id>/<version>.json`，使用 UTF-8 与 LF 换行。先发布包，再更新目录中的名称、描述、接口版本、插件版本、相对路径、字节数和小写 SHA-256。可用 `Get-Item` 和 `Get-FileHash -Algorithm SHA256` 核对文件。已发布的版本文件不要原地改写。

## 维护运行库清单

| 字段 | 含义 |
| --- | --- |
| `id` | 当前内置工具标识 `ffmpeg` |
| `name` | 插件中心展示的名称 |
| `version` | 数字版本和构建号，例如 `8.1.4-54` |
| `platform` | `win32-x64` |
| `url` | FFmpeg-Builds 指定日期发布的 Windows x64 GPL 静态 ZIP |
| `size` | Release 附件的字节数 |
| `sha256` | 附件 SHA-256 的 64 位小写十六进制值 |

选用 [FFmpeg 官网列出的 Windows 构建](https://ffmpeg.org/download.html)，固定版本和文件名。请检查上游的版本保留期限，优先选择月末保留版本。更新版本时一并更新地址、文件大小和摘要，核实 ZIP 内部的顶层文件夹名与压缩包文件名相同。保留上游许可文件，详见 [FFmpeg 许可说明](https://ffmpeg.org/legal.html)。

### 本地联调

将本仓库与 `jav-shelf` 放在同一父目录下。以未打包的桌面端运行时，「检查更新」读取本仓库中的清单。安装包自带一份清单快照，发版前在当前仓库执行以下 PowerShell 命令，并在主仓库重新构建。

```powershell
Copy-Item -LiteralPath .\plugins.json -Destination ..\jav-shelf\electron\plugins.json
Copy-Item -LiteralPath .\catalog-v1.json -Destination ..\jav-shelf\electron\catalog-v1.json
```

桌面安装版在「插件中心」检查插件目录更新，在「设置 → 播放与媒体」检查运行库更新。两份清单来自 `kangjian-haha/jav-shelf-plugins` 仓库的 `main` 分支。运行库版本高于托管安装的版本且摘要不同，客户端才会提供运行库更新。
