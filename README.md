# JAV Shelf 插件清单

[catalog-v1.json](./catalog-v1.json) 是官方插件目录，目前收录 [FFmpeg 视频工具](./packages/javshelf.ffmpeg/1.0.0.json)。[plugins.json](./plugins.json) 单独维护 Windows x64 的 FFmpeg 运行库，也供旧版客户端读取。插件与运行库可独立更新、移除。

AI 字幕、AI 翻译、视频预览、文件去重和资源管理均处于规划阶段，详见[插件路线图](./ROADMAP.md)。

## 安装

在支持 v1 的桌面端进入「插件中心 → 发现插件」，点击「安装插件」。也可用「导入插件」选择本地 JSON。安装前会显示来源、版本、处理模式与输出范围。「我的插件」可停用或卸载插件，卸载后保留共享运行库和导出文件。

共享运行库可任选一种方式配置。

- **安装运行库**　客户端从 [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) 下载清单指定的 ZIP，核对 SHA-256 后解出 FFmpeg、FFprobe 和许可文件。
- **导入离线 ZIP**　点击「下载指定 ZIP」，将获取的原版压缩包复制到目标电脑，然后导入。重新压缩会改变校验值。
- **关联本机 FFmpeg**　选择可信的 `ffmpeg.exe`，同目录需要有 `ffprobe.exe`。解除关联不会删除本机的程序。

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

桌面安装版点击「检查更新」时读取 `kangjian-haha/jav-shelf-plugins` 仓库 `main` 分支根目录下的两份清单。只有发布到该位置后，其他用户才能在线获取新的清单。运行库版本高于托管安装的版本且摘要不同，客户端才会提供运行库更新。
