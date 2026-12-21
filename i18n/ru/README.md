> 🌐 **Язык / Language:** [English](../en/README.md) · [Português (BR)](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md) · [한국어](../ko/README.md) · **Русский**

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — Основной интерфейс" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>Профессиональная платформа для визуального дизайна, 3D-персонализации и подготовки макетов к сублимационной печати.</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 Онлайн-приложение</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 Репозиторий GitHub</a>
</p>

---

### 📌 О проекте

**SublimStudio Pro** — платформа визуального творчества для специалистов по сублимационной печати, персонализации сувениров, печати на одежде, быстрой полиграфии и графическому дизайну.

Платформа объединяет в единой веб-среде 2D-редактор с миллиметровой разметкой и выводом 300 DPI, продвинутую типографику, генераторы графических элементов, серверный ИИ-модуль, 3D-мокапы в реальном времени и центр печати с автоматической раскладкой на листе (*Nesting*).

---

### ✨ Основные возможности

| Модуль | Документированные функции |
| :--- | :--- |
| 🎨 **2D-редактор дизайна и изделий** | Рабочая область с миллиметровыми линейками, управлением слоями (порядок, видимость, блокировка, дублирование, отражение), направляющими, безопасными полями и линиями реза/вылетов при 300 DPI. |
| 🔤 **WordArt Studio PRO** | 3D-эффекты, неон, ретро, металлик и изогнутый текст (дуга и волна), с поддержкой **Google Fonts** и локальных шрифтов **OTF, TTF и WOFF2**. |
| ☁️ **Генератор облака слов** | Композиции в форме кружек, футболок, сердец, щитов, звезд и корон с настройкой веса слов, палитрами и ИИ-подбором слов по теме. |
| 🔳 **QR Code Art** | Стилизованные QR-коды для ссылок, текста, Wi-Fi, WhatsApp и электронной почты с настройкой цветов, прозрачным фоном и экспортом в **SVG/PNG**. |
| 🤖 **AI Studio** | Улучшение промптов, генерация векторных SVG-макетов и тематических списков слов через серверный API Gemini. |
| 🖼️ **HD-изображения и рамки** | Загрузка изображений высокого разрешения (PNG, JPG, SVG, WEBP), вставка из буфера обмена с прозрачностью (`Ctrl+V`), редактируемые шаблоны и редактор фоторамок (Polaroid, Notch, Круг, Сердце, Классика). |
| 🧊 **3D-мокап в реальном времени** | Интерактивный 3D-просмотр с живым наложением макета на цилиндрические кружки (11oz), конические кружки (12oz/17oz), футболки и керамическую плитку с пресетами камер и вращением 360°. |
| 🖨️ **Центр печати (Print Hub)** | Автоматический *Nesting* для форматов **A4, Ofício, Letter, A3 и A3+**, настройка полей и отступов, метки реза, зеркальное отражение, профили бумаги/RIP, оценка расхода чернил CMYK и экспорт листа. |

---

### 🖼️ Галерея скриншотов

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="Основной интерфейс" width="280" /><br /><strong>Основной интерфейс</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="Облако слов" width="280" /><br /><strong>Облако слов</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="Элементы и формы" width="280" /><br /><strong>Элементы и формы</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="3D-мокап" width="280" /><br /><strong>3D-мокап</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="Центр печати (Nesting)" width="280" /><br /><strong>Центр печати (Nesting)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ Используемые технологии

| Уровень | Технологии |
| :--- | :--- |
| **Интерфейс и сборка** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **Управление состоянием** | Zustand (с историей отмены/повтора и синхронизацией в реальном времени) |
| **2D-графика и QR** | HTML5 Canvas API, SVG, `qrcode` |
| **3D-рендеринг** | Three.js, WebGL (`RoomEnvironment`, `OrbitControls`, PBR-материалы) |
| **Бэкенд и ИИ** | Node.js, Express, `@google/genai` (серверные маршруты `/api/ai/*`) |
| **Производительность и офлайн *(Целевая архитектура)*** | Web Workers и PWA *(запланированы в целевой архитектуре; не активны в текущей сборке)* |

---

### 🏛️ Архитектура и совместимость

- **Единая Full-Stack архитектура:** SPA на React/Vite обслуживается сервером Express на порту `3000`, который также обрабатывает запросы к Gemini API по маршрутам `/api/ai/*`.
- **Графический конвейер:** 2D-композиция и экспорт 300 DPI выполняются на клиенте через Canvas API и динамически передаются как текстуры на 3D-модели Three.js/WebGL.
- **Совместимость:** Адаптивное веб-приложение для настольных компьютеров, планшетов и мобильных устройств.

---

### 🚀 Локальная установка и запуск

```bash
# 1. Клонировать репозиторий
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. Перейти в каталог проекта
cd AI-Sublimation-Studio-Pro

# 3. Установить зависимости
npm install

# 4. (Опционально для функций ИИ) Настроить переменные окружения из .env.example
cp .env.example .env
# Указать GEMINI_API_KEY=... в файле .env

# 5. Запустить сервер разработки (порт 3000)
npm run dev
```

---

### 👥 Авторы и разработка

- **Разработка:** **diBiTech®**
- **Разработчики:** Rui Tobias Carvalho & Rodrigo Carvalho
