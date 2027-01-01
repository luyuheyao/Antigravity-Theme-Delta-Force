# Antigravity Theme — Delta Force // G.T.I.

![Delta Force // G.T.I. Theme Preview](preview/banner.webp)

一款为 **Google Antigravity** 打造的《三角洲行动》（Delta Force）**G.T.I. 战术终端**主题插件，配套**深色（夜战终端）**与**浅色（低眩光高对比雾灰绿）**双模式。

---

## ✨ 主题特色

- **深浅双模式无缝配对（`Delta Force // G.T.I.`）**
  - **深色夜战模式**：深碳黑金属底色 `#0B0F12` + 标志性战术翡翠荧光绿 `#12E28F` + G.T.I. 冰川青 `#56CCF2` + 曼德尔琥珀金 `#F2B84B` + 撤离大红 `#FF6B78`。
  - **浅色护眼高对比模式**：低眩光战术雾灰绿底色 `#D4DDD9` + 清晰三层面板明暗差（侧边栏 `#B9C6C1` / 卡片 `#E7EEEC`）+ 近墨黑正文 `#08120F` + 深野战翡翠绿 `#005E3E`，长时间编写代码不刺眼。
- **全色对 WCAG AA 严格校验**
  - 深色正文对比度 **14.9:1 – 16.2:1**，浅色正文对比度 **13.7:1 – 16.2:1**；主按钮、链接、行内代码、状态徽标与全部 18 项 Prism 代码语法高亮均达标。
- **三层壁纸视觉系统**
  - **主页 (`home`) & 对话区 (`chat`)**：精选《三角洲行动》官方 4K 干员实战无水印原画（含深色主页干员「液氮」冰雾激战、暗绿走廊举枪射击、浅色主页特战干员正面持狙及 5.7K 双干员滑铲对枪；经 `.webp` 无损级压缩优化，并针对对话中央阅读栏定制平顶高斯防干扰遮罩，既保证正文清晰可读，又让两侧干员立体突出）。
  - **阅读栏边框 (`chatColumn`)**：纯 CSS 动态矢量 SVG 45° 切角战术 HUD 边角框与刻度标尺，自适应任意窗口与侧边栏宽度，自动尊重系统减弱动效设置（`prefers-reduced-motion`）。

---

## 🚀 一键安装指南

直接将本仓库克隆到 Antigravity 的全局插件目录即可（无需重启，自动识别）：

### Windows (PowerShell)

```powershell
git clone https://github.com/luyuheyao/Antigravity-Theme-Delta-Force.git "$env:USERPROFILE\.gemini\config\plugins\delta-force-gti-theme"
```

### macOS / Linux

```bash
git clone https://github.com/luyuheyao/Antigravity-Theme-Delta-Force.git ~/.gemini/config/plugins/delta-force-gti-theme
```

### 应用主题

1. 打开 Antigravity → **Plugins / Customizations**，找到 **Delta Force // G.T.I. Theme**。
2. 在 **Themes** 卡片中点击 **Apply** 即可启用。
3. 随时可在 **Settings > Appearance > Preset** 中切换深浅模式或恢复默认主题。

---

## 🎨 核心配色一览

| Token | Dark（夜战终端） | Light（护眼高对比） |
| :--- | :--- | :--- |
| `background` | `#0B0F12` | `#D4DDD9` |
| `sidebar` | `#070A0D` | `#B9C6C1` |
| `card` | `#12191E` | `#E7EEEC` |
| `foreground` | `#E4EDF0` | `#08120F` |
| `primary` | `#12E28F` | `#005E3E` |
| `link` | `#56CCF2` | `#06496B` |
| `warning` | `#F2B84B` | `#6E3D00` |
| `error` | `#FF6B78` | `#9E1628` |

---

## 📁 项目结构

```text
Antigravity-Theme-Delta-Force/
├── plugin.json                              # 插件清单
├── themes/
│   ├── delta-force-gti-dark.json            # 深色主题配置
│   └── delta-force-gti-light.json           # 浅色主题配置
├── assets/
│   ├── logo.svg                             # G.T.I. 战术徽标
│   ├── delta-force-gti-dark-home.webp       # 深色主页壁纸
│   ├── delta-force-gti-dark-chat.webp       # 深色对话壁纸
│   ├── delta-force-gti-dark-column.svg      # 深色阅读栏动态 HUD
│   ├── delta-force-gti-light-home.webp      # 浅色主页壁纸
│   ├── delta-force-gti-light-chat.webp      # 浅色对话壁纸
│   └── delta-force-gti-light-column.svg     # 浅色阅读栏动态 HUD
└── preview/
    └── banner.webp                          # README 展示横幅
```

---

## 📄 声明与许可

- 本项目主题配置、矢量 HUD 与代码采用 [MIT License](LICENSE) 开源。
- 壁纸中的《三角洲行动》（Delta Force）相关游戏视觉素材版权归原游戏版权方（腾讯 / Team Jade / 琳琅天上）所有，本项目仅作粉丝向非商业 UI 主题交流使用。
