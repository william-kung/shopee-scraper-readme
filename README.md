# Shopee Scraper Bot

> **這是私有專案（private repository）。** 需要作者事先授權才能取得程式，請勿轉傳本頁或程式碼。
> Access requires approval from the author — info@dotdotread.com. Please do not share.

**一句話：** 用你設定的關鍵字抓 Shopee 賣場，自動換算成「每盒多少錢」，
把比官方價便宜的賣家挑出來，並輸出 CSV／HTML 報告。

**In one sentence:** scrape Shopee search results for your keywords, normalise pack sizes and
gifts, then rank sellers by real per-box price against your official reference price.

這份說明分兩部分，**第一次使用只要看第一部分**：

| 部分 | 給誰看 | 內容 |
| --- | --- | --- |
| **第一部分：安裝與使用** | 第一次用、不想碰程式碼的人 | 安裝、第一次開啟、四個頁籤怎麼按、更新、卡住怎麼辦 |
| **第二部分：進階參考** | 想改設定或看計算規則的人 | `products.json` 欄位、價格計算、DeepSeek、指令列、專案結構 |

任何一段看不懂，直接寄信問作者（info@dotdotread.com），不要自己猜指令。

---

# 第一部分：安裝與使用

## 這是什麼？裝好之後你會得到什麼？

1. 你給它關鍵字（例如 `即溶黑咖啡`），它用一個**真正的瀏覽器**去 Shopee 搜尋、
   一筆一筆打開賣場。
2. 它把每個規格（`2gX30條/盒`、`3入組(送牛奶瓶)`、`4盒價`…）換算成**每盒價**與**每條價**，
   順便把贈品記下來。
3. 它拿你設定的**官方每盒價**當基準，算出折價 %，分成 🔴 警示／🟠 觀察／🟣 待確認。
4. 你可以下載 CSV（Excel 可直接開）或一份 HTML 報告，轉給同事或自己留底。

整個過程不用寫程式；只有 Shopee 跳出驗證時需要你動一下手（程式會**出聲**提醒）。

| 功能 | 說明 |
| --- | --- |
| 驗證提醒 | 跳出 CAPTCHA 時響提示音，讓你知道要回瀏覽器處理，處理完按「繼續」 |
| 抓齊所有規格 | 用深度優先（DFS）把每個顏色／包裝／組合都點過一遍，不只抓第一頁 |
| 中斷也保得住 | 每抓到一筆商品就整份重寫 `*_details.json`（暫存檔＋原子置換），中途按停止、當掉或斷線都還有已抓到的資料，檔案也不會只寫一半 |
| 隨機等待 | 模擬真人節奏，降低被判定成機器人的機率 |
| 自動清理＋比價 | 認得盒數、每盒數量、贈品、限購與最低購買量，換算成同一基準再比較 |

> ⚠️ **抓越多越容易被擋。** 每個關鍵字 3～10 筆就好，不要一天重複抓好幾次。

## English quick start（install · first run · use · update）

Detailed Chinese steps come right after this block; this is the whole flow in English.

**1. Install once** (needs access to the private repo — ask info@dotdotread.com):

```bash
# 1a. install uv, then CLOSE and REOPEN the terminal (or you get "command not found: uv")
curl -LsSf https://astral.sh/uv/install.sh | sh
#    Windows PowerShell: powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
#    Homebrew instead:   brew install uv

# 1b. get the code (SSH key required: https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
git clone git@github.com:william-kung/shopee-scraper.git
cd shopee-scraper

# 1c. install Python + packages — uv downloads Python 3.14 itself, you do NOT install Python manually
uv sync

# 1d. install the browser Playwright drives — REQUIRED, and easy to miss
uv run playwright install firefox
#    if that says "Failed to spawn: playwright", use: uv run python -m playwright install firefox

# 1e. verify (prints your products and past scrapes)
uv run python -m analysis.cli --list
```

If 1d is skipped the app still opens, but **▶ 開始抓取 fails** with `Executable doesn't exist` /
`Please run … playwright install`.

**2. Open the app**

* **macOS:** double-click `run_ui.command`. If macOS blocks it: right-click → **Open** → **Open**,
  or System Settings → Privacy & Security → **Open Anyway**. If it flashes and closes, run
  `./run_ui.command` in the terminal to see the real error.
* **Windows / Linux:** `uv run streamlit run app.py`
* Your browser opens `http://localhost:8501`. Close the terminal window (or ⌃C) to stop the app.

**3. First use — in this order (tab ② comes before ①)**

1. **② 商品與價格設定** — check product name, keyword, units per box and the official **per-box
   reference price**, then save. Every discount % is measured against that price.
2. **① 抓取資料** — pick a keyword, set **3–5** results, keep 「背景執行」 **unchecked**, press
   **▶ 開始抓取**. A real browser window opens. If Shopee shows a CAPTCHA a sound plays: solve it in
   the browser, then press **✅ 已完成驗證，繼續**. Scraped data lands in
   `scraped_data/<time>_<keyword>_details.json`.
3. **③ 資料整理** — choose the run, press **🧹 開始整理**. You get offer counts plus three lists:
   包裝待確認 (pack size unknown, excluded from comparisons), 賣家待確認 (cheap but downgraded by
   the conservative rules), 已排除 (other products/brands).
4. **④ 盒數階梯與折價** — per-seller 1/2/3/4/5+ box price ladder (**prices are links** to the
   listing), a bar chart, and downloads: ladder CSV, watchlist CSV, HTML report, or
   **📁 輸出所有檔案到資料夾** which writes everything to `analysis_out/`.

**4. Update**

* **macOS:** double-click `update.command` (it runs `git pull --ff-only` then `uv sync`).
* **Any OS:** `git pull --ff-only && uv sync` inside the project folder.
* Your settings (`user/products.json`) and everything in `scraped_data/` are **not** touched —
  no `git stash` needed. Just reopen with `run_ui.command`.
* If scraping later complains about a missing browser: `uv run playwright install firefox` again.

**5. Where things live**

| What | Where |
| --- | --- |
| Your settings | `user/products.json` (auto-created on first run from `products.json`; updates never overwrite it) |
| Scrape output | `scraped_data/<time>_<keyword>_details.json` (plus a `.png` screenshot; `runs.jsonl` is the run index the app maintains) |
| Reports | `analysis_out/` or your browser's Downloads folder |
| Errors | `error.log` |

Keep the result count small (3–10 per keyword). Scraping hard gets you CAPTCHA'd or blocked.

---

## 需要準備什麼？

| 項目 | 說明 |
| --- | --- |
| 一台電腦 | **macOS 最方便**（專案附雙擊腳本）；Windows／Linux 也能用，只是要自己打指令 |
| GitHub 帳號＋授權 | 這是私有專案，先寄信給作者（info@dotdotread.com）取得權限 |
| 網路 | 安裝與抓取都需要 |
| 硬碟空間 | 約 2～3 GB（Python、瀏覽器、抓取下來的截圖與資料） |
| 時間 | 第一次安裝約 10 分鐘 |

**不需要**自己安裝 Python，也**不需要**會寫程式：下面的 `uv` 會自動下載正確的 Python 版本。

---

## 安裝（整台電腦只要做一次）

> 以下指令都要打在「終端機」：macOS 按 ⌘+空白 輸入 `Terminal`；
> Windows 開「PowerShell」。複製一整行貼上、按 Enter 就好。

### 步驟 1：安裝 `uv`（套件管理員）

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows（PowerShell）：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

有 Homebrew 的話也可以 `brew install uv`。

裝完**先把終端機視窗關掉、再開一個新的**（很重要，不做會一直出現 `command not found: uv`），
然後輸入 `uv --version`，有版本號就代表成功。

### 步驟 2：取得程式

**方式 A（建議，之後更新最省事）**——需要 SSH 授權，
設定方式見 GitHub 官方說明：
<https://docs.github.com/en/authentication/connecting-to-github-with-ssh>

```bash
git clone git@github.com:william-kung/shopee-scraper.git
cd shopee-scraper
```

**方式 B（不熟 Git 的人）**——在 GitHub 專案頁面按 **Code → Download ZIP**，
解壓縮到例如「文件」資料夾（路徑不要有奇怪符號），再進到該資料夾：

```bash
cd ~/Documents/shopee-scraper
```

缺點：之後更新要重新下載一次（做法見「更新到最新版」最後一段）。

### 步驟 3：安裝套件

確定終端機在專案資料夾裡（提示字元前的路徑結尾是 `shopee-scraper`），執行：

```bash
uv sync
```

第一次會順便下載 Python 3.14 與所有套件，約 1～3 分鐘；之後幾乎是秒完成。

### 步驟 4：下載抓取用的瀏覽器 ⚠️ 最常漏掉的一步

```bash
uv run playwright install firefox
```

約 100～150 MB，整台電腦只需要做一次。介面上的「瀏覽器」預設就是 Firefox；
想改用 Chrome 系再加一行 `uv run playwright install chromium`。

**漏掉這步會怎樣：** 介面可以正常打開，但一按「▶ 開始抓取」就失敗，錯誤訊息裡會有
`Executable doesn't exist` 或 `Please run … playwright install`。

> **如果出現 `Failed to spawn: playwright`**（通常是整個資料夾被搬過電腦、舊的
> `.venv` 還留著），改用 `uv run python -m playwright install firefox`，或先 `uv sync`
> 重建環境再試一次。

> Linux 若缺系統函式庫，改成 `uv run playwright install --with-deps firefox`。

### 步驟 5：確認安裝成功（30 秒）

```bash
uv run python -m analysis.cli --list
```

看到類似以下的內容就代表成功（商品與歷史抓取可能和範例不同）：

```
商品設定：
  instant_black_coffee   即溶黑咖啡  1盒=30條  參考價=189.0
  ranch_milk             牧場牛乳  1盒=25條  參考價=299.0
```

第一次執行會自動建立你的個人設定檔 `user/products.json`，這是正常的
（它是每台電腦自己的檔案，不在版控內，更新時不會被覆蓋）。

---

## 第一次開啟介面

**macOS：** 在 Finder 裡雙擊 `run_ui.command`。（第一次可能要多等 1～2 分鐘整理套件。）

macOS 常見的兩種攔阻：

| 狀況 | 處理方式 |
| --- | --- |
| 「無法打開，因為無法驗證開發者」／「來自未識別的開發者」 | 對 `run_ui.command` 按**右鍵 → 打開 → 打開**；或到 系統設定 → 隱私權與安全性 → 最下方按「仍要打開」 |
| 雙擊完全沒反應、或顯示 `permission denied` | 在終端機 `cd` 到專案資料夾後執行 `chmod +x run_ui.command update.command`，再雙擊 |

**Windows／Linux：** 在專案資料夾執行

```bash
uv run streamlit run app.py
```

**成功時的樣子：** 終端機會出現 `Local URL: http://localhost:8501`，瀏覽器自動打開，
標題是「☕ 價格監控」。沒自動打開就自己把那個網址貼到瀏覽器。

**怎麼關閉：** 關掉終端機視窗（或按 ⌃C）。介面關掉後 `localhost:8501` 就失效，
下次使用一樣雙擊 `run_ui.command`。

---

## 第一次使用：照順序做這 4 步

頁籤編號故意不是照順序按的——**要先設定②，才能抓①**。

### 第 1 步　②「商品與價格設定」——告訴程式要監控什麼

| 項目 | 內容 |
| --- | --- |
| 按什麼 | 確認商品名稱、關鍵字、`1 盒 = ? 條`、**官方參考價（每盒）**，然後按儲存 |
| 為什麼 | 所有折價 % 都是跟這個參考價比；留空就只能用市場中位數（報告會標示） |
| 花多久 | 約 1 分鐘。第一次用出廠設定就好，之後再微調 |

### 第 2 步　①「抓取資料」——真的去 Shopee 抓

1. 選「商品關鍵字」。
2. 「每個關鍵字抓幾筆」先填 **3～5**（每個商品會記住上次填的數字）。
3. 「瀏覽器」保持 `firefox`，**「背景執行」先不要勾**。
4. 按 **「▶ 開始抓取」**。

- **會看到：** 瀏覽器視窗自動彈出、下面 Log 一行一行跑、上方有進度條。
- **跳出驗證時：** 會響提示音，切到瀏覽器把驗證（拼圖／選圖／登入）做完，
  再回介面按「✅ 已完成驗證，繼續」。不處理就會一直卡在那裡。
- **多久：** 每個關鍵字 3～5 筆大約 1～3 分鐘。
- **想中途停：** 按「⛔ 中止這次抓取」，**已經抓到的商品都會留在檔案裡**。
- **結果在哪：** `scraped_data/<時間>_<關鍵字>_details.json`（另外有畫面截圖 `.png`；
  `scraped_data/runs.jsonl` 是每次抓取一行的紀錄索引，程式自己維護、不用手動編輯）。

> 第一次抓取建議**不要**開「背景執行」——沒有瀏覽器視窗就無法手動完成驗證。
> 等熟悉了再開，就可以去做別的事。

### 第 3 步　③「資料整理」——把抓回來的資料變成人看得懂的報價

- **按什麼：** 選一筆抓取結果 → 按 **「🧹 開始整理」**。
- **會看到五個數字：** 報價筆數、賣家、目標商品、已排除、包裝待確認；
  下面是可以下載的報價表（`⬇ 下載這份報價 CSV`）。
- **三份清單怎麼看：**

| 清單 | 意思 |
| --- | --- |
| 包裝待確認（逐筆報價） | 看不出這個規格是幾條／幾盒，先不列入盒價比較 |
| 賣家待確認（逐家賣家） | 折扣看起來很便宜，但被保守規則擋下（同類賣家太少、便宜主要來自贈品、包裝信心不足…），交給你判斷 |
| 已排除（收合在最下面） | 別的品牌、別的商品線、非標準包裝 |

兩個「待確認」單位不同、數字不必相等：③ 的是「**筆**」，④ 的是「**家**」。

### 第 4 步　④「盒數階梯與折價」——決定要不要買

- **按什麼：** 直接看（這一頁沿用③剛整理好的結果；沒整理過會提示你先去③）。
- **會看到：** 🔴 警示／🟠 觀察／🟣 賣家待確認 三個數字、一張表格、一張長條圖。
- **表格：** 每家賣家在 1／2／3／4／5 盒以上時的「每盒價」。**價格本身就是連結，
  點下去直接開那個賣場。** 空白代表該賣家沒有這個數量（或最低購買量高於此盒數），
  不代表買不到。
- **可以下載：**

| 按鈕 | 內容 |
| --- | --- |
| ⬇ 下載盒數階梯 CSV | 整張階梯表（Excel 可開） |
| ⬇ 下載折價名單 CSV | 只列達到警示／觀察門檻的賣家 |
| ⬇ 下載 HTML 報告 | 含說明的完整報告，可以直接寄給別人 |
| 📁 輸出所有檔案到資料夾 | 全部寫到 `analysis_out/<時間>_<商品>/` |

### 四個頁籤總覽（熟悉後可以只看這張表）

| 頁籤 | 做什麼 |
| --- | --- |
| ① 抓取資料 | 啟動／停止抓取、即時進度、CAPTCHA 繼續、最近一次結果；每個商品的「每個關鍵字抓幾筆」會自動記住 |
| ② 商品與價格設定 | 編輯 `user/products.json`（關鍵字、包裝、參考價、排除詞）、新增／刪除商品與分析門檻、把抓取結果對應到商品 |
| ③ 資料整理 | 載入某次抓取、看清理後的報價與贈品、包裝待確認／賣家待確認／已排除清單（連結欄可點「前往」） |
| ④ 盒數階梯與折價 | 警示／觀察／賣家待確認統計、每盒價格階梯（價格即連結）、贈品、長條圖、CSV／HTML 匯出 |

抓取資料夾出現新的 `*_details.json` 時，頁面會在 3 秒內自動重新整理；
沒更新的話按側欄「🔄 重新掃描資料夾」。

---

## 之後每次使用（三步循環）

| 步驟 | 頁籤 | 做什麼 |
| --- | --- | --- |
| 1 | ① 抓取資料 | 選關鍵字、填筆數、按「▶ 開始抓取」（有驗證就完成後按「✅ 已完成驗證，繼續」） |
| 2 | ③ 資料整理 | 選最新那筆結果，按「🧹 開始整理」 |
| 3 | ④ 盒數階梯與折價 | 看階梯、點價格開賣場、下載 CSV／HTML |

檔案放哪裡：

| 東西 | 位置 | 更新時會不會被覆蓋 |
| --- | --- | --- |
| 你的設定（商品、參考價、門檻） | `user/products.json` | **不會**（不在版控內） |
| 抓取結果、截圖 | `scraped_data/` | **不會** |
| 匯出的報告 | `analysis_out/`（或瀏覽器下載資料夾） | **不會** |
| 登入 cookie | `shopee_cookies.json` | 不會，只存在你這台電腦 |
| 錯誤紀錄 | `error.log` | 可以隨時刪掉 |

**抓多少才安全？** 每個關鍵字 3～10 筆，一天不要重複抓好幾次。
抓太頻繁會被 Shopee 要求驗證甚至暫時封鎖；筆數越少越安全。

---

## 更新到最新版

### macOS：雙擊 `update.command`（最簡單）

它只做兩件事：拉最新程式碼（`git pull --ff-only`）＋ 同步套件（`uv sync`）。
跑完用 `run_ui.command` 重新開啟介面就好。

- **你的設定與抓取結果都不會被動到**：設定存在 `user/products.json`，是每台電腦自己的檔案、
  不進版控，所以**不需要** `git stash`。
- 若程式有新增商品預設值，介面載入時會自動升級你的設定檔，不會蓋掉你改過的商品。

### 終端機版（Windows／Linux 用這個）

```bash
cd shopee-scraper
git pull --ff-only && uv sync
```

### 更新後可能還要補的事

- 按「▶ 開始抓取」若出現 `Executable doesn't exist`：重跑一次
  `uv run playwright install firefox`（Playwright 升版時瀏覽器要重裝）。
- 更新後介面打不開：在專案資料夾執行 `uv sync`；仍失敗就把 `error.log` 最後 30 行寄給作者。

### 如果你是「Download ZIP」安裝的人

1. 重新下載 ZIP，解壓到**新的資料夾**。
2. 把舊資料夾的 `user/` 與 `scraped_data/`（想保留舊報告再加上 `analysis_out/`）複製到新資料夾。
3. 在新資料夾雙擊 `run_ui.command`。

### 更新失敗怎麼辦

| 你看到 | 意思 | 怎麼做 |
| --- | --- | --- |
| `更新失敗：請確認工作區沒有未提交的程式碼修改` | 受版控的程式檔案被改過（可能是你自己改的） | 先 `git status` 看改了什麼；不是自己改的就問作者。確定要丟棄改動：`git checkout -- .` |
| `command not found: uv` | `uv` 沒裝好，或裝完沒重開終端機 | 重做安裝步驟 1，然後**開一個新視窗** |
| `uv sync` 卡住或失敗 | 網路／公司防火牆 | 換網路重試，或先只更新程式碼 `git pull --ff-only` |
| 更新後抓取立刻失敗 | 少了瀏覽器 | `uv run playwright install firefox` |
| `Failed to spawn: playwright` | 舊的 `.venv` 壞了（例如整個資料夾被搬過電腦） | `uv run python -m playwright install firefox`；或先 `uv sync` 重建環境 |

---

## 卡住了怎麼辦（常見問題，白話版）

**雙擊 `run_ui.command` 沒反應、或視窗一閃就消失？**
改用終端機執行，才看得到真正的錯誤訊息：

```bash
cd /你的路徑/shopee-scraper
./run_ui.command
```

若顯示 `permission denied`，先 `chmod +x run_ui.command`；若是 macOS 安全性攔阻，
見上面「第一次開啟介面」的處理表。

**終端機說 `command not found: uv`？**
`uv` 沒裝好，或裝完沒開新視窗。重做安裝步驟 1，然後關掉終端機、再開一個新的。

**瀏覽器沒有自動打開？**
自己開瀏覽器貼上 `http://localhost:8501`（終端機裡 `Local URL:` 後面就是實際網址）。

**網頁打不開或一片空白？**
介面程式已經被關掉了（例如闔上筆電）。回專案資料夾重新雙擊 `run_ui.command`。

**一按「▶ 開始抓取」就失敗？**
看訊息是不是 `Executable doesn't exist`／`playwright install`——那就是漏了安裝步驟 4。

**一直跳出驗證（CAPTCHA）？**
先用 3～5 筆、關掉「背景執行」，在瀏覽器完成驗證後按「✅ 已完成驗證，繼續」。
隔一段時間再抓；抓太頻繁一定被擋。

**勾了「背景執行」之後就卡住不動？**
背景模式沒有視窗可以完成驗證。取消勾選，重新抓一次。

**抓完了，③「資料整理」卻找不到那筆結果？**
按側欄「🔄 重新掃描資料夾」；並確認側欄「抓取結果資料夾」是 `scraped_data`。

**③ 說「沒有符合目標商品」？**
到②檢查關鍵字、品牌詞、目標商品詞、排除詞是否漏了這個商品；
或把該次抓取在②的「抓取結果對應」指定給正確商品。

**參考價顯示「市場中位數」？**
該商品沒有填官方價。到②填入官方每盒價，就會改用官方價當基準。

**為什麼某個很便宜的賣家沒出現在階梯裡？**
可能是非標準包裝（例如 20 條、15 條杯裝）、命中排除詞，或包裝判定信心太低。
③ 的「包裝待確認」「已排除」清單會寫原因，並附原始賣場連結。

**Excel 打開 CSV 是亂碼？**
檔案是 UTF-8 BOM，Excel 通常可以直接開；若不行，用「資料 → 從文字檔」並選 UTF-8。

**我的資料會被傳出去嗎？**
不會。設定、抓取結果、登入 cookie 都只留在你這台電腦。
唯一例外：你自己在側欄勾選「使用 DeepSeek 校正低信心資料」並填入 API key 時，
少數低信心品項的商品文字會送到 DeepSeek。

**硬碟越來越滿？**
`scraped_data/` 裡的 `.png` 截圖與舊的 `.json` 可以定期刪（分析只讀 `*_details.json`，
刪舊的不影響設定）。`error.log` 也可以直接刪。

**想換一台電腦用？**
把整個 `shopee-scraper` 資料夾複製過去就好（設定裡的路徑都是相對的；`.venv/` 不用複製）。
新電腦仍要重做安裝步驟 1、3、4（`uv`、`uv sync`、`playwright install`）。

**想回到出廠設定？**
先備份 `user/products.json`，再把它刪掉，重開介面就會重新複製一份預設值。

---

# 第二部分：進階參考

## 技術組成（Tech Stack）

* **Backend:** Python, playwright, playwright_stealth
* **Analysis / UI:** Streamlit, pandas（分析核心為標準函式庫）
* **Tooling:** `uv`；CI 在 `.github/workflows/ci.yml`（跑全部單元測試＋檢查使用者狀態沒被 commit）

---

## 商品與價格設定（`user/products.json`）

設定分成兩個檔案，原則是「**受版控的＝出貨內容；被忽略的＝介面寫入的**」：

| 檔案 | 版控 | 用途 |
| --- | --- | --- |
| `products.json` | ✅ 有 | 出貨預設值（範本），程式只讀不寫 |
| `user/products.json` | ❌ 忽略 | 你在②頁改的設定，第一次啟動時自動從 `products.json` 複製一份 |

- 開介面或跑 CLI 時，找不到 `user/products.json` 就自動複製範本，之後只認這一份，
  所以 `git pull` 不會跟你動過的設定打架，也不用 `git stash`。
- 每次存檔都會寫回 `user/products.json`（②頁上方會顯示實際路徑）。
- 想回到出廠設定：把 `user/products.json` 刪掉再重開介面即可（原設定建議先備份）。
- 想出貨新的預設值給大家：改 `products.json` 並 commit；若同時升
  `schema_version`，使用者端載入舊檔時會自動升級並寫回（升級邏輯在
  `analysis/registry.py` 的 `migrate()`），不會覆蓋掉他們的設定。
- 要指向別的設定檔：設定環境變數 `REGISTRY=/path/to/products.json`
  或 CLI 的 `--registry`。

所有「這個商品長怎樣、多少錢算便宜」的設定都在這裡，存檔只會寫 `user/products.json`。
新增商品線或換包裝不需要改程式。

要移除一個商品線時，在②最下方「刪除商品」勾選該商品的「確認刪除」再按「🗑 刪除」：

- 只會移除 `user/products.json` 裡的這筆設定，已抓取的 `*_details.json` 與 `analysis_out/`
  輸出檔都保留，之後想救回設定只要重新新增即可。
- 對應到該商品的抓取結果會變成「未對應」，可在同頁「抓取結果對應」重新指定給其他商品。
- 至少會保留一個商品，最後一個無法刪除。

```json
{
  "id": "instant_black_coffee",
  "label": "即溶黑咖啡",
  "unit_name": "條",
  "units_per_box": 30,
  "reference_price_twd": 189,
  "reference_price_unit": "box",
  "keywords": ["即溶黑咖啡"],
  "max_results": 5,
  "brand_tokens": [],
  "target_tokens": ["即溶咖啡", "即溶黑咖啡", "黑咖啡"],
  "exclude_tokens": [],
  "require_standard_pack": true
}
```

| 欄位 | 說明 |
| --- | --- |
| `unit_name` / `units_per_box` | 一盒有幾個單位。`30`＋`條` 或 `15`＋`瓶` 都可以，分析會自動換算成每盒價。 |
| `reference_price_twd` | **官方每盒價**，折價比較的基準；留 `null` 時改用市場單盒中位數並標示。 |
| `keywords` | 抓取用的關鍵字；舊的抓取結果若對不上，可在②用「抓取結果對應」指定。 |
| `max_results` | 每個關鍵字抓幾筆（預設 **5**，上限 60）。在①改完會自動存回這裡，②只顯示目前值。 |
| `brand_tokens` | 必須出現的品牌詞；沒有就排除（例如古坑典藏）。 |
| `target_tokens` | 目標商品詞；沒有就排除（例如其他飲品線）。 |
| `exclude_tokens` | 明確排除的其他產品線／包裝（例如玻璃瓶、咖啡牛乳）。 |
| `require_standard_pack` | `true` 時，杯裝或條數不符標準盒（例 `20條(包)`、`15條/貓咪杯`）直接列為**已排除**並註明原因；`false` 時仍列為目標商品，只在包裝待確認清單提醒。規格完全抓不到的賣場一律留在包裝待確認，不會被自動排除。 |

全域設定在同檔案的 `settings`：

* `alert_discount_pct`：警示門檻，預設 **8**（低於參考價 8%）。
* `watch_discount_pct`：觀察門檻，預設 **4**。
* `min_comparables`：至少幾家同類報價才發警示，預設 3。
* `gift_policy`：`count_same_product`（同商品贈品計入單價）或 `ignore`。
  贈品本身由內建規則辨識（`贈`／`送`／`加贈`／`附贈`、贈品可選、有效期限…），
  `products.json` 不需要、也不再接受 `gift_tokens`；舊檔若還留著這個欄位會被忽略，存檔後自動消失。
* `llm`：DeepSeek 模型、每次最多呼叫次數、快取位置。

---

## 價格怎麼算

### 1. 先清理再比價

每個規格選項都會被拆成「盒數 × 每盒數量」：

| 原文 | 判定 |
| --- | --- |
| `2gX30條/盒`、`盒裝30入`、`30入/盒` | 1 盒 30 條 |
| `3入組(送牛奶瓶)`、`4入組(送胡椒、鹽罐一組)` | 3／4 盒（共 90／120 條）；贈品另列為「牛奶瓶」／「胡椒、鹽罐一組」 |
| `4盒價(贈送即溶黑咖啡3條)` | 4 盒 120 條，另贈 3 條（同商品，計入單價） |
| `(6盒/共180條 贈鑰匙圈2條)` | 6 盒 180 條；鑰匙圈不是同商品，不計入 |
| `(2盒入) 下單3盒送鑰匙圈1條` | 2 盒 60 條；「下單3盒」是贈品活動，不是盒數 |
| `2gX30入限購2盒出貨` | 1 盒 30 條；「限購2盒」是購買上限，不是包裝盒數 |
| `盒裝30入 數量下單兩盒以上才有優惠` | 1 盒 30 條，最低下單 2 盒（僅備註） |
| `此商品最低購買數量為 2 件 (不同規格可以任意搭配)` | 1 盒 30 條，**最低下單 2 盒**；`2盒入` 的規格則要 4 盒 |
| `2盒 (多盒以上 優惠下單區) $169` | **每盒 169**，2 盒以上適用（不是 2 盒共 169） |
| `一盒30條+馬克杯` | 1 盒 30 條，含杯具，單價含贈品 |
| `20條(包)`、`15條/貓咪杯` | 非標準包裝，**不列入盒價比較** |
| `古坑典藏`、`咖啡牛乳玻璃瓶` | 排除詞命中，不列入 |

③ 報價表與 ④ 階梯表都有**贈品**欄：規格上的贈品（例 `3入組(送牛奶瓶)`）優先，
規格沒寫時才回退到標題的贈品活動；`無贈品／不附贈品` 會蓋掉標題的贈品。
贈品只影響顯示與同商品贈品的單價計算，不會被當成盒數。

禮盒、杯具、體驗組、其他品牌、其他飲品線都會被排除或標成包裝待確認，
不會因為「看起來很便宜」就發出警示。

### 2. 盒數階梯

同一賣家的多個賣場會合成 1／2／3／4／5+ 盒的階梯：

* 賣家標「2 盒以上優惠」時，3～5 盒會**沿用**同一個每盒價（報告標記 `carried`）。
* 商品頁顯示「此商品最低購買數量為 2 件」（`.kRkzkJ`）時，比下限低的盒數欄位留空：
  該價位從 2 盒起算，`2盒入` 的規格則是 4 盒，`reasons` 會註明是為了達到最低購買量。
* 「4 盒價 $659」只套用在 4 盒，不會外推到 5 盒。
* 同一盒數若有多個賣場，取最便宜的；`offers.csv` 會保留所有原始報價。
* 表格同時提供每盒價與每條（每單位）價，送禮或團購都好比較。

### 3. 警示分級

以官方價為基準（`discount = 每盒價 / 參考價 - 1`）：

| 等級 | 條件 |
| --- | --- |
| 🔴 警示 | ≤ −8%（可在②調整） |
| 🟠 觀察 | −8% ~ −4% |
| 🔵 資訊 | −4% ~ 0% |
| 🟢 正常 | ≥ 0% |
| 🟣 待確認 | 賣家層：命中任何保守規則，先交人工判斷 |

會把警示降為「賣家待確認」的情況：包裝判定信心 < 0.8、同類報價不足 3 家、
折扣主要來自贈品、價格低於參考價 50%、或價格明顯低於同類（穩健 z < −2.5）。

**庫存、效期、已售數量不影響分級。** 這三個數字都是賣家自己填的（庫存常每日重置、
`sold` 是商品層而非規格層、效期多半只寫在內文），用來壓掉一個真實的折價只會讓
名單失真；它們仍會出現在 CSV／報告中，作為下單前的參考。

---

## DeepSeek（選填）

規則優先；只有「低信心」的品項（包裝不確定、贈品／活動文字很多、找不到數量）
才會送 AI 校正。

1. 取得 DeepSeek API key：<https://platform.deepseek.com/>
2. 在專案根目錄建立 `.env`：
   ```bash
   DEEPSEEK_API_KEY=sk-...
   ```
3. 介面側邊欄勾選「使用 DeepSeek 校正低信心資料」，或 CLI 加 `--llm`。

安全機制：

* 每次最多呼叫次數（預設 12 次），超過就停止，不會失控。
* 每筆結果以 sha256 快取在 `scraped_data/llm_cache.jsonl`，重跑不會再花錢。
* 回應必須符合 JSON schema，且 `evidence` 必須是商品原文片段，否則不採用。
* AI 與規則不一致時**不會覆蓋**規則，只把該筆放進「包裝待確認」。
* 沒有 key 時完全以規則模式執行，功能不受影響。

---

## 測試

```bash
uv run python -m unittest discover -s tests -t . -v
```

（和 CI 用的指令相同；目前 142 個測試。）

測試涵蓋：文字正規化、贈品／效期／最低下單、最低購買量提示（`.kRkzkJ`）、
包裝與價格基準、真實 30 筆資料的階梯（《978 販賣機》4 盒 = NT$164.75／盒 = −12.8%）、
保守規則，以及 DeepSeek 的驗證與快取。

---

## 指令列（不想開介面時）

```bash
uv run python -m analysis.cli --list                                    # 列出商品與可用抓取結果
uv run python -m analysis.cli --latest --product instant_black_coffee
uv run python -m analysis.cli --run 20261123_2152 --llm                # 指定某次抓取，啟用 DeepSeek
```

其他參數：`--data-dir`（抓取結果資料夾）、`--out`（輸出資料夾）、`--registry`（設定檔路徑）。

輸出會寫到 `analysis_out/<run_id>_<product>/`：`offers.csv`、`bundle_ladder.csv`、
`watchlist.csv`、`review.csv`、`summary.json`、`report.html`（Excel 可直接開 CSV；
`offers.csv`／`bundle_ladder.csv`／`watchlist.csv`／`review.csv` 都含 `gift` 贈品欄）。

---

## 專案結構

```
app.py                  Streamlit 介面（四個頁籤）
ui/jobs.py              背景抓取工作、CAPTCHA 暫停／繼續
shopee_scraper.py       Playwright 抓取器（可注入設定與事件）
scrape_runner.py        多關鍵字流程、runs.jsonl、原子寫回結果檔
settings.py             瀏覽器／等待時間等抓取設定
paths.py                專案根目錄錨點（資料夾路徑的基準）
products.json           出貨預設的商品、包裝、參考價、門檻（版控、只讀）
user/products.json      同上，但每台電腦一份（忽略；第一次啟動自動複製範本）
run_ui.command          雙擊開啟介面
update.command          雙擊更新（git pull --ff-only + uv sync）
.github/workflows/ci.yml  CI：跑測試、檢查使用者狀態檔沒被 commit
analysis/
  normalize.py          文字與數字正規化
  name_fields.py        贈品／效期／最低下單／最低購買量提示
  pack.py               盒數與每盒數量、價格基準
  classify.py           品牌／商品詞／排除詞
  loader.py             讀取 run、攤平規格、去重
  pricing.py            盒數階梯、參考價、警示與保守規則
  registry.py           商品註冊表（範本／使用者檔、schema 升級）
  llm.py                DeepSeek 校正（快取、驗證、預算）
  report.py             CSV／HTML 報告
  pipeline.py           一次分析流程
  cli.py                指令列入口
tests/                  單元測試與真實資料 fixture
```

`user/products.json` 只存相對路徑（`scraped_data`、`analysis_out`），這樣整包資料夾搬到
別台機器仍可直接用。實際讀寫時由 `paths.py` 的 `resolve()` 以「專案根目錄」為基準
轉成絕對路徑，所以不論從哪個目錄啟動（例如 `uv run streamlit run /路徑/app.py`、
或在他處執行 `python -m analysis.cli`）都會指向同一份資料。程式碼裡沒有寫死的
絕對路徑。

每抓到一筆商品，`scrape_runner.write_details()` 就立刻把整份結果以「暫存檔 +
原子置換」寫回 `*_details.json`。所以按下停止、CAPTCHA 時選離開、瀏覽器當掉、
Ctrl-C 或行程被砍，已經抓到的商品都還留在檔案裡，而且檔案永遠是完整可讀的
JSON（不會出現寫一半的內容）。分析端只讀 `*_details.json`。

舊版同時產生的 `*_details.jsonl` 已經移除（改由每筆商品原子重寫同一份 `.json`）。
舊資料夾裡若還留著 `.jsonl`，`analysis/loader.py` 的 `load_records()` 仍讀得懂，
但介面的抓取結果清單只掃描 `*_details.json`。`scraped_data/runs.jsonl` 則是每次抓取
一行的索引（run_id、關鍵字、檔案、筆數、結束時間、是否中途停止），由程式自己維護。

每個規格組合的葉節點會多一個 `min_purchase` 欄位，內容是商品頁 `.kRkzkJ` 的
「此商品最低購買數量為 2 件 (不同規格可以任意搭配)…」原文。這是 Shopee 的雜湊
class，改版後抓不到就只是沒有這個欄位，分析端一律視為「沒有最低購買限制」，
不會報錯，舊的 `*_details.json` 也照樣可讀。

---

## 抓取器設定

`settings.py` 只放固定的抓取環境設定（`home_url`、`locale`、`timezone_id`、
等待秒數、封鎖關鍵字、預設 timeout）。

每次抓取的筆數、瀏覽器引擎與 headless 屬於單次執行參數，由介面傳給
`ShopeeScraper(max_results=..., engine=..., headless=...)`，不會改到檔案。
CLI 仍可直接執行（預設 30 筆、firefox、顯示視窗）：

```bash
uv run shopee_scraper.py
```
