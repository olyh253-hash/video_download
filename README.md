# video_download

选择你的系统即可下载。也可以在 [Releases 发布页](https://github.com/olyh253-hash/video_download/releases/tag/v2026.12.19) 展开 **Assets**，查看安装包和 SHA-256 校验值。

| 系统 | 下载安装包 | 使用方法 |
| --- | --- | --- |
| Windows 10 / 11 | [下载 EXE · 100 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19/LinkDownloader-2.9.2-windows-setup.exe) | 双击安装 |
| Android 10 及以上 | [下载 APK · 61.8 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19/LinkDownloader-2.9.2-android.apk) | 在安卓手机上打开安装 |
| Ubuntu 22.04 x86_64 | [下载 TAR.GZ · 176 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19/VideoDownloader-Ubuntu22.04-x86_64.tar.gz) | 解压后运行「启动下载器」，保留同目录的 `lib` 文件夹 |

## 版本与来源

- **Windows 和 Android** 使用 [Link Downloader v2.9.2](https://github.com/MoyerZhang-Claude/link-downloader/releases/tag/v2.9.2) 的原版安装包，校验值与原发布页一致。[源代码与 GPL-3.0 许可证](https://github.com/MoyerZhang-Claude/link-downloader/tree/v2.9.2)。
- **Ubuntu** 使用独立的中文 GTK 界面，支持下载视频和提取 MP3，不含网盘、磁力和 Telegram 功能。界面与启动器源码在解压后的 `lib/main.py` 和 `lib/launcher.c` 中。组件包括 [yt-dlp 2026.12.12](https://github.com/yt-dlp/yt-dlp/tree/2026.12.12) 和 [FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/b7fe65b00b)（[构建脚本](https://github.com/yt-dlp/FFmpeg-Builds)）。

请仅下载自己有权保存的内容。
