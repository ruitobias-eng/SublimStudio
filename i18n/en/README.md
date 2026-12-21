> 🌐 **Language / Idioma:** **English** · [Português (BR)](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md) · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — Main Interface" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Professional visual creation, 3D product customization, and sublimation prepress platform.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Live Web App</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 GitHub Repository</a>
</p>

---

### 📌 About the Project

**SublimStudio Pro** is a visual creation platform built for professionals in dye-sublimation printing, custom merchandise, apparel decoration, promotional gifts, quick print shops, and graphic design.

It unifies a millimeter-calibrated 2D workspace at 300 DPI, advanced typography, specialized graphic generators, server-side AI artwork generation, real-time 3D product mockups, and an automated sheet-nesting print hub into a single browser-based environment.

---

### ✨ Key Features

| Module | Documented Capabilities |
| :--- | :--- |
| 🎨 **2D Print & Product Editor** | Millimeter-scaled workspace with layer management (ordering, visibility, locking, duplication, flipping), guides, safety margins, and cut/bleed lines at 300 DPI. |
| 🔤 **WordArt Studio PRO** | 3D extruded, neon, retro, metallic, and curved (arc/wave) typography effects with **Google Fonts** and local **OTF, TTF, and WOFF2** font support. |
| ☁️ **Word Cloud Generator** | Word clouds shaped as mugs, T-shirts, hearts, shields, stars, and crowns with word weight controls, sublimation palettes, and AI theme word generation. |
| 🔳 **QR Code Art** | Stylized QR codes for URLs, plain text, Wi-Fi, WhatsApp, and email with custom colors, transparent backgrounds, and **SVG/PNG** export. |
| 🤖 **AI Studio** | Prompt enhancement, vector SVG artwork generation, and themed word-list creation powered by the server-side Gemini API. |
| 🖼️ **HD Image Resources & Frames** | High-resolution image uploads (PNG, JPG, SVG, WEBP), direct clipboard paste (`Ctrl+V`) preserving alpha transparency, layered templates, and a photo frame editor (Polaroid, Notch, Circle, Heart, Classic). |
| 🧊 **Real-Time 3D Mockup** | Interactive 3D preview dynamically mapped from the 2D canvas onto 11oz cylindrical mugs, 12oz/17oz conical mugs, T-shirts, and flat ceramic tiles with orbital camera presets and 360° spin. |
| 🖨️ **Print Hub & Nesting** | Automated sheet nesting for **A4, Legal, Letter, A3, and A3+** formats, configurable margins/spacing, crop marks, sublimation mirroring, RIP/paper profiles, CMYK ink estimates, and high-resolution sheet export. |

---

### 🖼️ Screenshots Gallery

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="Main Interface" width="280" /><br /><strong>Main Interface</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="Word Cloud Generator" width="280" /><br /><strong>Word Cloud Generator</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="Elements & Shapes" width="280" /><br /><strong>Elements &amp; Shapes</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="3D Mockup" width="280" /><br /><strong>3D Mockup</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="Print Hub (Nesting)" width="280" /><br /><strong>Print Hub (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **UI & Build** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **State Management** | Zustand (undo/redo history and real-time canvas sync) |
| **2D Graphics & QR** | HTML5 Canvas API, SVG, `qrcode` |
| **3D Rendering** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, PBR materials) |
| **Backend & AI** | Node.js, Express, `@google/genai` (server-side `/api/ai/*` endpoints) |
| **Performance & Offline *(Target Architecture)*** | Web Workers & PWA *(planned architectural enhancements; not active in the current build)* |

---

### 🏛️ Architecture & Compatibility

- **Unified Full-Stack Architecture:** React/Vite SPA served by an Express server on port `3000`, which also proxies Gemini API requests via `/api/ai/*`.
- **Rendering Pipeline:** Client-side 2D composition and 300 DPI export via Canvas API, synchronized live as textures onto Three.js/WebGL 3D product meshes.
- **Compatibility:** Responsive web application supporting modern desktop, tablet, and mobile browsers.

---

### 🚀 Local Setup & Execution

```bash
# 1. Clone the repository
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. Navigate into the project directory
cd AI-Sublimation-Studio-Pro

# 3. Install dependencies
npm install

# 4. (Optional for AI features) Configure environment variables from .env.example
cp .env.example .env
# Set GEMINI_API_KEY=... inside .env

# 5. Start the development server (port 3000)
npm run dev
```

---

### 👥 Credits & Development

- **Development:** **diBiTech®**
- **Developers:** Rui Tobias Carvalho & Rodrigo Carvalho
