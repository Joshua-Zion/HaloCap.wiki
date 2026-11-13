# HaloCap · 光圈 Wiki

HaloCap 是 Windows 上的原生效率工具：**截图 / 文字识别 / 录屏 / 贴图**，收在一个光标处展开的光圈菜单里。所有内容都在本机处理，无云服务、遥测或上传。

## 快速链接

- [下载最新版本](https://github.com/Joshua-Zion/HaloCap/releases/latest)
- [项目主页与完整说明（README）](https://github.com/Joshua-Zion/HaloCap)
- [更新日志](https://github.com/Joshua-Zion/HaloCap/blob/main/CHANGELOG.md)
- [常见问题](FAQ)
- [从源码构建](Building)

## 一句话上手

1. 解压发布包，双击 `HaloCap.exe`，程序驻留系统托盘（不弹主窗口）。
2. 按 `Ctrl+Alt+D` 呼出光圈；或直接用操作快捷键：截图 `Ctrl+Alt+A`、文字识别 `Ctrl+Alt+O`、录屏 `Ctrl+Alt+R`、贴图 `Ctrl+Alt+P`。
3. 右键托盘图标 →「设置…」修改快捷键、光圈大小、录制与识别参数。

## 功能概览

| 模块 | 能做什么 |
| --- | --- |
| 截图 | 框选或识别窗口，调整选区，放大取色，复制 / 保存 / 贴图 |
| 标注 | 画笔、荧光笔、形状、箭头、文字、马赛克、序号、橡皮擦，撤销重做 |
| 文字识别 | Windows 原生引擎或 PP-OCRv6 模型引擎；三种视图、搜索、逐行复制 |
| 录屏 | 区域 / 窗口录制，H.264 + AAC 的 MP4，支持倒计时、暂停、系统声与麦克风 |
| 贴图 | 把剪贴板里的图片 / 颜色 / 文字 / 文件路径钉到桌面，可继续标注 |

## 运行要求

- Windows 10 1903（build 18362）及以上 / Windows 11，x64。
- 免安装便携应用，不依赖 .NET；包内自带 ONNX Runtime、VC++ 运行库与内置识别模型。

## 版本与分支

- `main` 是唯一维护线（2.x 原生实现）。
- 1.x（WPF）已停止维护，归档在 `legacy/1.x` 分支。

更多细节见 [常见问题](FAQ) 与 [从源码构建](Building)。
