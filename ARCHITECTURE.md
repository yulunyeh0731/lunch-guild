# 午餐選困互助會 — 架構說明

給「接手的人／新的 Claude 對話」看的地圖。改了什麼、為什麼這樣改，看 `CHANGELOG.md`；這份講東西放在哪、怎麼串起來。

## 一句話

三人辦公室午餐分帳 PWA，包成像素風 RPG：抽一家店當「敵人」、三人打倒它＝決定吃這家，記帳、清算都在同一個 app。

- 前端：單一檔案 `index.html`（GitHub Pages：https://yulunyeh0731.github.io/lunch-guild/），可加到 iPhone 主畫面。
- 後端：Google Apps Script 專案「午餐選困」＋一份 Google Sheet。
- 成員：Yulun（獵人・弓）、Eric（戰士・盾＋劍）、Karen（先知・法杖）。手機：兩支 iPhone 16 Pro Max（440×956）、一支 iPhone Pro（402×874）。

## 檔案地圖

```
index.html                 ← 產生出來的成品，不要手改（由 src/build_index.py 產生）
index-v1.3-backview.html   ← build 的固定輸入（v1.3 背面版原始 app）
index-v1.2-classic.html    ← 舊版留存
sw.js                      ← Service Worker，CACHE 名稱每次發版都要升（例：lunch-guild-v2.2.7）
Code.gs                    ← 後端原始碼（repo 版的通關密語是佔位字串）
icon-192.png / icon-512.png← PWA 圖示（manifest 用絕對網址指向這兩張）
CHANGELOG.md               ← 每一版改了什麼、為什麼、試過哪些不行
src/                       ← 所有像素素材與 build 模組（見下）
```

## Build 流程

`index.html` 是把 `index-v1.3-backview.html` 依序丟進一串 Python 模組，每個模組做字串替換（多半先 `assert old in h` 再 replace，原始碼變了會直接報錯）：

```
battle34.integrate → app34 → pocket34 → fix20 → appicon → join20 → layout203 → uiapply
→ food22 → ui22 → ui221 → fx222('mosaic') → idle22 → atk22 → flee22
```

| 模組 | 版本 | 做什麼 |
|---|---|---|
| `battle34.py` | v1.4 | 斜角戰鬥：角色 sprite（SPR/SPAL）、背景、站位、攻擊動畫、魔法陣 |
| `app34.py` | v1.5~ | app 邏輯修正 |
| `pocket34.py` | v2.0 | 口袋名單整理頁（搜尋、篩選、休息中 off、合併改名） |
| `fix20.py` | v2.0 | 各種邏輯修正（防連點、平均、同步重試、匯出去掉密語…） |
| `appicon.py` | v2.0 | App 圖示、名稱「午餐選困互助會」 |
| `join20.py` | v2.0.3 | 網址內建，加入只要打通關密語 |
| `layout203.py` | v2.0.4 | 遭遇頁塞進一個螢幕（fitStage）、金框修正 |
| `uiapply.py` | v2.1 | 選單／職業圖示、頭像；`_grab`/`_put` 讀寫 index 裡的 JSON 常數 |
| `food22.py` | v2.2 | 24 個食物圖示換成 32×32（讀 `food32.json`）、熱炒→甜點、GUESS 關鍵字 |
| `ui22.py` | v2.2.1 | 標題小圖示（scroll/book/bowl/cal）、月曆爆版修正 |
| `ui221.py` | v2.2.2~3 | 付款箭頭、長條圖、齒輪、月曆箭頭；`_fix_frames()` 把壞掉的金框圖全換掉 |
| `fx222.py` | v2.2.4 | 進戰鬥轉場（spiral/mosaic/swirl 三種都在，現在用 mosaic） |
| `idle22.py` | v2.2.5 | 待機動畫：膝蓋下沉呼吸＋小動作（劍反光、寶珠發光、調整持弓） |
| `atk22.py` | v2.2.6 | 攻擊特效引擎 #pfx：刀光、火花、光柱、敵人碎掉、勝利姿勢、傷害數字 |
| `flee22.py` | v2.2.7 | 逃跑＝今天不要這家、正面跑走動畫、省電 |

`build_index.py` 同時產生 `src/index-test.html`（假資料＋假 fetch，不進 repo），測試和截圖都用它。

## 改東西的標準流程

```bash
git clone https://github.com/yulunyeh0731/lunch-guild.git && cd lunch-guild
pip install pillow numpy playwright --break-system-packages && playwright install chromium
# 改 src/ 裡的模組或素材
python3 src/build_index.py      # 產生 index.html ＋ src/index-test.html
python3 src/test15.py           # 15 項都要 PASS
# 更新 CHANGELOG.md、sw.js 的 CACHE 版號
git commit ... && git push       # GitHub Pages 自動部署，用 gh api repos/yulunyeh0731/lunch-guild/actions/runs 確認
```

新增一個 build 模組：寫 `src/xxx.py` 的 `apply(h)`，在 `build_index.py` 的 import 和串接鏈最後各加一行。

## 前端重點

- 狀態 `S`（members / shops / entries / periods / cfg）存在 localStorage，背景跟後端同步（30 秒重試）。
- 畫面：`go('party'|'enc'|'log'|'settle'|'stat')` 切頁，`render()` 重畫。
- 遭遇頁：`roll()` 抽店（`pickShop` 會排除冷卻中、休息中、今天逃過的店）→ `encFx` 馬賽克轉場 → `btnOk` 就這家（攻擊流程 `attackOne` → `showVictory`）／`btnNo` 逃跑（`runAway`）。
- 像素圖常數都是 JSON 嵌在 index 裡：`FOOD`/`FPAL`（食物 32×32）、`SPR`/`SPAL`（角色）、`ICON`/`UGOLD`（UI 小圖示）、`GEAR`/`GPAL`、`PORTRAITS`。用 `uiapply._grab(h, 名稱)` 讀、`_put` 寫回。
- SPR 的 key：`{who}_1/_2`（攻擊用）、`{who}_i{身體格}{小動作格}`（待機）、`{who}_win`（勝利）、`{who}_fs/_fr1/_fr2`（正面站姿／跑步）。
- 特效都畫在舞台上的低解析度畫布：`#bfx`（轉場，1 格 4px）、`#pfx`（攻擊特效，1 格 3px、20fps）。

## 像素素材（src/）

全部用程式畫，沒有手繪圖檔。改素材＝改 Python → 重 build。

- `chars34.py`：角色（64×80，顯示 2 倍）。`Sprite` 類別（`poly / ell / cap / mask / render / outline / px`），材質色盤 `R`，`C.SELOUT` 選擇性外框。姿勢是「點」：`ERIC_POSE`、`YULUN_POSE`、`KAREN_POSE`，改點就能重畫新姿勢（勝利姿勢、調整持弓都是這樣做的）。
- `front22.py`：三人的正面斜角圖（面向左下）。臉用 `face34()`（照頭像畫法），細節用 `back_like()`（照背面手法）。
- `foodhd.py`：24 個食物圖示（每個一個函式），`python3 src/foodhd.py` 產生 `foodhd_<key>.png`，再轉成 `food32.json`。
- `ui34.py`：16×16 UI 圖示（`icon_from` 自動光影＋外框）。`portfix.py` / `portoutfit.py`：頭像。`icon34.py`：App 圖示。`bg34.py`：戰鬥背景。

## 後端（Code.gs）

- 四張表：`members`、`shops`（含 off 休息中）、`entries`（a1/a2/a3 三人各自金額、periodId 關帳期）、`periods`（關帳紀錄、transfers 轉帳）。
- 同步規則：逐列 upsert，同 id 比 `updatedAt`，大的贏；刪除是打墓碑 `deleted=1`；`doPost` 收 text/plain JSON（避開 CORS 預檢）。
- 已關帳的紀錄不能被清掉 periodId（`undonePeriods_` 防呆，回傳 `blocked`）。
- 通關密語：真正的值只在 Apps Script 編輯器裡（`SECRET` 和 `EXTRA_SECRETS`），repo 的 Code.gs 永遠是佔位字串，不要把真值寫進 repo 或文件。
- 改後端：在 Apps Script 編輯器改 → 存檔 → 部署 → 管理部署作業 → 兩個部署都換到新版本。

## 美術方向

- 像素風，參考幻想水滸傳 2 的質感；不描別人的圖、不放品牌 logo。
- 外框用「選擇性外框」（鄰近顏色的深色調），不用純黑。
- 光從左上來。動畫一格一格跳（steps），不要平滑縮放。
- 任何畫面改動，先出圖或 GIF 給使用者確認，再改進 index。
