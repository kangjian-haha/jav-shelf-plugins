# JAV Shelf 插件清单

[plugins.json](./plugins.json) 是 JAV Shelf 桌面端使用的插件目录。当前提供 Windows x64 的 FFmpeg 视频工具。插件界面和任务逻辑随主程序发布，用户在插件中心按需下载工具。清单中不包含脚本、命令或可执行程序。

AI 字幕、AI 翻译、视频预览、文件去重和资源管理均处于规划阶段，详见[插件路线图](./ROADMAP.md)。

## 安装

在 JAV Shelf 桌面端打开「插件中心」，任选一种方式。

- **下载并安装**　客户端从 [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases) 下载清单指定的 ZIP，核对 SHA-256 后解出 FFmpeg、FFprobe 和许可文件。
- **导入离线 ZIP**　点击「下载指定 ZIP」，将获取的原版压缩包复制到目标电脑，然后导入。重新压缩会改变校验值。
- **关联本机 FFmpeg**　选择可信的 `ffmpeg.exe`，同目录需要有 `ffprobe.exe`。解除关联不会删除本机的程序。

## 维护清单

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
```

桌面安装版点击「检查更新」时读取 `kangjian-haha/jav-shelf-plugins` 仓库 `main` 分支根目录下的 `plugins.json`。只有发布到该位置后，其他用户才能在线获取新的清单。清单版本高于托管安装的版本且摘要不同，客户端才会提供更新。
