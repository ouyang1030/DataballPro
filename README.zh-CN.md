# DataballPro

足球视频分析的桌面应用：标注比赛，在片段上画图，查看和分析追踪数据。

[![最新版本](https://img.shields.io/github/v/release/ouyang1030/DataballPro)](https://github.com/ouyang1030/DataballPro/releases/latest)
[![下载量](https://img.shields.io/github/downloads/ouyang1030/DataballPro/total)](https://github.com/ouyang1030/DataballPro/releases)
[![帮助中心](https://img.shields.io/badge/docs-Help%20Center-blue)](https://ouyang1030.github.io/DataballPro/zh-cn/)

[English](README.md) | **简体中文** | [Deutsch](README.de.md)

![比赛视频和 2D 球场并排，下方是时间线；比赛画面已模糊](pics/main_dashboard.png)

## 下载

在[最新发布页](https://github.com/ouyang1030/DataballPro/releases/latest)下载对应系统的文件。

| 系统    | 文件                                     | 要求                                          |
| ------- | ---------------------------------------- | --------------------------------------------- |
| macOS   | `aarch64.dmg`                            | macOS 13 或更新，Apple 芯片。不支持 Intel Mac |
| Windows | `x64-setup.exe`，集中管理的设备用 `.msi` | Windows 10 或 11，x64                         |
| Linux   | `amd64.AppImage`                         | x86_64，glibc 2.38 或更新，例如 Ubuntu 24.04  |

安装包自带 FFmpeg，不用另外安装。只有录制 YouTube 直播时需要 [yt-dlp](https://github.com/yt-dlp/yt-dlp)。

## 第一次打开

安装包目前没有签名，系统可能会拦下来。

**macOS** 提示应用已损坏时，在「终端」运行下面的命令，再重新打开：

```bash
xattr -cr /Applications/DataballPro.app
```

**Windows** 出现 SmartScreen 警告时，点击「更多信息」，再点击「仍要运行」。

**Linux** 要先加上可执行权限。打不开时，安装 FUSE 2（Ubuntu 24.04 上是 `libfuse2t64`）。

```bash
chmod +x DataballPro_*_amd64.AppImage
./DataballPro_*_amd64.AppImage
```

## 能做什么

- **标注**：用自己的按钮和快捷键标注比赛视频，也可以边录直播边标。在时间线上修改、筛选和回看。
- **画图**：在片段上画箭头、光圈、区域、数据名牌等。图形可以跟随球员，也可以让视频停在一帧上。结果导出成 MP4。
- **追踪数据**：导入 TRACAB 加 Opta F24/F7、TGV 加 Match XML、FIFA EFI 或 CSV，在 2D 球场上和视频同步播放，可以显示沃罗诺伊图、凸包、阵型和盯防。
- **分析**：统计传球、阶段转换、跑动和位置，比较时段和球员，计算标注者之间的一致性（Cohen's κ 和 Fleiss' κ）。
- **导出**：标注、事件和追踪数据存成 CSV 或 JSON，选中的片段合成一个 MP4。

界面有中文、英语、德语、西班牙语、法语、日语、韩语和阿拉伯语。

## 帮助

[帮助中心](https://ouyang1030.github.io/DataballPro/zh-cn/)有中文、英文和德文，可以从[快速上手](https://ouyang1030.github.io/DataballPro/zh-cn/fundamentals/getting-started/)看起。

## 更新

在 macOS 和 Windows 上，点击应用里的「检查更新...」。在 Linux 上，下载最新的 AppImage 替换旧文件。

## 你的数据

项目就是你电脑上的一个文件夹。应用不上传任何内容，球员检测也在本机运行。只有你点击检查更新，或者打开你填写的直播流和网页时，应用才会联网。

## 反馈问题

提交 [issue](https://github.com/ouyang1030/DataballPro/issues)，写明操作系统、应用版本、做了什么、出现了什么。附上日志会有帮助：

- macOS：`~/Library/Logs/com.databallpro.app/`
- Windows：`%LOCALAPPDATA%\com.databallpro.app\logs\`
- Linux：`~/.local/share/com.databallpro.app/logs/`

日志里可能有文件名和路径，附上之前请先看一遍。

## 许可证

[PolyForm Noncommercial License 1.0.0](LICENSE)：科研、教学、个人项目和其他非商业用途免费。商业用途需要另外授权，请提交 issue 联系。
