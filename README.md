<div align="center">
  <img src="./screenshots/app-icon.png" width="80" height="80" alt="QuickLight Window Manager" />
  <h1>轻量视窗 · QuickLight Window Manager</h1>
  <p><strong>Mac 多屏窗口预览、分屏整理、工作场景与虚拟高分屏工具 / Multi-Display Window Manager & Workspaces for Mac</strong></p>
  <p>
    <a href="https://www.qlmf.com/qlwindowmanager/">官方网站 (中文)</a> ·
    <a href="https://www.qlmf.com/qlwindowmanager/en/">Official Website (EN)</a> ·
    <a href="https://github.com/qlmac/QuickLightWindowManager/releases/latest">下载最新版 / Latest Release</a> ·
    <a href="https://www.qlmf.com/qlwindowmanager/help/">使用帮助 / Help</a> ·
    <a href="https://www.qlmf.com/qlwindowmanager/faq/">常见问题 / FAQ</a>
  </p>
  <p><code>macOS 14.0+ · Apple Silicon & Intel Universal · Apple Notarized · 9 Languages</code></p>
  <p>
    <a href="#lang-zh-hans">简体中文</a> ·
    <a href="#lang-en">English</a> ·
    <a href="#lang-zh-hant">繁體中文</a> ·
    <a href="#lang-ja">日本語</a> ·
    <a href="#lang-ko">한국어</a> ·
    <a href="#lang-de">Deutsch</a> ·
    <a href="#lang-es">Español</a> ·
    <a href="#lang-fr">Français</a> ·
    <a href="#lang-pt-br">Português (Brasil)</a>
  </p>
</div>

---

<a id="lang-zh-hans"></a>

## 简体中文 — 轻量视窗（QuickLight Window Manager）

**轻量视窗（QuickLight Window Manager）** 是一款专注多屏切换与桌面排布的原生 Mac 窗口管理工具。按 `Option + 空格` 按显示器预览全部窗口缩略图，拖放或快捷键一步分屏，还能将常用桌面排布存为工作场景一键恢复。

### 核心功能与产品亮点

- **按显示器窗口预览与快搜**：同一应用的多个窗口独立展示缩略图与标题，最近使用的排在前面；顶部搜索框统一快搜窗口、场景与快捷动作。
- **每屏 16 种独立分区与拖放互换**：每块显示器可独立切换 16 种分屏布局，跨屏拖放窗口卡片即可精准贴合槽位，拖入已占槽位自动互换。
- **25 项快捷动作与边缘吸附**：覆盖单窗口分屏与虚拟桌面快捷动作，连按同键循环比例；拖到屏幕边缘或按住 `Option` 拖拽即可快速吸附。
- **缝隙联动调宽与一键撤销**：悬停相邻窗口缝隙拖动即可同步缩放两侧窗口并自动归位标准比例；支持内外间距独立调节与 `⌘Z` 全局撤销。
- **工作场景保存与定时载入**：保存多屏布局、窗口分配及附带打开的网页与文件夹，支持按单次、每天、工作日或周末定时倒计时切换。
- **虚拟高分屏与演示工具（官网直装 Pro 版）**：提供 25 档真 2× HiDPI 虚拟屏（覆盖 3:2、16:10、4:3 与 21:9）、独立演示监看窗、摄像头画中画与软断开外接屏。

### 版本说明与系统要求

- **系统要求**：macOS 14.0（Sonoma）及以上，支持 Apple Silicon 与 Intel Mac（Universal 通用安装包），支持 9 种界面语言。
- **授权与版本**：分官网独立版与 Mac App Store 版；官网直装版推广期三年内免费使用（免注册一键激活 VIP），虚拟屏与演示相关功能仅在官网 Pro 版提供。
- **签名与隐私**：官方直装包均经 Apple Developer ID 签名并通过苹果公证（Notarization），数据默认在本机处理。

### 真实使用截图

#### 轻量视窗核心能力总览

![轻量视窗核心能力总览](./screenshots/01-overview.png)

#### 16 种分区布局、边缘吸附与缝隙联动调宽

![16 种分区布局、边缘吸附与缝隙联动调宽](./screenshots/02-tiling.png)

#### 工作场景保存与官网 Pro 虚拟高分屏工具

![工作场景保存与官网 Pro 虚拟高分屏工具](./screenshots/03-scenes.png)

#### 保存当前多屏桌面与附带网页文件夹为工作场景

![保存当前多屏桌面与附带网页文件夹为工作场景](./screenshots/04-scene-manager.png)

#### 按单次、每天或工作日定时自动载入场景

![按单次、每天或工作日定时自动载入场景](./screenshots/05-scene-schedule.png)

### 官方安装包、校验与自动升级说明

本仓库是 **轻量视窗（QuickLight Window Manager）** 的官方 macOS 直装安装包与 Sparkle 自动升级分发源（仅包含发布说明、安装包资产与 `appcast.xml`，不包含应用源代码）。镜像仓库：[Gitee](https://gitee.com/qlmac/QuickLightWindowManager)。

- 最新安装包下载：[Releases](https://github.com/qlmac/QuickLightWindowManager/releases/latest)
- Sparkle 自动更新清单：[`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightWindowManager/main/appcast.xml)
- 下载后可在终端校验哈希与 Apple 官方签名：

```bash
shasum -a 256 <下载的安装包.dmg>
codesign --verify --deep --strict --verbose=2 "/Applications/轻量视窗.app"
spctl -a -vv "/Applications/轻量视窗.app"
```

---

<a id="lang-en"></a>

## English — QuickLight Window Manager

**QuickLight Window Manager** helps you find any window across multiple displays and snap it into place in one step. Press `Option + Space` for per-display live window thumbnails, tile windows by drag-and-drop or shortcuts, and save complete multi-screen layouts as reusable scenes.

### Key Features & Highlights

- **Per-Display Window Previews & Search**: See live thumbnails and titles for every window grouped by display, with recent windows first and unified search for windows, scenes, and actions.
- **16 Layouts per Display**: Pick from 16 tiling layouts per monitor, drag window cards across screens into slots, or drop onto an occupied slot to swap.
- **25 Quick Actions & Edge Snapping**: Cycle split ratios with repeated shortcut presses, or drag windows to screen edges / hold `Option` to snap instantly.
- **Linked Gap Resizing & Global Undo**: Drag the divider between adjacent tiled windows to resize both sides together with snap-to-ratio alignment, custom inner/outer gaps, and `⌘Z` undo.
- **Saved Work Scenes & Schedules**: Save multi-display layouts, window assignments, websites, and folders, and restore them on demand or on a daily/weekday schedule.
- **Virtual HiDPI Displays & Presentation Tools (Direct Pro)**: Includes 25 true 2× HiDPI virtual display presets, a presentation monitor window, camera PiP, and soft-disconnect for external monitors.

### System Requirements & Licensing

- **Requirements**: macOS 14.0 (Sonoma) or later. Universal binary for Apple Silicon and Intel Macs, available in 9 languages.
- **Editions & Licensing**: Available as a Direct Edition and on the Mac App Store. The Direct Edition includes a 3-year promotional VIP license (one-click local activation, no account required); virtual displays and presentation tools are exclusive to the Direct Pro edition.
- **Security & Privacy**: Signed with an Apple Developer ID certificate and notarized by Apple. Processing stays on your Mac by default.

### Screenshots

| Feature | Preview |
| :--- | :---: |
| **QuickLight Window Manager Feature Overview** | <img src="./screenshots/01-overview.png" width="460" alt="QuickLight Window Manager Feature Overview" /> |
| **16 Tiling Layouts, Edge Snapping & Linked Gap Resizing** | <img src="./screenshots/02-tiling.png" width="460" alt="16 Tiling Layouts, Edge Snapping & Linked Gap Resizing" /> |
| **Work Scenes & Direct Pro Virtual HiDPI Display Tools** | <img src="./screenshots/03-scenes.png" width="460" alt="Work Scenes & Direct Pro Virtual HiDPI Display Tools" /> |
| **Save Multi-Display Layout, URLs & Folders as a Scene** | <img src="./screenshots/04-scene-manager.png" width="460" alt="Save Multi-Display Layout, URLs & Folders as a Scene" /> |
| **Scheduled Scene Loading (Once, Daily, Weekdays)** | <img src="./screenshots/05-scene-schedule.png" width="460" alt="Scheduled Scene Loading (Once, Daily, Weekdays)" /> |

### Releases, Verification & Auto-Updates

This repository hosts official macOS direct-download releases and the Sparkle `appcast.xml` feed for **QuickLight Window Manager** (binary distribution only; source code is not included). Mirror: [Gitee](https://gitee.com/qlmac/QuickLightWindowManager).

- Latest installer: [Releases](https://github.com/qlmac/QuickLightWindowManager/releases/latest) · [Website](https://www.qlmf.com/qlwindowmanager/en/) · [Help](https://www.qlmf.com/qlwindowmanager/help/) · [FAQ](https://www.qlmf.com/qlwindowmanager/faq/)
- Sparkle update feed: [`appcast.xml`](https://raw.githubusercontent.com/qlmac/QuickLightWindowManager/main/appcast.xml)

---

<a id="lang-zh-hant"></a>

## 繁體中文

**輕量視窗（QuickLight Window Manager）** — 專為多螢幕與多視窗打造的原生 Mac 分屏與工作場景工具，找視窗、排佈與還原桌面一步到位。

- 按 Option + 空白鍵依顯示器預覽視窗縮圖與標題，並可快速搜尋視窗與場景。
- 每塊螢幕獨立支援 16 種分區佈局，跨螢幕拖放即可貼合槽位或互換位置。
- 提供 25 項快捷動作、邊緣吸附分屏、鄰近視窗縫隙聯動調寬與 ⌘Z 全域復原。
- 將常用多屏佈局、網頁與資料夾存為工作場景，支援一鍵還原與定時載入。
- 官網直裝 Pro 版額外提供 25 檔 2× HiDPI 虛擬高分屏、簡報監看窗與攝影機畫中畫。

支援 macOS 14.0 以上（Apple Silicon 與 Intel 通用，經 Apple 公證） · [官方網站](https://www.qlmf.com/qlwindowmanager/) · [下載最新版](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-ja"></a>

## 日本語

**QuickLight Window Manager（軽量ウィンドウ）** — マルチディスプレイ環境で目的のウィンドウを素早く見つけ、分割配置や作業シーンの復元ができるネイティブ Mac ウィンドウ管理ツールです。

- Option + Space でディスプレイごとにウィンドウをサムネイル一覧表示し、素早く検索・切り替えできます。
- モニターごとに 16 種類の分割レイアウトを選択でき、ドラッグ＆ドロップでスロットへ配置・入れ替え可能です。
- 25 種類のショートカット動作、画面端スナップ、隣接ウィンドウの連動リサイズ、⌘Z での取り消しに対応。
- よく使う配置や関連 Web ページ・フォルダを作業シーンとして保存し、ワンクリックまたはスケジュールで復元できます。
- 公式サイト直販 Pro 版では 25 種類の 2× HiDPI 仮想ディスプレイやプレゼン用モニター機能も利用できます。

対応環境：macOS 14.0 以降（Apple Silicon / Intel ユニバーサル、Apple 公証済み） · [公式サイト](https://www.qlmf.com/qlwindowmanager/en/) · [最新版をダウンロード](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-ko"></a>

## 한국어

**QuickLight Window Manager** — 멀티 모니터 환경에서 창 미리보기, 화면 분할, 작업 씬 저장 및 복원을 빠르게 처리하는 네이티브 Mac 창 관리 도구입니다.

- Option + Space로 모니터별 창 썸네일과 제목을 한눈에 보고 빠르게 검색해 전환합니다.
- 디스플레이마다 16가지 분할 레이아웃을 독립 선택하고 드래그 앤 드롭으로 슬롯에 배치하거나 맞바꿀 수 있습니다.
- 25가지 단축키 동작, 화면 가장자리 스냅, 인접 창 경계 연동 크기 조절 및 ⌘Z 실행 취소를 지원합니다.
- 창 배치와 자주 여는 웹페이지·폴더를 작업 씬으로 저장하고 예약 시간 또는 원클릭으로 복원합니다.
- 공식 직설치 Pro 버전은 25단계 2× HiDPI 가상 디스플레이와 프레젠테이션 모니터 도구를 추가로 제공합니다.

시스템 요구 사항: macOS 14.0 이상 (Apple Silicon 및 Intel 유니버설, Apple 공증 완료) · [공식 웹사이트](https://www.qlmf.com/qlwindowmanager/en/) · [최신 버전 다운로드](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-de"></a>

## Deutsch

**QuickLight Window Manager** — Nativer Fenster- und Multi-Monitor-Manager für macOS mit Fenstervorschau, 16 Tiling-Layouts, Arbeitsszenen und virtuellen HiDPI-Displays.

- Option + Leertaste zeigt alle Fenster pro Monitor als Vorschau mit einheitlicher Suche.
- 16 individuelle Layouts pro Display mit Drag-and-Drop-Zuweisung und schnellem Tauschen belegter Bereiche.
- 25 Tastenkürzel, Einrasten am Bildschirmrand, gekoppeltes Skalieren angrenzender Fenster und ⌘Z-Rückgängig.
- Arbeitsszenen speichern Fensteranordnungen samt Websites und Ordnern – auf Wunsch mit Zeitplan.
- Die Direct-Pro-Version ergänzt 25 echte 2×-HiDPI-Virtuelle-Displays und Präsentationswerkzeuge.

Erfordert macOS 14.0 oder neuer (Universal für Apple Silicon & Intel, von Apple notarisiert) · [Offizielle Website](https://www.qlmf.com/qlwindowmanager/en/) · [Neueste Version](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-es"></a>

## Español

**QuickLight Window Manager** — Gestor nativo de ventanas y pantallas divididas para Mac con vista previa por monitor, 16 diseños y escenas de trabajo reutilizables.

- Pulsa Option + Espacio para ver miniaturas de cada ventana agrupadas por pantalla y buscarlas al instante.
- 16 diseños independientes por monitor con ajuste por arrastrar y soltar e intercambio automático de espacios.
- 25 acciones rápidas, ajuste a bordes, redimensionado sincronizado entre ventanas contiguas y deshacer con ⌘Z.
- Guarda distribuciones completas junto con páginas web y carpetas como escenas con carga programada.
- La edición Direct Pro añade 25 resoluciones de pantalla virtual 2× HiDPI y herramientas de presentación.

Requiere macOS 14.0 o posterior (Universal Apple Silicon e Intel, notarizado por Apple) · [Sitio oficial](https://www.qlmf.com/qlwindowmanager/en/) · [Última versión](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-fr"></a>

## Français

**QuickLight Window Manager** — Gestionnaire natif de fenêtres multi-écrans pour Mac : aperçu par moniteur, 16 dispositions, scènes de travail et écrans virtuels HiDPI.

- Affichez les vignettes de toutes vos fenêtres par écran avec Option + Espace et recherchez-les rapidement.
- 16 grilles indépendantes par moniteur, placement par glisser-déposer et échange rapide entre emplacements.
- 25 raccourcis clavier, aimantation aux bords, redimensionnement lié des fenêtres adjacentes et annulation ⌘Z.
- Enregistrez vos espaces de travail (fenêtres, pages web et dossiers) pour les restaurer en un clic ou selon un horaire.
- L'édition Direct Pro ajoute 25 écrans virtuels 2× HiDPI et des outils dédiés à la présentation.

Nécessite macOS 14.0 ou ultérieur (Universel Apple Silicon et Intel, notarié par Apple) · [Site officiel](https://www.qlmf.com/qlwindowmanager/en/) · [Dernière version](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<a id="lang-pt-br"></a>

## Português (Brasil)

**QuickLight Window Manager** — Gerenciador nativo de janelas e telas divididas para Mac com pré-visualização por monitor, 16 layouts e cenas de trabalho.

- Use Option + Espaço para ver miniaturas das janelas por tela e localizar rapidamente qualquer documento.
- 16 layouts independentes por monitor, com arrastar e soltar para encaixar ou trocar janelas de lugar.
- 25 atalhos rápidos, encaixe nas bordas, redimensionamento sincronizado entre janelas vizinhas e desfazer com ⌘Z.
- Salve layouts multimonitor com sites e pastas como cenas de trabalho, inclusive com carregamento agendado.
- A edição Direct Pro inclui 25 telas virtuais 2× HiDPI e recursos dedicados para apresentações.

Requer macOS 14.0 ou superior (Universal Apple Silicon e Intel, autenticado pela Apple) · [Site oficial](https://www.qlmf.com/qlwindowmanager/en/) · [Versão mais recente](https://github.com/qlmac/QuickLightWindowManager/releases/latest)

---

<div align="center">
  <sub>© QuickLight Mac (qlmf.com) · <a href="https://www.qlmf.com/qlwindowmanager/">中文官网</a> · <a href="https://www.qlmf.com/qlwindowmanager/en/">English</a> · <a href="https://www.qlmf.com/qlwindowmanager/help/">Help</a> · <a href="https://www.qlmf.com/qlwindowmanager/faq/">FAQ</a></sub>
</div>
