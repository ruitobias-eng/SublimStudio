> 🌐 **Langue / Language :** [English](../en/README.md) · [Português (BR)](../../README.md) · [Español](../es/README.md) · **Français** · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md) · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — Interface Principale" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Plateforme professionnelle de création visuelle, de personnalisation 3D et de préparation à la sublimation.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Application en ligne</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 Dépôt GitHub</a>
</p>

---

### 📌 Présentation du Projet

**SublimStudio Pro** est une plateforme de création visuelle conçue pour les professionnels de la sublimation, de la personnalisation d’objets, du marquage textile, des cadeaux promotionnels, de l’impression rapide et du design graphique.

Elle réunit dans un seul environnement web l’édition 2D calibrée en millimètres à 300 DPI, la typographie avancée, des générateurs graphiques dédiés, l’intelligence artificielle côté serveur, la prévisualisation 3D en temps réel et un centre d’impression avec placement automatique (*nesting*).

---

### ✨ Fonctionnalités Principales

| Module | Capacités Documentées |
| :--- | :--- |
| 🎨 **Éditeur 2D de Designs et Produits** | Espace de travail avec règles millimétrées, gestion des calques (ordre, visibilité, verrouillage, duplication, symétrie), repères, marges de sécurité et traits de coupe/fond perdu à 300 DPI. |
| 🔤 **WordArt Studio PRO** | Effets typographiques 3D extrudés, néon, rétro, métalliques et textes courbés (arc et onde), compatibles avec **Google Fonts** et les polices locales **OTF, TTF et WOFF2**. |
| ☁️ **Générateur de Nuages de Mots** | Nuages typographiques en forme de tasse, tee-shirt, cœur, écu, étoile et couronne avec pondération des mots, palettes de sublimation et thèmes générés par IA. |
| 🔳 **QR Code Art** | Création de QR Codes stylisés pour liens, texte, Wi-Fi, WhatsApp et e-mail, avec couleurs personnalisées, fond transparent et export **SVG/PNG**. |
| 🤖 **AI Studio** | Amélioration de prompts, génération d’illustrations vectorielles SVG et listes thématiques via l’API Gemini côté serveur. |
| 🖼️ **Ressources d’Images HD & Cadres** | Importation d’images haute résolution (PNG, JPG, SVG, WEBP), collage direct avec transparence (`Ctrl+V`), modèles modifiables en calques et éditeur de cadres photo (Polaroid, Notch, Cercle, Cœur, Classique). |
| 🧊 **Maquette 3D en Temps Réel** | Aperçu 3D interactif synchronisé avec le canevas 2D sur tasses cylindriques (11oz), tasses coniques (12oz/17oz), tee-shirts et carreaux céramiques plats, avec caméra orbitale et rotation 360°. |
| 🖨️ **Centre d’Impression (Print Hub)** | Imbrication automatique sur feuille (*nesting*) pour formats **A4, Ofício, Lettre, A3 et A3+**, marges et espacements réglables, repères de coupe, mode miroir, profils papier/RIP, estimation d’encre CMJN et export haute résolution. |

---

### 🖼️ Galerie de Captures

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="Interface Principale" width="280" /><br /><strong>Interface Principale</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="Nuage de Mots" width="280" /><br /><strong>Nuage de Mots</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="Éléments et Formes" width="280" /><br /><strong>Éléments et Formes</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="Maquette 3D" width="280" /><br /><strong>Maquette 3D</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="Centre d’Impression (Nesting)" width="280" /><br /><strong>Centre d’Impression (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Technologies Utilisées

| Couche | Technologies |
| :--- | :--- |
| **Interface & Build** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **État Global** | Zustand (historique annuler/rétablir et synchronisation en temps réel) |
| **Graphismes 2D & QR** | HTML5 Canvas API, SVG, `qrcode` |
| **Rendu 3D** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, matériaux PBR) |
| **Backend & IA** | Node.js, Express, `@google/genai` (routes `/api/ai/*` côté serveur) |
| **Performance & Hors-ligne *(Architecture Cible)*** | Web Workers et PWA *(prévus dans la feuille de route ; non actifs dans le build actuel)* |

---

### 🏛️ Architecture et Compatibilité

- **Architecture Full-Stack Unifiée :** SPA React/Vite servie par Express sur le port `3000`, assurant également le relais des requêtes Gemini via `/api/ai/*`.
- **Pipeline Graphique :** Composition 2D et export 300 DPI via Canvas API côté client, projetés dynamiquement en texture sur les modèles Three.js/WebGL.
- **Compatibilité :** Application web responsive adaptée aux ordinateurs, tablettes et appareils mobiles.

---

### 🚀 Installation et Exécution Locale

```bash
# 1. Cloner le dépôt
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. Accéder au dossier du projet
cd AI-Sublimation-Studio-Pro

# 3. Installer les dépendances
npm install

# 4. (Optionnel pour les fonctions IA) Configurer les variables d'environnement depuis .env.example
cp .env.example .env
# Renseigner GEMINI_API_KEY=... dans .env

# 5. Lancer le serveur de développement (port 3000)
npm run dev
```

---

### 👥 Crédits et Développement

- **Développement :** **diBiTech®**
- **Développeurs :** Rui Tobias Carvalho & Rodrigo Carvalho
