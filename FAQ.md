# 💬 常见问题（FAQ）

按主题分为三组，点击问题展开答案。没找到答案可到 [Issues](https://github.com/Joshua-Zion/HaloCap/issues) 提问。

> [!TIP]
> 先按 `F6` 呼出光圈、`1`~`4` 选操作是最常用的路径；下列问题是进阶场景。

## ⌨️ 快捷键与权限

<details>
<summary><b>快捷键在任务管理器等窗口前失灵？</b></summary>

前台是管理员权限程序时，普通权限进程收不到全局快捷键（Windows UIPI 限制）。解决办法（2.4.7 起）：

- 右键托盘图标 →「以管理员身份重启」临时提权（会弹一次 UAC）；
- 或在「设置 → 通用 → 启动」勾选「以管理员身份启动」，下次启动即以管理员运行，提权窗口前台也能用。

> [!IMPORTANT]
> 开机自启的实例以 `--no-elevate` 运行、不弹 UAC，因此登录后在提权窗口前台仍受限制；需要覆盖时用上面任一方式手动提权一次。已有实例运行时，新启动的进程会直接退出（单实例）。

</details>

<details>
<summary><b>呼出光圈的键会直接截图吗？</b></summary>

不会。`F6` 只负责开关光圈，松开不执行操作；要直接进入操作请用 `F1` 截图 / `F7` 识别 / `F8` 录屏 / `F3` 贴图。默认值沿用 1.x，都是单功能键，可在「设置 → 快捷键」逐项改（单键会被系统独占，设成字母/数字后该键不能再输入字符）。

</details>

## 🎥 录屏与识别

<details>
<summary><b>录屏没有声音？</b></summary>

- 系统声音走 WASAPI loopback，只录「本机正在播放」的声音；受 DRM 保护的内容系统不会交付，这类声音录不到。
- 麦克风默认关闭，需要在「设置 → 录屏 → 声音」里手动打开；两者可同开，本机混成 48kHz 立体声 AAC。
- 先看「关于 → 环境摘要」里的音频能力，发出来便于定位；设备被隐私设置拒绝或中途断开时会提示并继续录画面（完成通知标注「无音轨」）。

</details>

<details>
<summary><b>为什么是软件编码？</b></summary>

硬件 H.264 MFT 不一定存在或可用，程序会优先申请硬件编码、失败自动回退软件编码。可在「关于 → 环境摘要」里查看编码器情况。4K / 60fps 是否稳定取决于机器编码能力，负载过高会丢帧并在完成通知里报出丢帧数。

</details>

<details>
<summary><b>识别不出中文 / 准确率低？</b></summary>

- 原生引擎需要对应语言的 Windows 识别组件：到 Windows 语言设置里为该语言安装「光学字符识别」功能。
- 改用「模型识别」（PP-OCRv6）对中英混排和小字更稳，深色截图会自动反色后识别；可在设置里「下载」官方高精度模型（约 31 MB）。
- 也支持放入自己的 PP-OCR ONNX 模型目录（同一目录含 det / rec / dict，cls 可选），选中即可用。

</details>

## ✂️ 截图与贴图

<details>
<summary><b>贴图贴出来是纯文本 / 路径？</b></summary>

- 剪贴板里是文件时，图片会贴成图像（同一批文件第二次会回退成路径文本，重新复制后可再贴图）；其他文件按路径贴出。
- 「设置 → 截图与贴图 → 图片文件转为图像」若关闭，文件始终按路径文本贴出。
- 无法解码的图片、网络路径或重解析路径按路径文字显示，不会去读远程文件。

</details>

<details>
<summary><b>截图时想把托盘菜单 / 光圈一起截进去？</b></summary>

可以直接框进去。按截图 / 识别快捷键时，开着的菜单和光圈**不会被收起来**，它们的画面会合成进底图，拖框盖住即可一起截取；此时键鼠归选区，第一次框选和 `Esc` 照常生效，选区结束后菜单 / 光圈恢复原来的交互。

</details>

<details>
<summary><b>截图 / 识别能跨显示器吗？</b></summary>

可以。截图与文字识别的选区支持跨显示器框选，也能拖动选区跨屏移动，复制 / 保存 / 贴图 / 识别会按各屏内容拼接输出，显示器间隙填黑。

> [!WARNING]
> **录屏选区仍限单个屏幕。**

</details>

<details>
<summary><b>选区界面的 <code>R</code> 回退怎么用？</b></summary>

`R` 回到上一次用过的选区——选区界面一出现就能按，不必先框一块；连续按往前翻，最多 10 条。如果选区里已经有标注，需要先清空标注才能回退（换选区会把标注作废）。

</details>

## 📦 安装与数据

<details>
<summary><b>如何更新？</b></summary>

「设置 → 关于 → 检查更新」查询 GitHub Releases，有更新时在应用内下载，关闭 HaloCap 后解压覆盖到程序目录即可。也可直接到 [Releases](https://github.com/Joshua-Zion/HaloCap/releases) 手动下载最新 zip 覆盖。

</details>

<details>
<summary><b>如何卸载？</b></summary>

HaloCap 是便携应用，删除程序文件夹即可。设置与日志在 `%APPDATA%\HaloCap2\`，识别的下载模型在 `%LOCALAPPDATA%\HaloCap2\models\`，可按需手动清理。

</details>

<details>
<summary><b>数据都存在哪？</b></summary>

| 数据 | 位置 |
| --- | --- |
| 设置 | `%APPDATA%\HaloCap2\settings.json` |
| 日志 | `%APPDATA%\HaloCap2\logs\`，按天分片，超 14 天自动删 |
| OCR 模型 | 内置 `models\ppocrv6-tiny-1`；下载/自建在 `%LOCALAPPDATA%\HaloCap2\models\` |
| 录屏默认目录 | 系统「视频」目录下的 `Captures` |

</details>
