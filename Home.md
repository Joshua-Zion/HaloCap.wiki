# 🌒 HaloCap · 光圈

[![版本](https://img.shields.io/badge/version-2.4.9-blue)](https://github.com/Joshua-Zion/HaloCap/releases/latest) [![平台](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6)](https://www.microsoft.com/windows) [![语言](https://img.shields.io/badge/language-C%2B%2B20-00599C)](https://github.com/Joshua-Zion/HaloCap/tree/main/native) [![许可](https://img.shields.io/badge/license-see%20notices-lightgrey)](https://github.com/Joshua-Zion/HaloCap/blob/main/THIRD-PARTY-NOTICES.md)

在光标处展开的 Windows 效率工具——**截图、文字识别、录屏、贴图**收进一个光圈菜单。按一下快捷键，选一项，继续干活。

[📥 下载最新版](https://github.com/Joshua-Zion/HaloCap/releases/latest) · [🏠 项目主页](https://github.com/Joshua-Zion/HaloCap) · [📋 更新日志](https://github.com/Joshua-Zion/HaloCap/blob/main/CHANGELOG.md)

> [!NOTE]
> 🔒 **本机处理，不联网。** 无云服务、无遥测、无上传，不依赖 FFmpeg；除「检查更新」和主动下载高精度模型外，程序不发起网络请求。

## ✨ 亮点

- 🎯 **光标即入口**——菜单在光标位置就地展开，不用切窗口找工具。
- 🔐 **全本地**——识别、截图、录屏、贴图全在本机完成，一个字节都不上传。
- 🪶 **原生轻量**——C++20 / Win32 原生实现，主程序约 1.4 MB，不依赖 .NET。
- 🖥️ **跨屏像素级**——截图与贴图按原始像素处理，支持多显示器与混合 DPI。

## 📑 本页导航

- [🚀 一句话上手](#-一句话上手)
- [🎯 功能概览](#-功能概览)
- [💻 运行要求](#-运行要求)
- [🌿 版本与分支](#-版本与分支)

---

## 🚀 一句话上手

1. 解压发布包，双击 `HaloCap.exe`，程序驻留系统托盘（无主窗口）。
2. 按 `F6` 在光标处呼出光圈，单击扇区或按 `1` / `2` / `3` / `4` 选操作。
3. 也可直接用操作快捷键：截图 `F1`、识别 `F7`、录屏 `F8`、贴图 `F3`。
4. 右键托盘图标 →「设置…」可改快捷键、光圈大小、录制与识别参数。

> [!TIP]
> `F6` 只负责开/关光圈，**松开不会执行操作**；四个操作快捷键则直接进入对应功能。

## 🎯 功能概览

| 模块 | 能做什么 |
| --- | --- |
| **截图** | 框选或识别窗口，调整选区，放大取色，复制 / 保存 / 贴图，支持跨显示器 |
| **标注** | 画笔、荧光笔、形状、箭头、文字、马赛克、序号、橡皮擦，撤销重做 |
| **文字识别** | Windows 原生引擎 + PP-OCRv6 模型引擎，三种视图、搜索、逐行复制、贴图识别 |
| **录屏** | 区域 / 窗口录制，H.264 + AAC 的 MP4，倒计时、暂停、系统声与麦克风 |
| **贴图** | 把剪贴板里的图片 / 颜色 / 文字 / 文件路径钉到桌面，可继续标注 |
| **系统集成** | 自定义全局快捷键、三档光圈尺寸、中心拖动、托盘常驻、单实例、开机自启 |

## 💻 运行要求

- 🪟 Windows 10 1903（build 18362）及以上 / Windows 11，x64。
- 📦 免安装便携应用，不依赖 .NET / WPF；包内自带 ONNX Runtime、VC++ 运行库与内置识别模型。
- 🗣️ 原生识别引擎需对应语言的 Windows 识别组件；Windows N / KN 录屏（含 AAC）前需装 Media Feature Pack。

## 🌿 版本与分支

- `main` 是唯一维护线（2.x 原生实现，当前 **2.4.9**）。
- 1.x（WPF）已停止维护，归档在 `legacy/1.x` 分支。

---

📖 更多细节见 [常见问题](FAQ) 与 [从源码构建](Building)。
