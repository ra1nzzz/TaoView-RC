# TaoView

> 原生、克制、轻盈的 **Windows 11** 空间桌面套件 —— 零浏览器内核（无 WebView2）、零 WinForms、零 DLL 注入，独立单进程呈现流畅毛玻璃与光学液态玻璃桌面体验。

[![Latest Release](https://img.shields.io/github/v/release/ra1nzzz/TaoView-RC?display_name=tag&style=flat-square&color=0091FF)](https://github.com/ra1nzzz/TaoView-RC/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(x64)-0078D4?style=flat-square)
![Runtime](https://img.shields.io/badge/Runtime-Native%20.NET%208%20WPF-30D158?style=flat-square)

**[前往 Releases 下载最新安装包 (`TaoView-Setup-x.y.z-win-x64.exe`)](https://github.com/ra1nzzz/TaoView-RC/releases/latest)**

---

## 关于本仓库

**`TaoView-RC`** 为 **TaoView** 的官方**公开发布与自动更新仓库**，专门用于分发经过完整自检与 SHA-256 校验的正式版安装程序（`TaoView-Setup-*-win-x64.exe`）与校验清单（`SHA256SUMS.txt`）。

---

## 核心特性

### 1. 双主题光学材质：`MagicTheme` & `LiquidGlass`
- **`MagicTheme`（经典深炭 · 默认）**：中性深炭磨砂玻璃与克制单点 `#3D7FFF` 流光高亮，高对比度低视觉干扰。
- **`LiquidGlass`（Glissé 液态玻璃）**：原生 WPF 移植 [Glissé](https://glisse.kelvinzhang.com/) 光学模型——超椭圆（Squircle）有符号距离场、对角方向高光折射（`facing = |nx + ny|`）与微距色散边缘，全面覆盖桌面小组件、顶栏、Dock 胶囊、设置中心、魔法面板、右键菜单与弹层。
- 支持在 **设置中心 → 常规与启动 → 外观与流光色板 → 界面主题** 免重启实时切换，并与 **玻璃不透明度** 滑块联动。

### 2. 顶部状态栏（TopBar）
- 通过原生 `SHAppBarMessage` 预留顶部安全工作区，最大化窗口绝不遮挡。
- 集成空间品牌中枢（含流光球）、前台应用与图标、CPU / RAM 实时指标、网络与 Wi-Fi/代理状态、蓝牙设备、音量滑块、输入法中英状态与农历日历弹窗。

### 3. 悬浮 Dock 与系统托盘桥接
- Squircle 玻璃底座合成、余弦波浪悬停放大、Dock 回收站右键一键清空（含容量/文件计数确认）、智能防遮挡自动隐藏。
- 原生开始菜单精确悬浮在 Dock 上方，平滑桥接 Windows 系统溢出托盘图标。

### 4. 开放微栅格桌面与跨页收纳卡
- 自由微栅格图标排版，支持单行 `+` 智能省略与悬停前置显示完整名称。
- 跨页常驻收纳卡与自动溢出收纳卡，支持磁吸拖入整理、桌面即输即搜及自定义全局翻页快捷键。

### 5. 原生桌面小组件 & AI 魔法面板
- 内置天气时钟、CPU/GPU 仪表盘、RAM/SSD 一键释放与白名单磁盘清理、极简月历、流光球、相册轮播、多历史版本随手便签（支持 GitHub 私有仓库 DPAPI 加密同步）。
- **魔法面板**：调用本机已安装的 AI 引擎（`agy` / `codex` / `claude` / `gemini` / `kimi`），自然语言创建并实时预览安全沙箱化的原生桌面小组件、顶栏挂件与 Dock 装饰。

### 6. 3D 神奇最小化、0 闪屏静音与动态壁纸
- 基于 `SetWinEventHook` + `Viewport3D` 的窗口收放 Genie 动画。
- 后台计划任务 / 控制台 0 闪屏隔离，同时完整保留手动打开的终端。
- 可选原生 DirectComposition / CPU Orbit Wave 流光动态壁纸（全屏自动暂停、极低空闲功耗）。

---

## 系统要求与安装

- **操作系统**：Windows 11（x64，推荐 22H2 及以上；兼容高分屏 DPI 缩放）
- **安装方式**：下载 [Latest Release](https://github.com/ra1nzzz/TaoView-RC/releases/latest) 中的 `TaoView-Setup-<version>-win-x64.exe`（自包含完整运行时，开箱即用）。
- **应用内更新**：在 **设置中心 → 运行状态与关于 → 软件更新** 中点击「检查更新」，程序会自动比对本仓库最新发布版本、校验 `SHA256SUMS.txt` 并下载安装。

---

## 安全退出与系统还原

TaoView 对系统桌面状态的所有调整（顶栏工作区、原生任务栏自动隐藏、原生桌面图标显示等）均会在应用数据目录生成原子备份：
- 通过顶栏品牌菜单、设置中心左侧「安全退出并恢复原生桌面」、Dock 右键或托盘右键点击 **退出并恢复原生桌面**，都会立即无条件还原原始 Windows 桌面状态。

---

## 作者

**弈韬**

- GitHub：[https://github.com/ra1nzzz](https://github.com/ra1nzzz)
- X（Twitter）：[https://x.com/yitaoreal](https://x.com/yitaoreal)
- 个人网站：[https://ytaiv.com](https://ytaiv.com)
