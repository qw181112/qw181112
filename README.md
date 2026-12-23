### Hi, I'm Rick (qw181112)

**Software Test Engineer & Builder（軟體測試工程師）**  
專注於 **自動化測試與品質把關**、**零成本無伺服器架構（$0 Serverless）** 與 **本機 AI 桌面／行動工具開發**——習慣把日常真實痛點做成「完全免費、開箱即用、有自動化測試護航」的實用工具。

---

### 🌟 Flagship Projects

#### 1. [Meridian 子午線（tw-stock）](https://github.com/qw181112/tw-stock)

> **每天自動幫你做完「盤前看風向 → 盤中算風險與盯盤 → 盤後選股與追蹤勝率」的免費台股個人投資助理**  
> 🔗 **[點此開啟線上即時看板 (Live Dashboard)](https://meridian-tw.pages.dev/)**

* **一站式日常投資工作流**：開盤前自動整理美股半導體與大盤風險溫度計；盤中輸入預算即可秒算股數、最大虧損與防雷檢查，持股破線時手機／電腦自動彈窗警示；盤後自動掃描台股熱門 120 檔產出「穩健低接／強勢突破」名單，並公開對照 0050 追蹤真實勝率。
* **完全 $0 維運的雲端＋本機架構**：整合 **Cloudflare Pages 主站（GitHub Pages 備援）**、**Cloudflare Workers / KV 專屬代理**（富果 → TWSE MIS → Yahoo 三層自動降級報價＋Workers AI 備援）、GitHub Actions 每日排程（已累積 **318+ 次全綠燈**）、Apps Script 彩色戰報，以及支援手機卡片 RWD 與 Quick Tunnel + HMAC-SHA256 安全連線的本機盤中監控哨兵。
* **測試驅動與資安隔離**：建立 **127 項自動化測試**（122 項 Python＋5 項 Cloudflare Worker）、前端靜態完整性檢查與每日 JSON 資料契約 Quality Gate，嚴格隔離個人金鑰與交易帳本。

#### 2. [MHS Auto QA（mhs-auto-qa）](https://github.com/qw181112/mhs-auto-qa)

> **將企業 Android 專機（Kiosk）在 Microsoft Intune 後台的設定與實機驗證全面自動化的端到端測試框架**  
> 🔗 **[點此開啟線上互動執行過程 Demo (Interactive Demo)](https://qw181112.github.io/mhs-auto-qa/)**

* **取代人工反覆點選與截圖驗收**：從讀取測資設定、自動操作 Intune 網頁後台下發政策，到連入 Android 15 裝置實測畫面與打包單檔驗收報告一條龍完成，大幅縮短 QA 驗證與回歸測試時間。
* **雙關卡驗證＋免付費本機實測**：串接 `Test Case JSON → Gate 0 靜態防呆（Fail-Fast）→ Gate 1 Intune Web Playwright → Gate 2 Android 15 ADB`；並自建開源 **Local DPC Bridge APK**，免付費企業 Tenant 也能在模擬器實測真實 Kiosk 鎖定與 Device Owner 政策，切換環境變數即可無縫接軌正式環境。
* **企業級資安脫敏與 CI 把關**：所有截圖、UI XML、Log 與報告強制執行自動 PII 個資遮蔽，搭配 GitHub Actions CI Quality Gate 確保零回歸。

---

### 🚀 More Projects

| Project | What It Does（做什麼用） | Tech Stack |
| :--- | :--- | :--- |
| [**stillread**](https://github.com/qw181112/stillread) | 貼上網址就能**去廣告純淨閱讀＋AI 一鍵產出文章懶人包**，免裝 App 手機電腦皆可用 | Cloudflare Workers, Workers AI, Readability, PWA, CI/CD |
| [**quicksnip**](https://github.com/qw181112/quicksnip) | **免安裝單檔 Windows 11 截圖工具**：支援視窗截圖、網頁**捲動長截圖**、快速標註與畫面釘選置頂 | C# 5.0 (.NET 4.x), Win32 API, CI/CD |
| [**live-caption-desktop**](https://github.com/qw181112/live-caption-desktop) | **看外語影片、玩遊戲或開會專用**：電腦離線免費產生**即時語音字幕、畫面 OCR 與雙語翻譯** | Python, CUDA faster-whisper, Ollama, RapidOCR |
| [**live-translate-mobile**](https://github.com/qw181112/live-translate-mobile) | **出國與跨語對話專用**：手機開網頁即用的**雙向即時語音翻譯官**（支援 180° 面對面分割與回譯校對） | HTML/JS PWA, Gemini Live API |

---

### Core Engineering Principles
- **Solve Real Daily Friction**: 所有工具都從真實工作與生活需求出發，打開就能用、不為了炫技而複雜化。
- **Zero-Cost & Sustainable**: 優先採用免費開源、靜態託管與自動化排程，實現 $0 維運成本。
- **Test-Driven Reliability**: 重視自動化單元測試、CI Quality Gate 與嚴格的資安／隱私隔離。
