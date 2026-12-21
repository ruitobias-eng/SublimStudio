> 🌐 **Idioma / Language:** [English](../en/README.md) · [Português (BR)](../../README.md) · **Español** · [Français](../fr/README.md) · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md) · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — Interfaz Principal" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Plataforma profesional de creación visual, personalización 3D y preparación de archivos para sublimación.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Aplicación en Línea</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 Repositorio GitHub</a>
</p>

---

### 📌 Acerca del Proyecto

**SublimStudio Pro** es una plataforma de creación visual desarrollada para profesionales de la sublimación, personalización de productos, estampado textil, artículos promocionales, imprentas rápidas y diseño gráfico.

Reúne en un solo entorno web edición 2D calibrada en milímetros a 300 DPI, tipografía avanzada, generadores gráficos dedicados, inteligencia artificial integrada, maquetas 3D en tiempo real y una central de impresión con aprovechamiento automático de papel (*nesting*).

---

### ✨ Características Principales

| Módulo | Funcionalidades Documentadas |
| :--- | :--- |
| 🎨 **Editor 2D de Diseños y Productos** | Área de trabajo con reglas en milímetros, gestión de capas (orden, visibilidad, bloqueo, duplicación y volteo), guías, márgenes de seguridad y línea de corte/sangría a 300 DPI. |
| 🔤 **WordArt Studio PRO** | Efectos tipográficos 3D extruidos, neón, retro, metálicos y textos curvados (arco y onda), compatible con **Google Fonts** y fuentes locales **OTF, TTF y WOFF2**. |
| ☁️ **Generador de Nubes de Palabras** | Nubes tipográficas con siluetas de taza, camiseta, corazón, escudo, estrella y corona, con control de pesos, paletas sublimáticas y generación de temas por IA. |
| 🔳 **QR Code Art** | Creación de códigos QR estilizados para enlaces, texto, Wi-Fi, WhatsApp y correo electrónico, con colores personalizados, fondo transparente y exportación en **SVG/PNG**. |
| 🤖 **AI Studio** | Mejora de prompts, generación de estampados vectoriales en SVG y listas temáticas mediante la API de Gemini en el servidor. |
| 🖼️ **Recursos de Imágenes HD y Marcos** | Carga de imágenes de alta resolución (PNG, JPG, SVG, WEBP), pegado directo con transparencia (`Ctrl+V`), plantillas editables por capas y editor de marcos (Polaroid, Notch, Círculo, Corazón y Clásico). |
| 🧊 **Mockup 3D en Tiempo Real** | Vista interactiva en 3D con actualización simultánea sobre tazas cilíndricas (11oz), tazas cónicas (12oz/17oz), camisetas y azulejos planos, con cámara orbital y giro de 360°. |
| 🖨️ **Central de Impresión (Print Hub)** | Montaje automático en hoja (*nesting*) para formatos **A4, Oficio, Carta, A3 y A3+**, márgenes y espaciado ajustables, marcas de corte, modo espejo para sublimación, perfiles RIP/papel, estimación de tinta CMYK y exportación en alta resolución. |

---

### 🖼️ Galería de Capturas

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="Interfaz Principal" width="280" /><br /><strong>Interfaz Principal</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="Generador de Nubes de Palabras" width="280" /><br /><strong>Generador de Nubes de Palabras</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="Elementos y Formas" width="280" /><br /><strong>Elementos y Formas</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="Mockup 3D" width="280" /><br /><strong>Mockup 3D</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="Central de Impresión (Nesting)" width="280" /><br /><strong>Central de Impresión (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Tecnologías Utilizadas

| Capa | Tecnologías |
| :--- | :--- |
| **Interfaz y Compilación** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **Gestión de Estado** | Zustand (con historial de deshacer/rehacer y sincronización en vivo) |
| **Gráficos 2D y QR** | HTML5 Canvas API, SVG, `qrcode` |
| **Renderizado 3D** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, materiales PBR) |
| **Backend e IA** | Node.js, Express, `@google/genai` (rutas `/api/ai/*` en servidor) |
| **Rendimiento y Offline *(Arquitectura Objetivo)*** | Web Workers y PWA *(contemplados en la hoja de ruta técnica; no activos en la compilación actual)* |

---

### 🏛️ Arquitectura y Compatibilidad

- **Arquitectura Full-Stack Unificada:** Aplicación React/Vite servida por Express en el puerto `3000`, gestionando también las peticiones de IA mediante rutas `/api/ai/*`.
- **Pipeline Gráfico:** Composición 2D y exportación a 300 DPI mediante Canvas API en el cliente, conectada en tiempo real como textura sobre modelos Three.js/WebGL.
- **Compatibilidad:** Aplicación web responsiva para escritorio, tabletas y dispositivos móviles.

---

### 🚀 Instalación y Ejecución Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. Entrar al directorio del proyecto
cd AI-Sublimation-Studio-Pro

# 3. Instalar dependencias
npm install

# 4. (Opcional para funciones de IA) Configurar variables de entorno desde .env.example
cp .env.example .env
# Definir GEMINI_API_KEY=... en .env

# 5. Iniciar el servidor de desarrollo (puerto 3000)
npm run dev
```

---

### 👥 Créditos y Desarrollo

- **Desarrollo:** **diBiTech®**
- **Desarrolladores:** Rui Tobias Carvalho & Rodrigo Carvalho
