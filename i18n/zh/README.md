> 🌐 **语言 / Language:** [English](../en/README.md) · [Português (BR)](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · [日本語](../ja/README.md) · **中文** · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — 主界面" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>面向视觉设计、3D 产品定制和热升华打印印前准备的专业平台。</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 在线应用</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 GitHub 仓库</a>
</p>

---

### 📌 项目简介

**SublimStudio Pro** 是专为热升华打印、产品定制、服装印花、促销礼品、快速印刷和平面设计专业人士打造的视觉创作平台。

平台将毫米级 300 DPI 二维工作区、高级艺术字排版、专用图形生成器、服务端 AI 图像创作、实时 3D 产品模型预览和自动拼版（Nesting）打印中心整合于同一个 Web 工作环境中。

---

### ✨ 主要功能

| 模块 | 已实现与文档记录的功能 |
| :--- | :--- |
| 🎨 **2D 设计与产品编辑器** | 支持毫米标尺、图层管理（排序、显示/隐藏、锁定、复制、翻转）、辅助线、安全边距以及 300 DPI 裁切/出血线。 |
| 🔤 **WordArt Studio PRO** | 支持 3D 挤出、霓虹、复古、金属和弯曲（弧形/波浪）文字效果，兼容 **Google Fonts** 以及本地 **OTF、TTF 和 WOFF2** 字体。 |
| ☁️ **文字云生成器** | 支持马克杯、T 恤、心形、盾牌、星形和皇冠等轮廓形状，可调节词频权重、热升华配色方案并结合 AI 生成主题词表。 |
| 🔳 **QR Code Art** | 生成用于链接、文本、Wi-Fi、WhatsApp 和电子邮件的个性化二维码，支持自定义颜色、透明背景以及 **SVG/PNG** 导出。 |
| 🤖 **AI Studio** | 通过服务端 Gemini API 实现提示词优化、SVG 矢量图案生成以及 AI 主题词云生成。 |
| 🖼️ **高清图像资源与相框** | 支持高清图片上传（PNG、JPG、SVG、WEBP）、透明背景剪贴板直贴（`Ctrl+V`）、可编辑图层模板以及相框编辑器（Polaroid、Notch、圆形、心形、经典）。 |
| 🧊 **实时 3D 模型预览** | 将 2D 画布设计实时映射到 11oz 圆柱马克杯、12oz/17oz 锥形杯、T 恤和陶瓷平板上，支持多角度预设与 360° 旋转预览。 |
| 🖨️ **打印中心（Print Hub）** | 面向 **A4、Ofício、Letter、A3 与 A3+** 纸张的自动拼版（Nesting），可调边距与间距、裁切标记、镜像反转、热升华纸张/RIP 配置、CMYK 墨量估算及高分辨率整版导出。 |

---

### 🖼️ 截图画廊

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="主界面" width="280" /><br /><strong>主界面</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="文字云" width="280" /><br /><strong>文字云生成器</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="元素与形状" width="280" /><br /><strong>元素与形状</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="3D 模型预览" width="280" /><br /><strong>3D 模型预览</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="打印中心（Nesting）" width="280" /><br /><strong>打印中心（Nesting）</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ 使用技术

| 层级 | 技术栈 |
| :--- | :--- |
| **界面与构建** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **状态管理** | Zustand（支持撤销/重做历史及实时状态同步） |
| **2D 图形与二维码** | HTML5 Canvas API, SVG, `qrcode` |
| **3D 渲染** | Three.js, WebGL（`RoomEnvironment`、`OrbitControls`、PBR 材质） |
| **后端与 AI** | Node.js, Express, `@google/genai`（服务端 `/api/ai/*` 路由） |
| **性能与离线 *(目标架构)*** | Web Workers 与 PWA *（规划中的架构特性，当前构建版本暂未启用）* |

---

### 🏛️ 架构与兼容性

- **一体化全栈架构：** 由 Express 在 `3000` 端口统一托管 React/Vite SPA，并通过 `/api/ai/*` 路由代理 Gemini API 调用。
- **渲染管线：** 浏览器端通过 Canvas API 完成 2D 合成与 300 DPI 导出，并实时同步为 Three.js/WebGL 三维产品贴图。
- **兼容性：** 响应式 Web 应用，支持桌面端、平板和移动设备浏览器。

---

### 🚀 本地安装与运行

```bash
# 1. 克隆仓库
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. 进入项目目录
cd AI-Sublimation-Studio-Pro

# 3. 安装依赖
npm install

# 4. （启用 AI 功能时可选）参照 .env.example 配置环境变量
cp .env.example .env
# 在 .env 中填写 GEMINI_API_KEY=...

# 5. 启动开发服务器（端口 3000）
npm run dev
```

---

### 👥 致谢与开发团队

- **开发团队：** **diBiTech®**
- **开发者：** Rui Tobias Carvalho & Rodrigo Carvalho
