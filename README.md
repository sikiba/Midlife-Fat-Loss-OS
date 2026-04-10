是一個以 Obsidian 為核心的個人健康 intelligence vault，用來支援 40+ 女性的減脂專案。它會把每日紀錄整理成每週回顧，並依照恢復、症狀、依從性與訓練完成度，生成下一週的訓練與營養重點。

這不是泛用型體重追蹤器。系統預設重視：

- 減脂與體組成（body recomposition）
- 肌肉與力量保留
- 恢復品質與可持續性
- 症狀與壓力對訓練決策的影響

## Vault 內容

- `01_Daily_Logs/`：每天填寫一份日誌，是整個系統的主要資料來源
- `02_Weekly_Reviews/`：由腳本產出的每週回顧
- `03_Training_Plans/`：由腳本產出的下週計畫
- `04_Knowledge/`：實務規則與決策原則
- `05_Data/`：預留給結構化資料檔案
- `templates/`：Obsidian 模板
- `scripts/`：解析日誌、生成週回顧與下週計畫的 Python 程式

## 每天怎麼使用

1. 在 `01_Daily_Logs/` 新建當天筆記，建議直接套用 `templates/daily-template.md`
2. 補上 frontmatter 欄位：
   - cycle day、BBT、是否月經中
   - 睡眠時數與裝置睡眠分數
   - 步數
   - 體重與腰圍
   - 訓練類型與 RPE
   - 能量、壓力、飢餓
   - `food_log`
   - 症狀
   - 計畫執行度與偏離原因
3. 在下方 sections 簡單記錄訓練、飲食、恢復與備註

## Daily log data model

目前 daily log 採用低摩擦（low-friction）輸入原則：

- 不再要求手動填 `protein_g`、`fiber_g`、`calories_est`
- 改用 `food_log` 記錄吃了什麼，Codex 之後再推斷營養品質
- 不要求在輸入當下做宏量營養計算
- `cycle_status` 改為：
  - `cycle_day`：整數
  - `bbt`：浮點數
  - `menstruation`：布林值
- `adherence_score` 改為：
  - `plan_adherence`：`full` / `partial` / `none`
  - `deviation_reason`：文字
- `sleep_quality` 改為 `sleep_score`，優先使用 Garmin 等裝置分數

### Subjective scales

`energy`、`hunger`、`stress` 一律使用 1 到 5 分：

- `1`：非常低 / 幾乎沒有
- `2`：偏低 / 輕微
- `3`：中等 / 可接受
- `4`：偏高 / 明顯
- `5`：非常高 / 很強烈

解讀方向：

- `energy`：分數越高代表精神與可執行性越好
- `hunger`：分數越高代表飢餓感越強
- `stress`：分數越高代表壓力越高

## 每週流程

第一版目前不需要安裝第三方依賴，直接使用 Python 3 標準函式庫即可執行。

如果你仍想建立虛擬環境，也可以：

```bash
python -m venv .venv
source .venv/bin/activate
# requirements.txt 目前沒有必要套件
```

之後每週執行：

```bash
python scripts/weekly_review.py
python scripts/generate_plan.py
```

### 腳本功能

- `python scripts/parse_daily_logs.py`
  - 讀取 `01_Daily_Logs/` 的 Markdown 與 YAML frontmatter
  - 轉成可分析的表格資料

- `python scripts/weekly_review.py`
  - 抓最近 7 天 daily logs
  - 計算睡眠、步數、能量、壓力、依從性、訓練完成次數、體重趨勢、腰圍趨勢與症狀頻率
  - 從 `food_log` 推斷 nutrition quality 與 protein anchors
  - 從 `cycle_day` + `bbt` 推斷可能的 cycle phase
  - 輸出到 `02_Weekly_Reviews/YYYY-W##.md`

- `python scripts/generate_plan.py`
  - 讀取最新 weekly review
  - 根據恢復、依從性與症狀規則，產出下週計畫
  - 輸出到 `03_Training_Plans/YYYY-W##-Plan.md`

## 立即測試

專案已內建 7 份 sample daily logs，所以第一版可以直接跑通，不需要先手動改程式。

預期流程：

```bash
python scripts/weekly_review.py
python scripts/generate_plan.py
```

跑完後，你會看到：

- 一份新的 `02_Weekly_Reviews/YYYY-W##.md`
- 一份新的 `03_Training_Plans/YYYY-W##-Plan.md`

## 之後如何調整門檻（thresholds）

如果未來想客製化規則，最常調整的是以下幾類：

- nutrition quality / protein anchor 推斷規則：`scripts/parse_daily_logs.py` 與 `scripts/weekly_review.py`
- 低睡眠門檻：預設 `< 6.5` 小時視為不適合升級訓練
- 低能量 / 高壓力門檻：預設能量 `<= 2.5`、壓力 `>= 3.5`
- 低依從性門檻：預設 adherence rate `< 0.6`
- 訓練建議結構：可在 `scripts/generate_plan.py` 與 `04_Knowledge/` 的知識筆記中調整

## 設計原則

- 不只看體重，還看腰圍、表現、恢復與症狀
- 不預設走激進節食
- 若恢復差，先簡化，不先加碼
- 即使週進展不完美，也以可持續與能持續執行為優先
