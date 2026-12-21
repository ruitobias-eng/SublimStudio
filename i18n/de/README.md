> 🌐 **Sprache / Language:** [English](../en/README.md) · [Português (BR)](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [العربية](../ar/README.md) · **Deutsch** · [日本語](../ja/README.md) · [中文](../zh/README.md) · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — Hauptoberfläche" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Professionelle Plattform für visuelles Design, 3D-Produktpersonalisierung und Sublimationsdruckvorstufe.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Online-Anwendung</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 GitHub-Repository</a>
</p>

---

### 📌 Über das Projekt

**SublimStudio Pro** ist eine visuelle Kreativplattform für Fachleute aus Sublimationsdruck, Produktpersonalisierung, Textilveredelung, Werbeartikeln, Schnelldruck und Grafikdesign.

Die Webanwendung vereint einen millimetergenauen 2D-Arbeitsbereich bei 300 DPI, fortgeschrittene Typografie, spezialisierte Grafikgeneratoren, serverseitige KI-Unterstützung, Echtzeit-3D-Mockups und eine Druckzentrale mit automatischem Nesting.

---

### ✨ Wichtigste Funktionen

| Modul | Dokumentierte Funktionen |
| :--- | :--- |
| 🎨 **2D-Design- und Produkteditor** | Arbeitsbereich mit Millimeterlinealen, Ebenenverwaltung (Reihenfolge, Sichtbarkeit, Sperren, Duplizieren, Spiegeln), Hilfslinien, Sicherheitsabständen und Schnitt-/Beschnittlinien bei 300 DPI. |
| 🔤 **WordArt Studio PRO** | 3D-extrudierte, Neon-, Retro-, Metallic- und gebogene Texteffekte (Bogen/Welle) mit Unterstützung für **Google Fonts** sowie lokale **OTF-, TTF- und WOFF2**-Schriften. |
| ☁️ **Word-Cloud-Generator** | Wortwolken in Form von Tassen, T-Shirts, Herzen, Schilden, Sternen und Kronen mit Wortgewichtung, Sublimationspaletten und KI-Themenerstellung. |
| 🔳 **QR Code Art** | Gestaltete QR-Codes für Links, Text, WLAN, WhatsApp und E-Mail mit freien Farben, transparentem Hintergrund und **SVG/PNG**-Export. |
| 🤖 **AI Studio** | Prompt-Optimierung, serverseitige Generierung von SVG-Vektorgrafiken und KI-Wortlisten über die Gemini API. |
| 🖼️ **HD-Bildressourcen & Rahmen** | Hochauflösender Bildupload (PNG, JPG, SVG, WEBP), direktes Einfügen aus der Zwischenablage (`Ctrl+V`) mit Transparenz, bearbeitbare Ebenenvorlagen und Fotorahmen-Editor (Polaroid, Notch, Kreis, Herz, Klassisch). |
| 🧊 **3D-Mockup in Echtzeit** | Interaktive 3D-Vorschau mit Live-Übertragung des 2D-Designs auf 11oz-Tassen, konische 12oz/17oz-Tassen, T-Shirts und Fliesen inkl. Kameravoreinstellungen und 360°-Drehung. |
| 🖨️ **Druckzentrale (Print Hub)** | Automatisches Bogen-Nesting für **A4, Ofício, Letter, A3 und A3+**, einstellbare Ränder/Abstände, Schnittmarken, Spiegelung, Papier-/RIP-Profile, CMYK-Tintenschätzung und hochauflösender Bogenexport. |

---

### 🖼️ Screenshot-Galerie

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="Hauptoberfläche" width="280" /><br /><strong>Hauptoberfläche</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="Word-Cloud-Generator" width="280" /><br /><strong>Word-Cloud-Generator</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="Elemente und Formen" width="280" /><br /><strong>Elemente und Formen</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="3D-Mockup" width="280" /><br /><strong>3D-Mockup</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="Druckzentrale (Nesting)" width="280" /><br /><strong>Druckzentrale (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Verwendete Technologien

| Ebene | Technologien |
| :--- | :--- |
| **Oberfläche & Build** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **Zustandsverwaltung** | Zustand (mit Undo/Redo-Verlauf und Live-Synchronisierung) |
| **2D-Grafik & QR** | HTML5 Canvas API, SVG, `qrcode` |
| **3D-Rendering** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, PBR-Materialien) |
| **Backend & KI** | Node.js, Express, `@google/genai` (serverseitige `/api/ai/*`-Routen) |
| **Performance & Offline *(Zielarchitektur)*** | Web Workers und PWA *(in der Zielarchitektur vorgesehen; im aktuellen Build nicht aktiv)* |

---

### 🏛️ Architektur und Kompatibilität

- **Vereinheitlichte Full-Stack-Architektur:** React/Vite-SPA ausgeliefert durch einen Express-Server auf Port `3000`, der zudem Gemini-Anfragen über `/api/ai/*` kapselt.
- **Grafikpipeline:** 2D-Komposition und 300-DPI-Export clientseitig per Canvas API, live als Textur auf Three.js/WebGL-Produktmodelle projiziert.
- **Kompatibilität:** Responsive Webanwendung für Desktop, Tablet und Mobilgeräte.

---

### 🚀 Lokale Installation und Ausführung

```bash
# 1. Repository klonen
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. In das Projektverzeichnis wechseln
cd AI-Sublimation-Studio-Pro

# 3. Abhängigkeiten installieren
npm install

# 4. (Optional für KI-Funktionen) Umgebungsvariablen aus .env.example übernehmen
cp .env.example .env
# GEMINI_API_KEY=... in .env eintragen

# 5. Entwicklungsserver starten (Port 3000)
npm run dev
```

---

### 👥 Credits & Entwicklung

- **Entwicklung:** **diBiTech®**
- **Entwickler:** Rui Tobias Carvalho & Rodrigo Carvalho
