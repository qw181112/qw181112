### Hi, I'm Rick (`qw181112`)

Software Test Engineer & Builder（軟體測試工程師）— 專注於 **自動化測試與品質把關**、**零成本無伺服器架構 ($0 Serverless)** 與 **本機 AI 桌面／行動工具開發**。

---

### 🌟 Flagship Project｜[Meridian 子午線（tw-stock）](https://github.com/qw181112/tw-stock)

> **Zero-Server, $0-Cost Taiwan Stock Quantitative Screening, Risk Discipline Dashboard & Intraday Sentinel**  
> 🔗 **[點此開啟線上即時看板 (Live Dashboard)](https://qw181112.github.io/tw-stock/)**

* **完全 $0 維運的五層混合架構**：整合 GitHub Actions 雲端自動排程（已累積 **318+ 次全綠燈執行**）、GitHub Pages 純前端看板、Google Apps Script 每日戰報推播，以及本機盤中無黑窗監控哨兵。
* **高可用三層報價容錯與風控狀態機**：串接 **Fugle 富果即時 API → TWSE MIS → Yahoo Finance** 自動降級防限流；內建除息假破線豁免、台股合法升降單位（Tick Size）對齊、洗盤日濾網與防洗版通知冷卻機制。
* **測試驅動與資安隔離**：建立 **112+ 項自動化單元測試**、前端靜態完整性檢查與 GitHub Actions CI Quality Gate，嚴格隔離私密金鑰與個人帳本。

---

### 🚀 More Projects

| Project | Domain | Tech Stack |
| :--- | :--- | :--- |
| [**mhs-auto-qa**](https://github.com/qw181112/mhs-auto-qa) | Microsoft Intune MHS 企業級端到端自動化測試框架（Dual-Gate＋自動 PII 遮蔽） | Python, Playwright, Android ADB, CI/CD |
| [**live-caption-desktop**](https://github.com/qw181112/live-caption-desktop) | Windows 11 100% 免費本機 AI 即時字幕與雙軌翻譯套件 | Python, CUDA faster-whisper, Ollama, RapidOCR |
| [**live-translate-mobile**](https://github.com/qw181112/live-translate-mobile) | 零伺服器單檔 PWA 行動端雙向即時語音翻譯官 | HTML/JS PWA, Gemini Live API |
| [quicksnip](https://github.com/qw181112/quicksnip) | Windows 11 零依賴單檔截圖、長截圖與深色標註工具 | C# 5.0 (.NET 4.x), Win32 API, CI/CD |

---

### Core Engineering Principles
- **Zero-Cost & Sustainable**: 優先採用免費開源、靜態託管與自動化排程，實現 $0 維運成本。
- **Test-Driven Reliability**: 注重自動化單元測試、CI Quality Gate 與嚴格的資安／隱私隔離。
