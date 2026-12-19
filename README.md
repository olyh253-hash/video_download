# video_download

[加速版发布页](https://github.com/olyh253-hash/video_download/releases/tag/v2026.12.19.1) · [历史版本](https://github.com/olyh253-hash/video_download/releases/tag/v2026.12.19) · [加速版源码和构建步骤](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19.1/VideoDownloader-speed1-source.zip)

| 系统 | 下载 | 安装与使用 |
| --- | --- | --- |
| Ubuntu 22.04 x86_64 | [Linux 1.1 加速版 · 177 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19.1/VideoDownloader-1.1-Ubuntu22.04-x86_64.tar.gz) | 解压后双击「启动下载器」，保留 lib 文件夹。默认 8 路 |
| Android 10+ ARM64 | [安卓 2.9.2-speed1 测试版 · 61.8 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19.1/LinkDownloader-2.9.2-speed1-android-arm64.apk) | 安装后打开「链接下载加速版」。与原版并存，账号需重新登录 |
| Windows 10 / 11 | [Windows 2.9.2 原版 · 100 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19/LinkDownloader-2.9.2-windows-setup.exe) | 双击安装 |
| Android 10+ ARM64 | [安卓 2.9.2 原版 · 61.8 MB](https://github.com/olyh253-hash/video_download/releases/download/v2026.12.19/LinkDownloader-2.9.2-android.apk) | 使用上游签名的原始版本 |

## 如何选择速度

Linux 版可在画质旁选择 1、4、8、16 路。建议先用 8 路，断流时改成 4 路或 1 路。HTTP 直链由 aria2 分段下载，HLS/DASH 由 yt-dlp 并发下载。服务器需要支持相应的分段方式。Linux 版支持视频、MP3，不含网盘、磁力和 Telegram。

Android 加速版调整了中小文件的分段大小，减少节点测速流量和等待，保留原有连接数选项。它采用独立的包名 `com.olyh253.vdl` 和签名，不覆盖原版，也不自动安装原版更新。请从本仓库获取新 APK。

## 测试范围与来源

- 本地模拟限速环境中，Linux 下载 12 MiB 直链文件用时从 5.50 秒降到 1.80 秒，24 个 HLS 分片从 4.71 秒降到 1.54 秒。实际速度取决于网络、站点和文件大小。
- 安卓下载模块及相关逻辑通过 91 项回归测试，APK 已通过签名和对齐检查，尚未在真机安装验证。安装前可在发布页核对 SHA-256。
- Windows 和安卓原版来自 [Link Downloader v2.9.2](https://github.com/MoyerZhang-Claude/link-downloader/releases/tag/v2.9.2)。安卓加速版是 GPL-3.0 社区分支，复用上游已编译的界面、原生库和运行时，重新编译下载和应用更新模块。[上游源码及许可](https://github.com/MoyerZhang-Claude/link-downloader/tree/v2.9.2)。
- Linux 使用 [yt-dlp 2026.12.12](https://github.com/yt-dlp/yt-dlp/tree/2026.12.12)、[FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/b7fe65b00b) 和 [aria2](https://github.com/aria2/aria2/tree/release-1.36.0)。构建步骤、第三方组件来源和软件许可见加速版源码包及程序目录。

请仅下载自己有权保存的内容。
