# 🔧 从源码构建

HaloCap 2.0 是 C++20 / Win32 原生实现，源码在仓库的 `native/` 目录。1.x 的 WPF 实现已归档到 `legacy/1.x` 分支，不在此构建。

## 📑 本页导航

- [💻 环境](#-环境)
- [🔨 构建与测试](#-构建与测试)
- [📦 发布打包](#-发布打包)
- [🗂️ 目录结构](#-目录结构)

---

## 💻 环境

- 🪟 Windows 10 1903+ / Windows 11，x64。
- 🛠️ Visual Studio 2022 Build Tools（MSVC 14.4x + Windows SDK 10.0.26100）。
- ⚙️ CMake 3.25+ 与 Ninja。
- 📦 ONNX Runtime 的二进制随仓库放在 `native/third_party/onnxruntime`，构建不需要联网。

> [!NOTE]
> 完整的内置识别模型在 `native/models/ppocrv6-tiny-1`（PP-OCRv6 tiny），随源码一起提供。

## 🔨 构建与测试

```bat
cd native
build.cmd
```

`build.cmd` 进入 vcvars64，用 CMake + Ninja 构建全部目标并跑单元测试；Debug 产物在 `native/build/app/HaloCap.exe`。

```bat
ctest --test-dir native\build --output-on-failure
```

18 组单元测试覆盖坐标与选区、标注与马赛克、设置与 JSON、热键策略、录制会话与音频策略、托盘菜单模型等。另有运行时自检（写 `KEY=value` 报告与证明图）：

```bat
HaloCap.exe --selftest --report out.txt
HaloCap.exe --screenshot-selftest proof.png
HaloCap.exe --ocr-selftest proof.png
HaloCap.exe --recording-ui-selftest proof.png
HaloCap.exe --tray-menu-selftest proof.png
```

## 📦 发布打包

```bat
cd native
build-release.cmd
```

把 `native/build-release/app/HaloCap.exe`、`onnxruntime.dll`、四个 VC 运行库（`msvcp140.dll`、`msvcp140_1.dll`、`vcruntime140.dll`、`vcruntime140_1.dll`）、`models\ppocrv6-tiny-1`（来自 `native/models/ppocrv6-tiny-1`）与 `README.txt`、`CHANGELOG.md`、`THIRD-PARTY-NOTICES.md` 一起打包为 zip。

> [!TIP]
> 发布包只放这三份文档（`README.txt` / `CHANGELOG.md` / `THIRD-PARTY-NOTICES.md`）；完整 README、发布说明等开发向文档不进包。

## 🗂️ 目录结构

```text
native/
  core/         纯逻辑：设置与 JSON、坐标与选区、标注、录制会话与音视频策略、热键、托盘菜单模型
  platform/     Win32 适配：D3D11/D2D 渲染、WGC 与桌面复制、Media Foundation、WASAPI、输入、托盘、存储
  app/          UI 与组装：选区覆盖层、贴图、OCR 窗口、光圈、录制浮层、托盘菜单、设置窗
  tests/        CTest 单元测试
  tools/        探针与自检小工具（含 logo_icon）
  models/       内置 OCR 模型（PP-OCRv6 tiny：ppocrv6-tiny-1）
```
