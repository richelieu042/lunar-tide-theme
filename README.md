# 月潮主题（Lunar Tide Theme）

专为**反重力**打造的冷调炭岩暗色界面主题插件，采用冰川青（`#7ec8d9`）主强调色、高对比度语义化代码配色与月夜海潮系列壁纸。

![Lunar Tide Theme 界面预览](assets/preview.webp)

## 设计亮点

- **统一的冷调炭岩层级**：画布（`#17191c`）、侧边栏（`#1f2328`）与卡片（`#272c32`）保持一致的冷灰石板层次，搭配月光色调微透细边框与状态色（链接 `#82b8f5`、成功 `#57d4ad`、警告 `#e6bc70`、错误 `#ef8585`），并支持高对比度模式。
- **清晰易辨的语法配色**：明确区分注释（`#9ba7ba`）、标点（`#bcc6d2`）、变量（`#eceff2`）、行内代码（`#a6e6ef`）、对象属性（`#bae0f7`）、标签（`#f78eb6`）、属性名（`#c2d0ff`）、属性值（`#c5edd8`）、字符串（`#9cd896`）、新增/删除（`#57d4ad` / `#ef8585`）、运算符（`#7ab2c6`）、内置符号（`#5cd3dc`）、函数（`#70ceff`）、关键字（`#ba92f8`）、正则（`#df96dd`）、类型（`#f3dea2`）、数值（`#f0be5e`）与常量（`#eb8b67`），全纯色表面均满足 WCAG AA 并兼顾色弱辨识度。
- **2K 海潮壁纸与细框玻璃阅读列**：首页与对话界面配备 2K 高清月夜海潮背景壁纸（WebP），搭配细框半透明阅读列，即使在明亮的月光高光区域也能保持清晰稳定的文字对比度。

## 安装与使用

### 1. 安装插件

- **通过 `agy` 命令行一键安装**：
  ```bash
  agy plugin install https://github.com/richelieu042/lunar-tide-theme
  ```
  后续主题有更新时，再次执行同一条安装命令即可直接覆盖升级到最新版本。
- **无命令行工具（直接克隆仓库）**：
  - **macOS / Linux**：
    ```bash
    git clone https://github.com/richelieu042/lunar-tide-theme.git ~/.gemini/config/plugins/lunar-tide-theme
    ```
  - **Windows**：
    ```powershell
    git clone https://github.com/richelieu042/lunar-tide-theme.git "$env:USERPROFILE\.gemini\config\plugins\lunar-tide-theme"
    ```
    （在 `cmd` 中可使用 `"%USERPROFILE%\.gemini\config\plugins\lunar-tide-theme"`。）
  后续主题有改动时，进入该目录执行 `git pull` 即可同步更新（反重力会自动刷新已加载的主题文件）。

### 2. 应用主题

在反重力插件管理页面确认 **`Lunar Tide Theme`** 插件处于启用状态，在主题卡片中点击 **Apply**（应用）；或前往 **Settings > Appearance > Preset**（外观设置 > 主题预设），选择 **`Lunar Tide`** 即可生效。

## 许可证

本仓库采用自定义许可证 **MIT + NO CLAUDE License (`MITNC-1.0`)**，使用、修改或分发前请查阅 [LICENSE](LICENSE) 中的完整条款。

## English Summary

**Lunar Tide Theme** is a cool charcoal-slate dark UI theme plugin for Antigravity featuring glacial-cyan (`#7ec8d9`) accents, WCAG AA high-contrast syntax and status colors, and 2K moonlit ocean tide wallpapers (WebP) with a translucent framed reading column.

### Install

```bash
# Recommended: agy CLI (re-run to upgrade)
agy plugin install https://github.com/richelieu042/lunar-tide-theme

# Or clone directly (macOS / Linux)
git clone https://github.com/richelieu042/lunar-tide-theme.git ~/.gemini/config/plugins/lunar-tide-theme

# Windows (PowerShell; use "%USERPROFILE%\.gemini\config\plugins\lunar-tide-theme" in cmd)
git clone https://github.com/richelieu042/lunar-tide-theme.git "$env:USERPROFILE\.gemini\config\plugins\lunar-tide-theme"
```

Run `git pull` inside the cloned directory to update. Enable **`Lunar Tide Theme`** in Plugins Manager and select **`Lunar Tide`** under **Settings > Appearance > Preset**.

**License:** `MITNC-1.0` (custom license; see [LICENSE](LICENSE)).
