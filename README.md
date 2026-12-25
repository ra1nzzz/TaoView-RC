# TaoView

> 原生、克制、轻盈的 **Windows 11** 空间桌面套件 —— 零浏览器内核（无 WebView2）、零 WinForms、零 DLL 注入，独立单进程呈现流畅毛玻璃与光学液态玻璃桌面体验。

[![Latest Release](https://img.shields.io/github/v/release/ra1nzzz/TaoView-RC?display_name=tag&style=flat-square&color=0091FF)](https://github.com/ra1nzzz/TaoView-RC/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(x64)-0078D4?style=flat-square)
![Runtime](https://img.shields.io/badge/Runtime-Native%20.NET%2010%20WPF-30D158?style=flat-square)

**[前往 Releases 下载最新安装包 (`TaoView-Setup-2.6.4-win-x64.exe`)](https://github.com/ra1nzzz/TaoView-RC/releases/latest)**

---

## 功能演示（v2.6.4）

![TaoView v2.6.4 功能演示](media/demo-preview.gif)

**[观看 / 下载完整 1920×1200 高清演示视频 (`TaoView-v2.6.4-Demo.mp4`)](https://github.com/ra1nzzz/TaoView-RC/releases/download/v2.6.4/TaoView-v2.6.4-Demo.mp4)**

<table>
  <tr>
    <td width="50%" align="center">
      <img src="media/00-startup-animation.jpg" alt="启动星芒光爆动画" />
      <br /><sub>启动光学动画：模糊桌面 + 星尘微光 + 四角星放射光爆</sub>
    </td>
    <td width="50%" align="center">
      <img src="media/01-startup-lockup.jpg" alt="启动品牌收束动画" />
      <br /><sub>品牌收束：TaoView 图标与右上角星芒平滑落位</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="media/02-desktop-magictheme.jpg" alt="MagicTheme 桌面与内置图标包" />
      <br /><sub>MagicTheme 默认桌面：内置自动启用 tao-obsidian 黑曜石图标包与波浪底图</sub>
    </td>
    <td width="50%" align="center">
      <img src="media/03-topbar-blur-menu.jpg" alt="顶栏菜单高斯模糊" />
      <br /><sub>全界面高斯模糊背板：高对比菜单文字与透明折射质感兼得</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="media/04-desktop-liquidglass.jpg" alt="LiquidGlass 液态玻璃主题" />
      <br /><sub>LiquidGlass 液态玻璃：免重启实时热切换，通透折射与微距色散边缘</sub>
    </td>
    <td width="50%" align="center">
      <img src="media/05-settings-center.png" alt="精简设置中心" />
      <br /><sub>精简设置中心：12 → 6 大分组与页内分段标签，查找一目了然</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="media/06-extensions-center.png" alt="动态扩展中心与内置图标包" width="68%" />
      <br /><sub>动态扩展中心：内置 <b>tao-obsidian</b> 黑曜石流光图标包默认启用，支持更新检测与一键校验升级</sub>
    </td>
  </tr>
</table>

---

## 关于本仓库

**`TaoView-RC`** 为 **TaoView** 的官方**公开发布与扩展分发仓库**，专门用于分发经过完整自检与 SHA-256 校验的正式版安装程序（`TaoView-Setup-*-win-x64.exe`）、校验清单（`SHA256SUMS.txt`）与扩展包。

---

## 核心特性（v2.6.4）

### 1. 双主题光学材质与全局高斯模糊
- **`MagicTheme`（经典深炭 · 默认）**：中性深炭磨砂玻璃与克制单点 `#3D7FFF` 流光高亮。
- **`LiquidGlass`（Glissé 液态玻璃）**：原生 WPF 移植 [Glissé](https://glisse.kelvinzhang.com/) 光学模型——超椭圆（Squircle）有符号距离场、对角方向高光折射与微距色散边缘。
- **全局高斯模糊背板**：所有面板、菜单、弹窗与设置界面统一叠加多层高斯模糊背板，大幅提升阅读清晰度；支持免重启实时热切换。

### 2. 全新启动与安全退出光学转场
- **启动动画**：桌面平滑模糊并淡入星尘微光场、中心四角星光爆与放射光线，随后收束为 `TaoView` 品牌标志与右上角星芒，无缝去模糊揭示桌面。
- **安全退出动画**：隐藏外壳后在全屏模糊遮罩背后完成原生任务栏、图标与壁纸还原（消除 Explorer 闪烁），稳定后柔化消散回到原生 Windows 桌面。

### 3. 内置黑曜石图标包 & 动态扩展中心
- **开箱即用**：安装包内置官方 **`tao-obsidian` 黑曜石流光图标包**（33 枚 4× 超采样纯矢量图标），首次启动与旧版升级自动启用；用户手动停用或卸载后重启不会复活。
- **动态更新**：扩展中心不固定写死上游版本，自动拉取最新 Release、检测可用更新并支持 SHA-256 校验一键升级。

### 4. 顶栏、悬浮 Dock 与开放微栅格桌面
- 原生 `SHAppBarMessage` 预留顶部工作区，集成品牌中枢、CPU/RAM 指标、网络、蓝牙、音量、输入法与农历日历。
- 悬浮 Dock 支持 Squircle 玻璃底座、余弦波浪放大、回收站一键清空与智能防遮挡隐藏。
- 自由微栅格图标排版、单行 `+` 智能省略与悬停展开、跨页常驻收纳卡与桌面即输即搜。

### 5. 原生桌面小组件、AI 魔法面板 & 默认壁纸
- 内置天气时钟、CPU/GPU 仪表盘、RAM/SSD 一键整理与白名单磁盘清理、月历、流光球、相册轮播与多历史版本云同步便签。
- **魔法面板**：调用本机已安装的 AI 引擎（`agy` / `codex` / `claude` / `gemini` / `kimi`）自然语言生成原生桌面小组件。
- 关闭动态壁纸时默认展示丝绸波浪静态壁纸（安全退出自动还原系统原壁纸）；开启后支持 DirectComposition / Orbit Wave 动态壁纸（全屏自动暂停）。

---

## 系统要求与安装

- **操作系统**：Windows 11（x64，推荐 22H2 及以上；兼容高分屏 DPI 缩放）
- **安装方式**：下载 [Latest Release](https://github.com/ra1nzzz/TaoView-RC/releases/latest) 中的 `TaoView-Setup-2.6.4-win-x64.exe`（自包含 `.NET 10` 运行时，开箱即用）。
- **应用内更新**：在 **设置中心 → 系统与关于 → 关于与维护 → 检查更新** 一键自动校验升级。

---

## 安全退出与系统还原

TaoView 对系统桌面状态的所有调整（顶栏工作区、原生任务栏自动隐藏、原生桌面图标显示、默认静态壁纸等）均会在应用数据目录生成原子备份：
- 通过顶栏品牌菜单、设置中心左下角「安全退出并恢复原生桌面」、Dock 右键或托盘右键点击退出，都会在模糊过渡动画后无条件还原原始 Windows 桌面状态。

---

## 作者

**弈韬**

- GitHub：[https://github.com/ra1nzzz](https://github.com/ra1nzzz)
- X（Twitter）：[https://x.com/yitaoreal](https://x.com/yitaoreal)
- 个人网站：[https://ytaiv.com](https://ytaiv.com)
