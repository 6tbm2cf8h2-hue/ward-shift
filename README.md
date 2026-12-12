# 神經外科病房一班通｜護士輪班模擬遊戲

單檔網頁遊戲（純 HTML / CSS / JavaScript，唔使 build、唔使安裝套件）。你扮演神經外科病房護士，喺 8 小時班次內處理：

- ⚡ **抽搐**：按次序處理（保護安全、保持呼吸道、給氧吸痰、量血糖／PRN 藥、發作後評估）
- 🚨 **GCS 下降＋瞳孔不等**：判斷邊側瞳孔放大、即時處理清單、SBAR 致電醫生
- 🧪 **俾 Mannitol**：核對、過濾器、尿管、監測血壓／血鈉／神經狀態
- 🛏️ **收症／準備**：早班 DSA、CT perfusion、**術前 stenting**、**ICU 轉入氣管造口 (trache)**；午班 stenting 術後、**LP 準備**、急性中風、腦出血 (ICH)；夜班 LP、ICH、中風
- 📊 **風險評估**（ICU 轉入 trache 病人）：Morse 跌倒、Autar DVT（簡化）、Norton 壓瘡，逐項計分再判斷風險級別
- 🧑‍⚕️ **電話**：醫生口頭加醫囑（覆述核對，有疑問要澄清）、家屬來電問病情（核對身份、私隱）；亦有家屬喺床邊問病情、需要傳譯等情境
- 🧍 **病人多元化**：12 位病人隨機抽 6 位入住，包括年輕外傷、認知障礙、失語、需傳譯、糖尿病、吞嚥困難等
- 💊 派藥（三讀五對、手帶核對、相似藥名／劑量陷阱）
- 🩺 生命表徵（含 Cushing 反應）＋ SBAR、🧠 GCS 神經觀察、📞 電話、👪 家屬溝通
- 🚻🍙💧 體力、膀胱、飢餓管理，收工前交班揀重點

## 玩法（病房平面圖）

- 地圖左邊係廁所、便當／沙發室、護士站（電話、交班電腦）、治療室（治療車）同電梯；右邊係 4 間病房、8 張床（1–6 床有病人，7–8 床係空床，新症會喺度出現「新」標記）。
- 點床邊標記（藥／量／腦／抽／急／露／家／新）會行過去處理；標記外圈係倒數。派藥同 Mannitol 會先經治療室推治療車。
- 電話響要去護士站接；廁所、便當、沙發可補充膀胱、飢餓、體力，但行路同用時間都會令時鐘繼續走。
- 開班有交班畫面，頂部「工作單」睇今日時間線同病房動態，「更多」有交班單、縮寫小卡、全螢幕。

> 純屬教育及娛樂用途，情境已簡化，不可作臨床指引。內容（藥物、數值、情境）請按你機構嘅政策自行審視。

## 本機執行

直接用瀏覽器打開 `index.html` 就得；或者：

```bash
npx serve .
# 或
python3 -m http.server 8080
```

## 放上 GitHub 並公開

```bash
git init
git add index.html README.md
git commit -m "Initial commit: ward shift game"
git branch -M main
git remote add origin https://github.com/<你的帳號>/ward-shift.git
git push -u origin main
```

### 方法 A：GitHub Pages（免費）
Repository → **Settings → Pages** → Source 選 `Deploy from a branch`，Branch 選 `main` / `(root)` → Save。幾分鐘後網址係 `https://<你的帳號>.github.io/ward-shift/`。

### 方法 B：Vercel（類似你參考嗰個網站）
1. 去 [vercel.com](https://vercel.com) 用 GitHub 登入。
2. **Add New → Project**，揀呢個 repository。
3. Framework Preset 揀 **Other**，其他留空（冇 build command），按 Deploy。

## 點樣改內容

所有遊戲資料都喺 `index.html` 內 `/* ===== 遊戲資料 ===== */` 嗰段：

| 想改咩 | 改邊個變數 |
|---|---|
| 病人池（每班隨機抽 6 位）、特點、藥單 | `POOL`、`ALL_DRUGS` |
| 風險量表分數同級別 | `SCALES`（Morse／Autar／Norton）、`genFacts()` |
| 收症清單（DSA／CTP／stenting／stroke／ICH） | `ADM`，同每班幾時收邊種：`SHIFTS[x].adm` |
| 抽搐、意識下降出現機率 | `SHIFTS[x].seiz`、`SHIFTS[x].det` |
| 抽搐步驟、意識下降同 Mannitol 清單 | `doSeizure()`、`doDeterio()`、`doMannitol()` |
| 異常生命表徵同 SBAR 內容 | `ABN` |
| 電話／家屬情境同回饋 | `PHONE`、`FAMILY` |
| 交班嘅干擾項／補充項 | `NOISE`、`FILLER` |
| 縮寫小卡 | `ABBR` |
| 三個班別嘅難度（體力消耗、派藥數量、電話／家屬機率） | `SHIFTS` |
| 遊戲速度 | `TICK_MS`（現實幾毫秒 = 遊戲 1 分鐘） |
| 任務限時 | `TASKS[x].win`（遊戲分鐘） |

評級門檻喺 `endShift()` 入面嘅 `grade`。

## 風險量表說明

- **Morse**：跌倒史、多於一個診斷、行走輔助、靜脈輸液、步態、精神狀態；低 0–24、中 25–44、高 ≥45。
- **Autar DVT**：遊戲用簡化版（年齡、BMI、活動能力、手術），正式量表另有特殊風險、創傷、高風險疾病等項目；級別 ≤6 冇風險、7–10 低、11–14 中、≥15 高。
- **Norton**：身體狀況、精神狀態、活動、移動、失禁，每項 1–4 分；遊戲以 ≤14 為有風險。
- 各院量表版本、風險分界同跟進措施可能不同，請按你哋部門嘅表格同政策修改 `SCALES`。

## 遊戲規則簡述

- 每個任務有倒數條，逾時 −15 分。完成任務會用去遊戲時間（例如派藥 15 分鐘）。
- 體力會隨時間下降；膀胱、飢餓會上升。膀胱爆煲或體力歸零都會扣分／被迫收工。
- 體力低於 30% 時，所得分數減半。
- 抽搐、意識下降、Mannitol 屬緊急任務，逾時扣 25 分。
- 意識下降處理正確後，醫生會開 Mannitol 醫囑，你要接住核對同給藥。
- 完成任務用去嘅遊戲時間可喺 `finish()` 內嘅 `0.6` 調整難度。
- 打開任何視窗時遊戲時間會暫停；切換分頁亦會自動暫停。
