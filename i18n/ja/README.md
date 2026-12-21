> 🌐 **言語 / Language:** [English](../en/README.md) · [Português (BR)](../../README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [العربية](../ar/README.md) · [Deutsch](../de/README.md) · **日本語** · [中文](../zh/README.md) · [한국어](../ko/README.md) · [Русский](../ru/README.md)

<p align="center">
  <img src="../../docs/screenshots/01.png" alt="SublimStudio Pro — メインインターフェース" width="820" />
</p>

<h1 align="center">SublimStudio Pro</h1>

<p align="center">
  <strong>デザイン、3Dカスタマイズ、昇華転写用データ準備のためのプロ向けビジュアル制作プラットフォーム。</strong>
</p>

<p align="center">
  <a href="https://ai-sublimation-studio-pro.ai.studio">🚀 オンラインアプリ</a> •
  <a href="https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro">💻 GitHub リポジトリ</a>
</p>

---

### 📌 プロジェクトについて

**SublimStudio Pro** は、昇華転写、製品カスタマイズ、アパレル印刷、販促品制作、短納期印刷、グラフィックデザインの専門家向けに開発されたビジュアル制作プラットフォームです。

ミリ単位・300 DPI対応の2Dワークスペース、高度なタイポグラフィ、専用グラフィック生成ツール、サーバー側AI連携、リアルタイム3Dモックアップ、自動配置（Nesting）対応プリントセンターを一つのWeb環境に統合しています。

---

### ✨ 主な機能

| モジュール | ドキュメント化された機能 |
| :--- | :--- |
| 🎨 **2Dデザイン・製品エディター** | ミリ単位ルーラー、レイヤー管理（順序変更・表示切替・ロック・複製・反転）、ガイド、安全マージン、300 DPI基準の裁ち落とし／カットライン表示。 |
| 🔤 **WordArt Studio PRO** | 3D押し出し、ネオン、レトロ、メタリック、曲線（アーチ・ウェーブ）文字効果に対応し、**Google Fonts** およびローカル **OTF / TTF / WOFF2** フォントを利用可能。 |
| ☁️ **ワードクラウド生成** | マグカップ、Tシャツ、ハート、盾、星、王冠のシルエットでワードクラウドを構成。重み付け調整、配色パレット、AIテーマ生成に対応。 |
| 🔳 **QR Code Art** | URL、テキスト、Wi-Fi、WhatsApp、メール向けのカスタムQRコードを作成し、配色変更・透過背景・**SVG / PNG**出力が可能。 |
| 🤖 **AI Studio** | サーバー側のGemini APIを用いたプロンプト最適化、SVGベクターデザイン生成、AIワードリスト生成。 |
| 🖼️ **HD画像リソース & フォトフレーム** | 高解像度画像（PNG / JPG / SVG / WEBP）のアップロード、透過対応クリップボード貼り付け（`Ctrl+V`）、レイヤー編集可能テンプレート、フォトフレーム（Polaroid / Notch / 円形 / ハート / クラシック）。 |
| 🧊 **リアルタイム3Dモックアップ** | 2Dキャンバスのデザインを11ozマグカップ、12oz/17oz円錐型マグ、Tシャツ、フラットタイルへ即座にマッピング。カメラプリセットおよび360°回転に対応。 |
| 🖨️ **プリントセンター（Print Hub）** | **A4 / Ofício / Letter / A3 / A3+** 用紙への自動面付け（Nesting）、余白・間隔調整、トンボ、反転印刷、昇華紙/RIPプロファイル、CMYKインク使用量推定、高解像度PNG出力。 |

---

### 🖼️ スクリーンショットギャラリー

<table>
  <tr>
    <td align="center"><img src="../../docs/screenshots/01.png" alt="メインインターフェース" width="280" /><br /><strong>メインインターフェース</strong></td>
    <td align="center"><img src="../../docs/screenshots/02.png" alt="WordArt Studio PRO" width="280" /><br /><strong>WordArt Studio PRO</strong></td>
    <td align="center"><img src="../../docs/screenshots/03.png" alt="ワードクラウド" width="280" /><br /><strong>ワードクラウド</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/04.png" alt="要素と形状" width="280" /><br /><strong>要素と形状</strong></td>
    <td align="center"><img src="../../docs/screenshots/05.png" alt="3Dモックアップ" width="280" /><br /><strong>3Dモックアップ</strong></td>
    <td align="center"><img src="../../docs/screenshots/13.png" alt="プリントセンター（Nesting）" width="280" /><br /><strong>プリントセンター（Nesting）</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="../../docs/screenshots/15.jpeg" alt="SublimStudio Pro — 15" width="280" /><br /><strong>SublimStudio Pro — 15</strong></td>
    <td align="center"><img src="../../docs/screenshots/16.jpeg" alt="SublimStudio Pro — 16" width="280" /><br /><strong>SublimStudio Pro — 16</strong></td>
    <td align="center"><img src="../../docs/screenshots/17.jpeg" alt="SublimStudio Pro — 17" width="280" /><br /><strong>SublimStudio Pro — 17</strong></td>
  </tr>
</table>

---

### 🛠️ 使用技術

| レイヤー | 技術スタック |
| :--- | :--- |
| **UI & ビルド** | React 19, TypeScript, Vite, Tailwind CSS v4, Lucide React |
| **状態管理** | Zustand（アンドゥ／リドゥ履歴・リアルタイム同期） |
| **2D描画 & QR** | HTML5 Canvas API, SVG, `qrcode` |
| **3Dレンダリング** | Three.js, WebGL（`RoomEnvironment`, `OrbitControls`, PBRマテリアル） |
| **バックエンド & AI** | Node.js, Express, `@google/genai`（サーバー側 `/api/ai/*` ルート） |
| **パフォーマンス & オフライン *(目標アーキテクチャ)*** | Web Workers・PWA *(拡張計画上の構成要素であり、現行ビルドでは未有効)* |

---

### 🏛️ アーキテクチャと互換性

- **統合フルスタック構成:** ポート `3000` の Express サーバーが React/Vite SPA を配信し、`/api/ai/*` 経由で Gemini API リクエストを安全に処理します。
- **描画パイプライン:** クライアント側の Canvas API による2D合成および300 DPI出力を、Three.js/WebGL の3Dモデル用テクスチャへリアルタイム同期します。
- **互換性:** デスクトップ、タブレット、モバイル端末に対応したレスポンシブWebアプリケーションです。

---

### 🚀 ローカル環境でのセットアップと起動

```bash
# 1. リポジトリをクローン
git clone https://github.com/ruitobias-eng/AI-Sublimation-Studio-Pro.git

# 2. プロジェクトディレクトリへ移動
cd AI-Sublimation-Studio-Pro

# 3. 依存パッケージをインストール
npm install

# 4. (AI機能を使用する場合) .env.example を基に環境変数を設定
cp .env.example .env
# .env 内に GEMINI_API_KEY=... を設定

# 5. 開発サーバーを起動（ポート 3000）
npm run dev
```

---

### 👥 クレジットと開発

- **開発:** **diBiTech®**
- **開発者:** Rui Tobias Carvalho & Rodrigo Carvalho
