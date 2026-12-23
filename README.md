# 班級經濟

課堂用的班級經濟系統：老師管理計分，學生可以投資、花分數闖關拿徽章。純前端靜態網頁，不需要建置；資料由 Google Apps Script 後端存取，並同步到 Google 試算表。

網站（GitHub Pages）：https://lamp4615-design.github.io/classroom-economy-board/

## 資料夾結構

```
classroom-economy-board/
├─ index.html          入口頁：學生的投資、闖關在上面，老師的計分板在下面
├─ scoreboard.html     班級計分板＋大螢幕模式（老師）
├─ invest.html         投資市場：K 線、均線、成交量、多標的買賣（學生）
├─ game.html           闖關挑戰（學生）
├─ docs/               說明文件
│  ├─ daily-routine.md      老師每日流程（先看這份）
│  ├─ scoreboard.md         計分板與大螢幕模式
│  ├─ teacher-dashboard.md  教師後台
│  └─ backend.md            後端設定、老師工具、常見問題
└─ local/              ⚠ 只在老師電腦，不上 GitHub（.gitignore 排除）
   ├─ teacher.html          教師後台
   ├─ Code.gs               後端程式碼（貼進 Apps Script）
   ├─ shared/               前後端共用的計分規則
   ├─ tests/                自動測試與本機試用伺服器
   ├─ game-src/             闖關遊戲原始碼
   └─ archive/              舊版檔案，只留存不再使用
```

上面四個 `.html` 是公開網站，學生用的網址就是它們的檔名，**不要搬動或改名**。

`local/` 含學生資料入口與後端細節，只存在這台電腦。請自行備份整個 `local/` 資料夾（例如複製到雲端硬碟）。

## 怎麼用

| 我要… | 去哪裡 | 說明 |
| --- | --- | --- |
| 知道每天、每週、月考、期末要做什麼 | — | [老師每日流程](docs/daily-routine.md) |
| 上課計分、管理學生 | `scoreboard.html` | [計分板與大螢幕模式](docs/scoreboard.md) |
| 讓學生自己投資 | 把 `invest.html` 網址給學生 | 見下方「投資市場」 |
| 看誰需要關心、輔導配對、登記月考、印家長報告、學期結算、還原備份 | 用瀏覽器開 `local/teacher.html` | [教師後台](docs/teacher-dashboard.md) |
| 第一次設定或更新後端 | 把 `local/Code.gs` 貼進 Apps Script | [後端設定](docs/backend.md) |

## 投資市場

提供乙太幣、黃金、台灣加權指數三個標的，使用真實行情：

- 乙太幣：CoinGecko
- 黃金、台灣加權指數：Yahoo Finance

行情由後端 Apps Script 定期抓取並快取（每 15 分鐘更新一次），買賣結算也在後端完成。

- **放大倍數**：新買進的部位漲跌放大 5 倍，最多賠光投入的分數。要調整就在 Apps Script 指令碼屬性加 `CE_LEVERAGE`（1～10，1 等於不放大）；改了只影響之後的買進。
- **持倉現值**算法是 `max(0, qty × 價格 − margin)`，後端、`invest.html`、`scoreboard.html` 三邊要一致。
- **排行榜**：學生頁顯示班級前 5 名的姓名與報酬率，加上自己的名次。

## 闖關遊戲

`game.html`：10 個關卡，一關比一關難，花分數挑戰、通關拿徽章（通關不退分數，是把分數花在挑戰上的設計）。

- **難度遞增**：記憶翻牌 → 找碴 → 推箱子 → 數列規律 → 24 點 → 成語 → 迷宮 → 6×6 數獨 → 推理密室 → 王者試煉（記憶＋24 點＋大迷宮連闖三關）。每一關的題目都是依種子**隨機產生**，並用程式驗證「一定有解、題目沒有歧義」（24 點只出整數算得出來的題、數獨與推理題保證唯一解、迷宮一定連通、推箱子有卡死偵測與重來機會）。
- **班級排行榜**：地圖畫面顯示全班通關關數排名與「🔥 正在挑戰」的同學（只有姓名與關數，不顯示分數；40 秒自動更新）。
- **花費、前置關卡由後端把關**：前端傳來的花費不採信；同一次挑戰重送不會重複扣分；結算失敗會自動重試，不會因為網路不穩弄丟通關。
- **教師後台**可看全班各關通關率、卡關的人，以及每位學生最近 15 次挑戰過程（見 [教師後台](docs/teacher-dashboard.md)）。
- 原始碼在 `local/game-src/`（只在老師電腦）：改那裡再 `python build.py`，不要直接改 `game.html`。花費表在 `game-src/10-core.js` 的 `LEVELS` 與 `Code.gs` 的 `GAME_LEVELS_`，**兩邊要一致**。

## 改程式時要一起改的地方

- **判讀規則**（誰是「需關心／留意」）：`local/teacher.html` 的 `judge()` 和 `local/Code.gs` 的 `judgeStudent_`／`classContext_` 要一致，每週摘要信與每日狀態紀錄用的是後端那份。
- **計分規則**（加扣分、月考、借還款、復原）：只改 `local/shared/ops.js`，再執行 `python local/shared/embed.py` 寫進 `scoreboard.html` 和 `Code.gs`。
- **存取金鑰**：各頁面的 `API_KEY` 必須和 Apps Script 指令碼屬性 `CE_API_KEY` 完全一致。
- **後端改完**一定要在 Apps Script 重新部署「新版本」，網頁才會用到新程式。
