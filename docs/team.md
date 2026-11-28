# 分工表

OpenSpec 組，兩位成員。每個功能是一個 OpenSpec change，一個 change 一個 branch 與 PR，由另一位成員 review 後合併。下表的負責人依 git 提交紀錄整理（`git log --grep=<change 名稱>`）。

| 成員 | 學號 | 角色 | 使用的 AI 代理 |
| --- | --- | --- | --- |
| 〔姓名〕（Kai） | 〔學號〕 | 教師端；後期兼學生端與 server | Claude Code |
| 黃靖庭 | 〔學號〕 | 學生端、server 骨架 | Codex |

## 各 change 負責人

「提案」指 explore／propose 與文件審閱，「實作」指 apply、測試與驗證紀錄。

### 第一階段：核心流程（11/14–11/24，已歸檔）

| change | 內容 | 提案 | 實作 |
| --- | --- | --- | --- |
| `add-api-contract-and-server-skeleton` | API 契約、server 骨架、階段與 SSE | 黃靖庭 | 黃靖庭 |
| `add-groups-and-student-entry` | 組別設定、學生選組進場 | 黃靖庭 | 黃靖庭 |
| `add-guided-notes-import` | 學習單匯入（xlsx、Google 試算表連結） | Kai | Kai |
| `add-teacher-console` | 老師登入、教師控制台、開始與結束搶答 | Kai | Kai |
| `add-buzz-in-submission` | 搶答送出、順位、同組重複送出 | 黃靖庭 | 黃靖庭 |
| `add-student-answering-ui` | 學生作答畫面、草稿保存 | 黃靖庭 | 黃靖庭 |
| `add-results-computation` | 判定結果推導（`server/results.js`） | Kai | Kai |
| `add-teacher-monitoring` | 老師即時監看 | Kai | Kai |
| `add-student-results` | 學生結果頁 | 黃靖庭 | 黃靖庭（review 後續修正：Kai） |
| `add-guided-notes-export` | 寫回 Google 試算表、下載 xlsx | Kai | Kai |
| `add-results-csv-export` | 下載 CSV | Kai | Kai |
| `add-server-error-logging` | server 未預期錯誤記錄 | Kai | Kai |

### 第二階段：共同契約補齊與加分功能（11/25–11/28）

這個階段學生端成員的 AI 額度用完，學生端與 server 的部分由 Kai 接手，學生端成員負責 review。

| change | 內容 | 提案與實作 |
| --- | --- | --- |
| `add-submission-void` | 老師作廢作答（D24） | Kai |
| `add-student-void-notice` | 學生頁顯示作廢與重送 | Kai |
| `add-countdown-and-reset` | 倒數自動結束、重設活動（D19） | Kai |
| `add-student-countdown-and-reset` | 學生頁倒數與重設提示 | Kai |
| `add-fair-ranking` | 公平順位與作廢連鎖重判（D14、D25） | Kai |
| `add-student-fair-ranking-notice` | 學生結果頁說明公平順位 | Kai |
| `add-projector-board` | 投影看板與各組在線狀態 | Kai |
| `add-student-language-switch` | 學生頁繁中／English | Kai |
| `add-teacher-language-switch` | 教師控制台與看板繁中／English | Kai |
| `fix-student-entry-phase-race` | 進場與開始搶答同時發生時畫面退回等待的修正 | Kai |

## 共用文件

| 文件 | 負責 |
| --- | --- |
| [`docs/explore_summary.md`](explore_summary.md) 需求探索摘要 | 黃靖庭起草，兩人共同維護 |
| [`docs/api-contract.md`](api-contract.md) API 契約 | 每個 change 的負責人更新自己的端點 |
| [`docs/submission-record.md`](submission-record.md) 作答紀錄與判定結果 | Kai 起草，學生端成員確認作答紀錄欄位 |
| 與 Spec Kit 組的共同契約對齊 | Kai |
| README、分工表 | Kai |
| Demo 影片 | 〔填入〕 |
