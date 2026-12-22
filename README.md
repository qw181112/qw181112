### Hi, I'm Rick (qw181112)

Software Test Engineer & Builder（軟體測試工程師）— 專注於 **自動化測試與品質把關**、**零成本無伺服器架構 ($0 Serverless)** 與 **本機 AI 桌面／行動工具開發**。

---

### 🌟 Flagship Projects

#### 1. [Meridian 子午線（tw-stock）](https://github.com/qw181112/tw-stock)

> **Zero-Server, $0-Cost Taiwan Stock Quantitative Screening, Risk Discipline Dashboard & Intraday Sentinel**  
> 🔗 **[點此開啟線上即時看板 (Live Dashboard)](https://meridian-tw.pages.dev/)**

* **完全 $0 維運的雲端＋本機混合架構**：整合 **Cloudflare Pages 主站（GitHub Pages 備援）**、**Cloudflare Workers / KV 專屬代理（Workers AI 備援與固定入口）**、GitHub Actions 自動排程（已累積 **318+ 次全綠燈執行**）、Google Apps Script 每日戰報推播，以及支援手機卡片 RWD 與 **Quick Tunnel + HMAC-SHA256 認證** 的本機盤中無黑窗監控哨兵。
* **高可用三層報價容錯與風控狀態機**：串接 **Fugle 富果即時 API → TWSE MIS → Yahoo Finance** 自動降級防限流；內建除息假破線豁免、台股合法升降單位（Tick Size）對齊、洗盤日濾網與防洗版通知冷卻機制。
* **測試驅動與資安隔離**：建立 **127 項自動化測試**（122 項 Python ＋ 5 項 Cloudflare Worker）、前端靜態完整性檢查與 GitHub Actions CI Quality Gate，嚴格隔離私密金鑰與個人帳本。

#### 2. [MHS Auto QA（mhs-auto-qa）](https://github.com/qw181112/mhs-auto-qa)

> **Microsoft Intune Managed Home Screen (MHS) 企業級端到端自動化測試框架**  
> 🔗 **[點此開啟線上互動執行過程 Demo (Interactive Demo)](https://qw181112.github.io/mhs-auto-qa/)**

* **資料驅動＋雙關卡（Dual-Gate）端到端驗證**：完整串接 Test Case JSON → Gate 0 靜態防呆（Fail-Fast）→ Gate 1 Intune Web Playwright 自動化 → Gate 2 Android 15 ADB 裝置端實測寫入與單檔報告打包。
* **自建開源 Local DPC Bridge APK**：免付費企業 Tenant 也能在 Android 15 模擬器實測真實 Kiosk 鎖定與 Device Owner 政策，切換環境變數即可無縫接軌正式 Intune。
* **企業級資安脫敏與 CI 把關**：所有截圖、UI XML、Log 與報告強制執行自動 PII 遮蔽，搭配 GitHub Actions CI Quality Gate 確保零回歸。

---

### 🚀 More Projects

| Project | Domain | Tech Stack |
| :--- | :--- | :--- |
| [**stillread**](https://github.com/qw181112/stillread) | 100% 免費無伺服器網頁淨化閱讀器與 AI 懶人包 PWA（三層容錯擷取＋通關密語額度保護） | Cloudflare Workers, Workers AI, Readability, PWA, CI/CD |
| [**quicksnip**](https://github.com/qw181112/quicksnip) | Windows 11 零依賴單檔截圖、長截圖與深色標註工具 | C# 5.0 (.NET 4.x), Win32 API, CI/CD |
| [**live-caption-desktop**](https://github.com/qw181112/live-caption-desktop) | Windows 11 100% 免費本機 AI 即時字幕與雙軌翻譯套件 | Python, CUDA faster-whisper, Ollama, RapidOCR |
| [**live-translate-mobile**](https://github.com/qw181112/live-translate-mobile) | 零伺服器單檔 PWA 行動端雙向即時語音翻譯官 | HTML/JS PWA, Gemini Live API |

---

### Core Engineering Principles
- **Zero-Cost & Sustainable**: 優先採用免費開源、靜態託管與自動化排程，實現 $0 維運成本。
- **Test-Driven Reliability**: 注重自動化單元測試、CI Quality Gate 與嚴格的資安／隱私隔離。
