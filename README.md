> 🌐 **Idioma / Language:** [English](i18n/en/README.md) · **Português (BR)** · [Español](i18n/es/README.md) · [Français](i18n/fr/README.md) · [العربية](i18n/ar/README.md) · [Deutsch](i18n/de/README.md) · [日本語](i18n/ja/README.md) · [中文](i18n/zh/README.md) · [한국어](i18n/ko/README.md) · [Русский](i18n/ru/README.md)

<p align="center">
  <img src="docs/screenshots/01.png" alt="SublimStudio Pro — Interface Principal" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Plataforma profissional de criação visual, personalização em 3D e preparação de arquivos para sublimação.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Aplicação Online</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 Repositório GitHub</a>
</p>

---

### 📌 Apresentação do Projeto

O **SublimStudio Pro** é uma plataforma de criação visual desenvolvida para profissionais de sublimação, personalização de produtos, estamparia, brindes corporativos, gráfica rápida e design gráfico.

O sistema reúne, em um único ambiente web, edição 2D orientada a milímetros e 300 DPI, tipografia estilizada, geradores gráficos dedicados, inteligência artificial integrada, visualizador de mockups 3D em tempo real e central de impressão com montagem automática (*nesting*).

---

### ✨ Principais Funcionalidades

| Módulo | Recursos Documentados |
| :--- | :--- |
| 🎨 **Editor 2D de Estampas e Produtos** | Área de trabalho com réguas em milímetros, gerenciamento de camadas (ordem, visibilidade, bloqueio, duplicação e espelhamento), guias, margem de segurança e linha de corte/sangria em 300 DPI. |
| 🔤 **WordArt Studio PRO** | Efeitos tipográficos 3D extrudados, neon, retrô, metálicos e textos curvados (arco e onda), com suporte a **Google Fonts** e fontes locais **OTF, TTF e WOFF2**. |
| ☁️ **Word Cloud Generator** | Gerador de nuvem de palavras moldado em silhuetas de caneca, camiseta, coração, escudo, estrela e coroa, com controle de pesos, paletas sublimáticas e geração de temas por IA. |
| 🔳 **QR Code Art** | Criação de QR Codes estilizados para links, texto, Wi-Fi, WhatsApp e e-mail, com personalização de cores, fundo transparente e exportação em **SVG** e **PNG**. |
| 🤖 **AI Studio** | Aprimoramento de prompts, geração de estampas vetoriais em SVG e criação de listas temáticas via API Gemini no servidor. |
| 🖼️ **Recursos de Imagens HD & Molduras** | Importação de imagens em alta resolução (PNG, JPG, SVG, WEBP), colagem direta com transparência (`Ctrl+V`), modelos prontos em camadas e editor de molduras para fotos (Polaroid, Notch, Círculo, Coração e Clássica). |
| 🧊 **Mockup 3D em Tempo Real** | Visualização interativa em 3D com atualização simultânea da arte aplicada em canecas cilíndricas (11oz), canecas cônicas (12oz/17oz), camisetas e azulejos planos, com câmera orbital e rotação 360°. |
| 🖨️ **Central de Impressão (Print Hub)** | Montagem em folha (*nesting*) automática para formatos **A4, Ofício, Carta, A3 e A3+**, ajuste de margens e espaçamento, marcas de corte, espelhamento para sublimação, perfis de papel/RIP, estimativa de tinta CMYK e exportação em alta resolução. |

---

### 🖼️ Galeria de Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01.png" alt="Interface Principal" width="280" /><br /><strong>Interface Principal</strong></td>
    <td align="center"><img src="docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="docs/screenshots/03.png" alt="Nuvem de Palavras" width="280" /><br /><strong>Nuvem de Palavras</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04.png" alt="Elementos e Formas" width="280" /><br /><strong>Elementos e Formas</strong></td>
    <td align="center"><img src="docs/screenshots/05.png" alt="Mockup 3D" width="280" /><br /><strong>Mockup 3D</strong></td>
    <td align="center"><img src="docs/screenshots/13.png" alt="Central de Impressão (Nesting)" width="280" /><br /><strong>Central de Impressão (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Tecnologias Utilizadas

| Camada | Tecnologias |
| :--- | :--- |
| **Interface & Build** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **Estado Global** | Zustand (com histórico de desfazer/refazer e sincronização em tempo real) |
| **Gráficos 2D & QR** | HTML5 Canvas API, SVG, `qrcode` |
| **Renderização 3D** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, materiais PBR) |
| **Backend & IA** | Node.js, Express, `@google/genai` (rotas `/api/ai/*` no servidor) |
| **Performance & Offline *(Arquitetura Alvo)*** | Web Workers e PWA *(previstos na arquitetura de evolução; não ativos no build atual)* |

---

### 🏛️ Arquitetura e Compatibilidade

- **Arquitetura Full-Stack Unificada:** Frontend SPA em React/Vite servido pelo servidor Express na porta `3000`, que também encapsula as chamadas à API Gemini em rotas `/api/ai/*`.
- **Pipeline de Renderização:** Composição 2D e exportação a 300 DPI executadas no navegador via Canvas API, com geração dinâmica de textura sincronizada com a cena Three.js/WebGL.
- **Compatibilidade:** Aplicação web responsiva compatível com navegadores modernos em desktop, tablets e dispositivos móveis.

---

### 🚀 Instalação e Execução Local

```bash
# 1. Clonar o repositório
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. Acessar o diretório do projeto
cd AI-Sublimation-Studio-Pro

# 3. Instalar as dependências
npm install

# 4. (Opcional para recursos de IA) Configurar variável de ambiente com base em .env.example
cp .env.example .env
# Defina GEMINI_API_KEY=... no arquivo .env

# 5. Iniciar o servidor de desenvolvimento (porta 3000)
npm run dev
```

---

### 👥 Créditos e Desenvolvimento

- **Desenvolvimento:** **diBiTech®**
- **Desenvolvedores:** Rui Tobias Carvalho & Rodrigo Carvalho

<p align="center">
  Desenvolvido com dedicação pela <strong>diBiTech®</strong>
</p>
