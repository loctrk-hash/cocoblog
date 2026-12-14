# CocoBook 部落格交接文件

> 最後更新：2026-12-14
> 這份文件給「新開的 session」或「未來的自己」看。讀完這份 + `docs/content-roadmap.md`，就能繼續寫文章與部署，不需要回頭翻舊對話。

---

## 0. 新 session 開場指令（直接複製貼上）

```text
請先讀 docs/handover.md 與 docs/content-roadmap.md，然後依照路線圖繼續寫下一篇尚未完成的文章。
寫完後在本機驗證、部署到 https://cocobook.cc/，最後 commit 並 push。
```

若只想寫特定主題，把最後一句換成「這次寫第 N 篇：<slug>」。

---

## 1. 專案概觀

| 項目 | 內容 |
|---|---|
| 網站 | <https://cocobook.cc/>（Hugo + PaperMod 靜態部落格） |
| 目的 | 累積原創內容，申請 Google AdSense 主網域審核 |
| 內容方向 | 記帳理財 + App 教學 |
| 分類（固定三個） | `記帳技巧`、`理財觀念`、`App 教學` |
| 語言 | 繁體中文（`zh-TW`），文章檔名與網址用英文 |
| 原始碼 | `https://github.com/loctrk-hash/cocoblog.git` |
| 本機目錄 | `/home/darius/vscode_prj/cocoblog` |
| 部署方式 | 本機 `hugo` 建置 → `rsync` 到 VPS（沒有 CI/CD） |
| VPS | `darius@139.162.119.111` |
| 網站根目錄 | `/var/www/cocobook/` |

### 架構

```text
本機 content/posts/<slug>.md
  │ hugo --minify
  ▼
public/posts/<slug>/index.html
  │ ./deploy.sh（rsync -az --delete）
  ▼
VPS /var/www/cocobook/
  │ Nginx 靜態服務
  ▼
https://cocobook.cc/
```

同一個 Nginx server block 另外保留了 LINE Bot 的 `/webhook` 與 `/static/*`（見第 6 節）。

---

## 2. 環境與路徑

| 項目 | 路徑 / 值 |
|---|---|
| Hugo | `~/.local/bin/hugo`，**v0.169.0 extended**（PaperMod 需要 ≥ 0.158） |
| 設定檔 | `hugo.toml` |
| 文章 | `content/posts/*.md` |
| 固定頁面 | `content/about.md`、`content/privacy.md`、`content/404.md` |
| 自訂 layout | `layouts/`（404、robots.txt） |
| 自訂 partial | `layouts/_partials/`（`ad-slot`、`extend_post_content`、`extend_head`、`404-content`） |
| 自訂 shortcode | `layouts/_shortcodes/`（`site-card`、`ad-slot`） |
| 樣式 | `assets/css/extended/custom.css`（PaperMod 自動合併，內含設計變數與廣告位樣式） |
| 靜態檔 | `static/`（原樣複製到網站根目錄，例如 favicon、`ads.txt`） |
| 主題 | `themes/PaperMod/`（git submodule） |
| 部署腳本 | `deploy.sh` |
| 建置輸出 | `public/`（已 gitignore，不要 commit） |

VPS 端：

| 項目 | 路徑 |
|---|---|
| 站台設定 | `/etc/nginx/sites-available/cocobook` |
| 設定備份 | `/home/darius/cocobook.conf.bak.20261112_132927` |
| 設定版本控管 | repo 內 `deploy/nginx/cocobook.conf`（與線上一致） |
| 網站根目錄 | `/var/www/cocobook/` |
| 憑證 | `/etc/letsencrypt/live/cocobook.cc/`（SAN 含 `www.cocobook.cc`，`certbot.timer` 自動續約） |

---

## 3. 目前狀態（2026-11-15）

### 已完成

- 網站上線：首頁、文章、分類、標籤、關於、隱私權政策、RSS、sitemap、robots。
- HTTPS 正常；Cloudflare 已開 HSTS（`max-age=15552000; includeSubDomains`）。
- `www.cocobook.cc` → `https://cocobook.cc` 301（保留路徑）。
- 自訂中文 404 頁，且已排除在 sitemap 之外。
- favicon 一組（ico / 16 / 32 / apple-touch / safari pinned tab）。
- PaperMod 視覺微整型（米白 + 墨綠）：自訂色票、中文系統字型、首頁 hero、卡片與文章排版。
- 首頁 hero 含兩個 CTA：「開始閱讀」→ `/posts/`、「相關網站」→ `/sites/`。
- 廣告版位程式已就位；2026-11-28 已送審 AdSense 並啟用 script（`params.ads.enabled = true`、`client = "ca-pub-5283128150767055"`），全站 `<head>` 輸出 `adsbygoogle.js`。同日已放置 `static/ads.txt`（`google.com, pub-5283128150767055, DIRECT, f08c47fec0942fa0`），線上回 200。廣告版位仍關閉（`articleBottomSlot = ""`），不輸出任何容器或空白區塊。
- Google Search Console：網域 TXT 驗證通過，sitemap 已提交。
- LINE Bot 的 `/webhook`、`/static/*` 保留未動。
- Nginx `sites-enabled` 已清掉重複的 `.bak`，`nginx -t` 無 warning。

### 目前內容

目前 **25 篇**文章（`financial-freedom-intro` 已於 2026-12-14 下架，不計入）：

- `content/posts/first-month-budgeting.md` — 記帳新手的第一個月：從零開始建立習慣
- `content/posts/three-budgeting-methods.md` — 三種記帳法比較：流水帳、分類預算、信封法
- `content/posts/cocobook-getting-started/index.md` — CocoBook 記帳功能總覽：第一次使用就上手（App 教學，含 6 張頁面截圖）
- `content/posts/record-management/index.md` — CocoBook 記帳記錄篇：新增、查詢、修改、刪除（App 教學，含 9 張頁面截圖）
- `content/posts/practice-data/index.md` — CocoBook 新手練習區：不用先輸入紀錄，也能先練手（App 教學，含 11 張頁面截圖）
- `content/posts/fixed-vs-variable-expenses.md` — 固定支出 vs 變動支出：先分清楚，預算才有意義（記帳技巧）
- `content/posts/monthly-budget-setup.md` — 每月預算怎麼設：從上個月的實際數字開始（記帳技巧）
- `content/posts/cash-card-e-payment-tracking.md` — 現金、信用卡、電子支付混用：記消費日，不要記扣款日（記帳技巧；通用觀念文，不提 App 支付方式功能、不連結 App 文章）
- `content/posts/10-day-trend-chart/index.md` — 10 天走勢圖怎麼看：抓出花費暴增的那幾天（App 教學，含 7 張示範資料截圖）
- `content/posts/history-trend-chart/index.md` — 歷史走勢圖怎麼看：用 12 個月找出花費暴增的月份（App 教學，含 4 張示範資料截圖）
- `content/posts/monthly-report/index.md` — 月報表解讀：三個數字決定下個月的調整（App 教學，含 3 張示範資料截圖）
- `content/posts/small-frequent-spending.md` — 小額高頻支出：月底變緊的真正原因（記帳技巧）
- `content/posts/record-search/index.md` — 查詢項目詳細介紹：從異常日找到原始紀錄（App 教學，含 12 張示範資料截圖）
- `content/posts/yearly-expense-review.md` — 年度記帳回顧：找出一年來的消費變化（記帳技巧）
- `content/posts/emergency-fund.md` — 緊急預備金要多少？用「月支出」而不是「月收入」算（理財觀念第 1 篇）
- `content/posts/keep-your-account/index.md` — 清空瀏覽器或換手機前要做的事：保存帳號或改用 LINE 登入（App 教學，含 9 張示範資料截圖）
- `content/posts/50-30-20-rule.md` — 50/30/20 法則適合誰？實際套用的三個調整（理財觀念第 2 篇）
- `content/posts/cash-flow-management.md` — 現金流管理：收入不固定的人怎麼安排（理財觀念第 3 篇）
- `content/posts/savings-rate.md` — 儲蓄率怎麼算？比存了多少錢更有用的指標（理財觀念第 4 篇）
- `content/posts/needs-vs-wants.md` — 需要與想要：不是禁止，而是排序（理財觀念第 5 篇）
- `content/posts/inflation-and-savings.md` — 通膨下只存現金會怎樣（理財觀念第 6 篇）
- `content/posts/budget-setup/index.md` — 怎麼用 CocoBook 設預算，並看出哪裡超支（App 教學，含 3 張示範資料截圖）
- `content/posts/small-income-investing-order.md` — 小資理財順序：先做什麼、後做什麼（理財觀念第 7 篇）
- `content/posts/financial-freedom-intro.md` — 財務自由不是終點，是一張「選擇權地圖」（財務自由系列導讀；**已下架**：`draft: true`，待系列補寫後再發布）
- `content/posts/group-trip-expense-case/index.md` — 臨時團遊怎麼記帳：10 人兩天一夜，34,140 元花在哪（記帳範例，含 10 張截圖）
- `content/posts/renovation-expense-case/index.md` — 裝修的一次性支出怎麼記：從專案預算到驗收尾款（記帳範例，含 6 張截圖）

### 規劃中（尚未建立草稿）

新增類別 **`記帳故事`**，目前只有大綱，**沒有建立任何檔案**：

- `content/posts/benefits-of-tracking.md` — 記帳的好處：從混亂到清晰，掌握生活的主導權（S1，改編舊 LINE DM 主題文）
- `content/posts/xiaoming-travel-fund.md` — 小明的旅行基金：把「想出國」變成每個月的進度（S2，故事一）
- `content/posts/first-year-journey.md` — 小明的第一年：從記帳新手到年度回顧（S3，故事二＋7 篇技巧整合）

這三篇等使用者通知才建立 `draft: true` 草稿，完成後仍不部署；等再次通知「慢慢發」才逐篇改 `draft: false`、部署、更新完成數與發布紀錄。

### 下一個主要目標

已累積 **25 篇**原創文章，超過原設定門檻；AdSense 於 2026-12-11 因 **low value content** 未通過，已先改寫 About 提升信任訊號。`financial-freedom-intro` 空殼導讀已於 2026-12-14 下架（`draft: true`），待財務自由系列補寫後再發布。下一步為加厚最短文章、必要時補新原創，待 2–4 週並確認收錄後再重新送審。

### 已知但不影響運作

- GSC 的 sitemap 仍顯示「無法擷取」（2026-12-10 提交、12-14 仍是此狀態，`類型＝未知`、`上次讀取時間` 空白、`探索到的網頁＝0`）。這代表 **Google 沒讀到內容**，不是格式錯誤：12-14 實測 sitemap 回 `200` + `text/xml`、無 `X-Robots-Tag`、XML 合法、48 個 URL 全部 `200`、`robots.txt` 也允許。判讀與處理流程見第 9.6 節。
- Cloudflare SSL 模式目前是「完整（Full）」，**不是**「完整（嚴格）」。不是 AdSense 必要條件，有看到「配置」按鈕再切即可。
- `content/404.md` 的 `url: "/404.html"` 是必要的；改掉會讓 404 頁變成 `/404/`。
- `content/404.md` 已設 `robotsNoIndex: true`，404 頁會輸出 `noindex, nofollow`（PaperMod 原生支援）。
- `layouts/404.html` 是早期留下的未使用檔案（實際生效的是 `layouts/_default/notfound.html`），留著無害，不要因此改動 404 設定。

---

## 4. 重要設定決策（不要隨便改）

| 設定 | 值 | 原因 |
|---|---|---|
| `permalinks.posts` | `/posts/:contentbasename/` | 檔名 = 網址。Hugo 0.169 的 `:slug` 對中文標題會產生中文網址，已避開 |
| `ShowReadingTime` | `false` | Hugo 用空白斷詞，中文閱讀時間會被低估成 1 分鐘 |
| `DateFormat` | `2006年1月2日` | 中文日期顯示 |
| `locale` | `zh-TW` | Hugo 0.169 起 `languageCode` 已 deprecated |
| `mainSections` | `["posts"]` | 首頁只列文章，不列 about/privacy |
| 404 | `content/404.md` + `layout: "notfound"` | `layout: "404"` 是保留字，會被忽略 |
| robots | `layouts/robots.txt` | 禁止 `/static/`、`/webhook`，並宣告 sitemap |
| 真實 IP | Nginx `set_real_ip_from`（Cloudflare 網段）+ `real_ip_header CF-Connecting-IP` | 沒這段時 access.log 只看得到 Cloudflare 邊緣 IP，無法分辨真 Googlebot（`66.249.x`）與偽造 UA 的掃描器 |
| 靜態快取 | Nginx `expires 30d` | CSS/JS/圖片；HTML 不快取，改版立即生效 |

其他既有設定：`ShowShareButtons = true`、`ShowBreadCrumbs = true`、`ShowPostNavLinks = true`、`ShowCodeCopyButtons = true`、`enableRobotsTXT = true`。

### 內容方向的特殊約定

- 記帳技巧 #5 `cash-card-e-payment-tracking` 已於 2026-11-19 發布為**通用記帳觀念文**。CocoBook 沒有區分現金／信用卡／電子支付，日後修改這篇時不得加入「App 有支付方式欄位」的描述，也不要在文中連結 App 教學文章。
- 只有 App 教學需要使用者提供素材與 review；記帳技巧與理財觀念可依路線圖直接撰寫發布。
- App 教學 #23 `10-day-trend-chart` 已於 2026-11-19 發布；原本以純文字提及尚未發布的〈查詢項目詳細介紹〉（slug `record-search`），刻意不加超連結以免 404。#25 已於 2026-11-21 發布，並已回頭把 #23 與 #24 `monthly-report` 的純文字改成真實連結 `/posts/record-search/`。
- App 教學 24a `history-trend-chart`〈歷史走勢圖怎麼看：用 12 個月找出花費暴增的月份〉已於 2026-11-19 發布，素材為 `/tmp/c/a1.png`～`a4.png`。「歷史月總表」（選單）、「歷史月彙總」（頁名）、「歷史月匯總走勢圖」（圖名）是同一功能；文章用語可寫「歷史走勢圖」，操作步驟要寫選單原名「歷史月總表」。已發布的〈新手練習區〉寫「歷史月彙總」、〈功能總覽〉寫「歷史月總表」，不回頭修改，只在新文說明三者同義。
- App 教學 #24 `monthly-report` 已於 2026-11-20 發布，素材是 `/tmp/c/b1.png`～`b3.png`。月報表是**當月整合數據**（總收支、類別占比、增加最多類別、小提醒），與 24a 的 12 個月長期走勢不同，不要混寫。發布時已回頭把 #23 與 24a 的「月報表」純文字改為真實連結 `/posts/monthly-report/`；#25 發布後也已把本文的「查詢項目詳細介紹」純文字改為 `/posts/record-search/`。
- App 教學 #25 `record-search` 已於 2026-11-21 發布，素材為 `/tmp/c6/1.png`～`12.png`。文中「顯示方式」實際標籤是**明細／彙總**，彙總子選項只有**日期彙總、類別彙總、日期分類彙總、分類日期彙總**；六種日期選法為本日、本周、本月、特訂日期、日期範圍、n 日內（天數 2～20）。60 筆上限與 CSV 下載不重複展開，導向〈記錄篇〉。
- 記帳技巧 #7 `yearly-expense-review` 已於 2026-11-22 發布。文中刻意不連結尚未發布的理財觀念文章（儲蓄率、現金流管理等）；只連到已發布的記帳技巧與 App 教學文章。年度比較須排除未滿月，年終／獎金／退稅標註為非每月常態。
- 理財觀念 #8 `emergency-fund` 已於 2026-11-23 發布，是該分類第 1 篇。文中以「最低生存支出」而非收入當分母；支出分三層，第二層打七折；不推薦特定商品或標的、不構成投資建議。只連到已發布的記帳技巧與 App 教學文章，尚未發布的理財文（現金流管理、儲蓄率等）不連結。
- 理財觀念 #9 `50-30-20-rule` 已於 2026-11-24 發布，是該分類第 2 篇。文中以實領收入當分母；勞健保多已從薪水扣除，**不要重複算進需求**（自僱者另計）；三種調整為先存後花、按實際結構設下一階段目標、只把法則套在可調整支出。不推薦特定標的、不當投資建議；尚未發布的理財文不連結，只連已發布文章。
- 理財觀念 #10 `cash-flow-management` 已於 2026-11-25 發布，是該分類第 3 篇。核心是用近 6～12 個月**最低月收入**當基準，不用平均收入；緩衝帳戶（預期中的不定期）與緊急預備金（意料之外）用途不同但都要保持流動性；大額支出除以 12 預留；以季為單位檢查。不推薦商品、不當投資建議；尚未發布的理財文不連結。
- 理財觀念 #11 `savings-rate` 已於 2026-11-26 發布，是該分類第 4 篇。公式（收入 − 支出）÷ 收入，分母用實領收入，與 50/30/20 同口徑；分子對照表：自己撥去投資算、投資獲利不算、勞退自提算、雇主提撥不算、房貸本金口徑選定後要固定。強調「投資是儲蓄的去向，不是額外一筆」。不推薦商品、不當投資建議；尚未發布的理財文不連結。
- 理財觀念 #12 `needs-vs-wants` 已於 2026-11-27 發布，是該分類第 5 篇，也是全站第 20 篇。主張「排序而非刪除」：用替代方案三問判斷、四層排序、給想要一個預算上限；避免「你又亂花」式道德綁架。尚未發布的理財文（通膨、理財順序）不連結。
- 理財觀念 #13 `inflation-and-savings` 已於 2026-11-28 發布，是該分類第 6 篇，也是全站第 21 篇。核心是名目金額 vs 實質購買力；一年試算 100,000×1.01÷1.02 ≈ 99,019（名目增 1,000、實質減約 981）；十年 2% 約漲 22%；利率低於通膨率即購買力縮水。現金三用途（生活週轉／緊急預備金／短期目標）仍要保留流動性，只有「超出的部分」才需考慮別的安排。不預測利率、不推薦商品或標的、不當投資建議；尚未發布的理財文（理財順序）不連結。
- 理財觀念 #14 `small-income-investing-order` 已於 2026-12-05 發布，是該分類第 7 篇（理財觀念全數完成），也是全站第 23 篇。主張「順序而非標的」：五階段記帳→預備金→基本保險→還高息債→投資，每階段附完成判斷；預備金先 1 個月再 3～6 個月；高息債以「還 15% 等於確定賺 15%」說明優先順序；投資只用短期不急用的錢、長期分散不槓桿。**不推薦任何商品、標的、保險或平台，不當投資建議**。只連已發布文章（first-month-budgeting、emergency-fund、cash-flow-management、savings-rate、inflation-and-savings）。
- AdSense 已於 2026-11-28 送審，Publisher ID 為 `ca-pub-5283128150767055`（後台「帳戶資訊」顯示為 `pub-5283128150767055`，差 `ca-` 前綴）。送審階段只載入 `adsbygoogle.js`（全站 `<head>`），**不輸出任何廣告版位**；`articleBottomSlot` 保持空白直到取得廣告單元 ID。`static/ads.txt` 已用標準格式放置（`google.com, pub-5283128150767055, DIRECT, f08c47fec0942fa0`；末段是 Google 官方固定值），線上回 200。後台「帳戶 → 設定」沒有「取得 ads.txt」選項是正常的，可直接用此標準內容。
- 2026-12-11 收到 AdSense 未通過通知，原因為 **low value content**。同日改寫 `content/about.md` 提升信任訊號：保留「為什麼建立這個網站」動機（工具太複雜／找不到合用記帳本→自建 CoCo 聰明記帳（網頁版）→開放使用→記錄使用方法與觀念），內容方向改為**三個核心主題**（記帳技巧／理財觀念／App 教學），新增「內容原則」（原創、不構成投資或保險個別建議、可更正）與「最後更新日期：2026-12-11」。**財務自由先從 About 拿掉**，等下一階段文章陸續發出後再加回；不預先寫「之後還會有其他文章」這類空泛預告。聯絡信箱統一為 `darius.fsk.fong@gmail.com`（與 privacy、sites 一致；草稿中的 `dinus.bk.long` 為誤植已排除）。
- 2026-12-11 改寫 `content/sites.md`（`/sites/`）：以第一人稱重寫、去掉草稿的 AI 生成痕跡（「一、二、三」列舉標題、優點／適合族群清單、空泛開場、行銷式「雙版本共通核心特色」），並加入三個定位「**自主開發、免費使用、可邊看邊做（照實際畫面）**」。**修正草稿錯誤的工具網址**：繁中版 `https://cocoweb.cocobook.cc/`、多語版 `https://cocowebml.cocobook.cc/`（草稿誤指向部落格 `cocobook.cc`）。「回報問題」按鈕改為 email（無法確認工具是否有此功能）。外部官方資源附連結：主計總處 `https://www.stat.gov.tw/`、金管會金融智慧網 `https://moneywise.fsc.gov.tw/`（皆已驗證 200）。
- 2026-12-11 更新首頁文案（`hugo.toml` 的 `homeInfoParams.Content` 與 `params.description`），把「**可實際記帳／用免費工具邊看文章邊做**」放進首頁，作為本站差異點。首頁三行：分享記帳技巧、理財觀念與可實際記帳；從第一筆紀錄開始，慢慢把每個月的錢看清楚；可使用免費工具，邊看文章邊試著自己做。meta description 同步改為「記帳技巧、理財觀念與可實際記帳；用免費工具邊看文章邊做。」
- 2026-12-11 完成「最短文章加厚」四篇（降低 AI 模板感、補具體試算與台灣情境、各加 2 個參考來源且盡量不重複）：
  - `first-month-budgeting`（2,002→2,659 字）：加飲料 55×22=1,210 與外送 80×8=640 的小額高頻試算、FAQ（漏記／現金／收入不固定）、連到 `savings-rate`、`cash-flow-management`；來源：主計總處、行政院消費者保護會。
  - `inflation-and-savings`（2,023→2,771 字）：加「體感通膨 vs 官方 CPI」、5/10/20 年購買力表（100→90.6／82.0／67.3）、機動與固定利率提醒；來源：主計總處、中央銀行。
  - `needs-vs-wants`（2,154→2,970 字）：加「需要不是 0 與 1」、「想要錢」實算（外送 640＋飲料 1,210≈1,850）、訂閱盤點三步；來源：金管會金融智慧網、行政院消費者保護會。
  - `cash-flow-management`（2,177→2,741 字）：加旺季分配順序（緩衝→預備金→其他）、接案／自營常漏的三筆成本（勞健保／勞退／所得稅）；來源：勞動部、財政部稅務入口網。
  - 參考來源連結全部已驗證 200；四篇皆已重新部署並線上確認 200。
- 2026-12-11 完成「非 App 教學類逐篇精修」（不加厚，只降 AI 模板感、補 1 句台灣情境、各加 2 個分散的參考來源；每篇改完由使用者 review 後才部署）：
  - `savings-rate`（2,304→2,609）：加 1,210＋640≈1,850 的儲蓄率試算（約 6 個百分點）；「今天就能做的一件事」→「先算一次，當作起點」；來源：主計總處、勞動部。
  - `50-30-20-rule`（2,580→2,795）：需求 67.5% 段補主計總處 CPI 對照句；「四個常見錯誤」→「幾個容易踩的坑」、「今天就能做的一件事」→「先從一項 5% 開始」；來源：主計總處、金管會金融智慧網。
  - `small-income-investing-order`（2,744→2,957）：第 2 階補「先確認公司依法投保勞保、提撥勞退」；「五個常見錯誤」→「幾種常見的跳步方式」、「今天就能做的一件事」→「把答案寫下來」；來源：金管會金融智慧網、勞動部。
  - `small-frequent-spending`（2,916→3,126）：免運門檻段補超商取貨付款情境；「五個常見錯誤」→「幾個容易被忽略的地方」、「今天就能做的一件事」→「先挑一筆算算看」；來源：主計總處、行政院消費者保護會。
  - `monthly-budget-setup`（3,017→3,278）：每週檢視段補信用卡結帳日／未出帳金額提醒；「五個常見錯誤」→「幾個常見的預算盲點」、「今天就能做的一件事」→「先把一個數字寫下來」；來源：主計總處、金管會金融智慧網。
  - `emergency-fund`（3,018→3,269）：第二步補失業給付有投保年資與核付時間、不能當即時現金流；「五個常見錯誤」→「幾個常見的誤解」、「今天就能做的一件事」→「先算出第一個目標」；來源：勞動部、金融消費評議中心。
  - `fixed-vs-variable-expenses`（3,176→3,425）：處理順序第 2 點補手機綁約 24/36 個月與違約金（半固定）；「五個常見的誤判」→「幾個常見的灰色地帶」、「今天就能做的一件事」→「先量一下地板有多高」；來源：主計總處、行政院消費者保護會。
  - `cash-card-e-payment-tracking`（3,267→3,510）：現金段補手機條碼載具可回頭查消費明細；「今天就能做的一件事」→「先從上週三筆開始」；來源：財政部稅務入口網、金融消費評議中心。
  - `yearly-expense-review`（3,400→3,678）：季節性段補台灣季節清單（過年、5 月報稅、夏季電費、年底聚餐）；「五個常見錯誤」→「幾個常見的回顧盲點」、「今天就能做的一件事」→「先做兩步就好」；來源：主計總處、財政部稅務入口網。
  - `three-budgeting-methods`（3,656→3,914）：信封法段補悠遊卡／一卡通自動加值與電子支付餘額的數位信封；「先講結論：方法要對應你的問題」→「三種方法，解決的是不同問題」、「今天就能做的一件事」→「先用總額試一個月」；來源：主計總處、金管會金融智慧網。
  - 上述 9 篇皆已部署、線上確認 200 與新段落／新來源出現，並逐篇 commit。`financial-freedom-intro` 已於 2026-12-14 決定下架（見下方 2026-12-14 紀錄）。
- 2026-12-11～12 完成「App 教學 9 篇文字補強」（不加厚、不加參考來源、不編造數字、推測語氣保守；每篇改完由使用者 review 後才部署）。目的是修正「太像產品說明書、圖片占比過高」的低價值內容風險，做法是**把圖表判讀過程寫成文字**，讓 Google 讀得到與圖片等量的資訊：
  - 通則：數據圖＝標題帶結論數字 → 圖前說明（這張圖回答什麼）→ 圖 → 圖後分析（發現／解讀）→ 行動；操作圖**不硬套**發現／解讀／行動，只補「這一步在確認什麼／例外狀況」。每篇新增一段「我的看法」與「什麼情況不適合」。移除「今天就能做的一件事」「步驟 N」「五個常見錯誤」等全站重複標題。
  - `monthly-report`（1,575→2,091）：9/10 月對照表、8,246−6,463=1,783 與 27.6% 驗算、平均每日 215→275 元、說明「增加最多」只列變動最大的幾類；收入 0 導致儲蓄率算不出來，只給公式不給假數字。
  - `practice-data`（2,067→2,708）：步驟改流程、圖 1 前先講「為何要先記加入前數字」、圖 4 後說明結餘 17,826 約為收入 73%「高得不現實、不要當目標」、三張圖表改成「練什麼判讀能力」。
  - `record-management`（2,199→3,148）：60 筆上限怎麼判斷被截斷、CSV 是快照不是備份、修改欄位影響表、勾選≠執行、200→300 的驗算。
  - `record-search`（2,093→3,431）：六種日期選法加「適合的問題」欄、圓餅與長條的差別、四種彙總合計都是 1,559 可當檢查點、飲食占 87%、最高最低差 1.6 倍。
  - `keep-your-account`（1,619→2,676）：補「沒有身分資料可核對，所以字串等於帳本鑰匙」、回復後如何驗證、三種「等於沒存」的存法、綁定 LINE 前要避開公司／學校帳號。
  - `cocobook-getting-started`（1,992→2,731）：解釋結餘 −200 只是「收入 0 − 支出 200」不是負債、填表順序（日期在上、金額在下）、分類少的好處、三種現階段不必做的事。
  - `10-day-trend-chart`（2,333→3,078）：步驟改判讀順序、**把 94% 圓餅圖當反例**（只有兩筆時占比無意義）、堆疊圖看不出筆數、折線圖形狀不同行動不同。
  - `history-trend-chart`（1,635→2,371）：修正「兩組控制項」實為三組、69,080÷12,209≈5.7 倍、娛樂 57,096 占 83%、補「月初也會誤判未滿月」。
  - `budget-setup`（1,326→1,991）：**修正圖表描述與表格矛盾**（原文寫預算圖「居家 100%、交通 86%」，但表格是 0.0%／14.0%，已移除該兩數字）、小計只用 41.7% 對比飲食 140.5% 的「平均數蓋掉問題」、N/A 三類 559 元不進入任何百分比。
  - 9 篇合計 16,839→24,225 中文字（+7,386），圖仍 64 張、全部保留非空 `alt` 與「畫面為示範資料」caption；未新增任何虛構數字。逐篇 commit：`2671dd2` `1b5256e` `aa793f2` `0dc49a4` `49f8d78` `8b34df5` `afbf47b` `67af28d` `c425951`；9 篇線上皆 200。
- App 教學 #26 `keep-your-account` 已於 2026-11-24 發布，素材為 `/tmp/c7/1.png`～`8.png` 與 `10.png`（無 9.png），共 9 張並縮至寬 1200px。登入頁按鈕原名為「顯示現行的訪客帳號」「回復訪客帳號」「改變訪客帳號」；主畫面頂端為「訪客帳號／LINE 名稱、到期日、綁定 LINE、登出」。使用者明確指示：**到期日機制不解釋**（訪客帳號到期日其實是建立前一天、建立當天就過期，但對讀者無行動價值）；「改變訪客帳號」是切換入口、非保存步驟；綁定 LINE 後只能用 LINE 登入；guest_ 字串遺失就無法找回原本紀錄。文章不承諾備份或匯出。
- App 教學 #27 `budget-setup` 已於 2026-11-29 發布，素材為 `/tmp/c8/1.png`～`3.png`，共 3 張並縮至寬 1200px。使用者 review 確認：**「預算設定」與「預算檢查」是兩個獨立入口**（都在主畫面功能總覽）；「查看預算表」的「選擇類型」顯示「支出」；填寫預算表**沒有「儲存／確定」按鈕，按「完成」才會儲存**；圖 3 右側「回主選單」可返回主頁。文章不解說到期日、不提綁定 LINE 與練習資料（與預算無關）。`N/A` 的成因是分母為 0，不是沒花錢。
- 新類別「記帳故事」S1～S3 由舊 LINE Bot 文案改編，但**不是銷售頁**。主角統一叫**小明**（不用小芳、小名、aa）；工具稱呼統一「CocoBook 記帳（網頁版）」。不沿用舊 DM1～DM3 圖片（含 Cocobot 品牌與下載字樣），移除 LINE 好友連結；全系列唯一對外連結是結尾 CTA `https://cocoweb.cocobook.cc/`。S3 用純文字提到 7 篇記帳技巧標題，不加超連結。三篇先寫 `draft: true`，等使用者通知才逐篇發布。
- 2026-12-12 發布新分類「記帳範例」首篇 `group-trip-expense-case`（`/posts/group-trip-expense-case/`）：〈臨時團遊怎麼記帳：10 人兩天一夜，34,140 元花在哪〉。素材 `/tmp/c10` 共 10 張（1～5、4a/4b/4c、6a/6b/6c）；一般截圖縮至寬 1200，Excel 三張（3840×1082）先用 PIL 自動裁掉功能區與右側空白再縮至 1200，裁切後 OCR 可讀。示範案例：王小明主揪 10 人團遊、2026/11/29～11/30、每人預收 4,000；收入 9 筆 36,000、支出 16 筆 34,140、結餘 1,860。流程：自訂分類→收入→支出→日期／類別／類別日期三種彙總→每日花費圖→Excel 結算→註記→給團員。重點分析：**1,860 是「已收−已付」的現金餘額，不是每人退款**；10 人均攤每人 3,414、已繳退 586、未繳直接補 3,414（36,000＋3,414−34,140＝5,274＝586×9）。依使用者指示**未加反思段、未加參考來源、未繳者完全不具名**。線上文章與分類頁均 200、10 張圖 200。commit `9eba561`。
- 2026-12-13 部署、頁面發布日 2026-12-14：「記帳範例」第 2 篇 `renovation-expense-case`（`/posts/renovation-expense-case/`）：〈裝修的一次性支出怎麼記：從專案預算到驗收尾款〉。案例為 20 坪、約 30 年中古屋，2026/06 簽約～2026/11 入住；使用者指定 guest 帳號 `guest_reno_7Kq2mZ9vT4xR8pLw`（效期 2027-12-31），15 類、30 筆，預算 1,800,000（含預備金 50,000）、實際 1,901,000、超支 101,000（5.6%）。因自訂查詢上限 40 天，文章以「月彙總看全案、明細抓 9/1–10/10（10 筆、730,000）」如實說明限制；保留款以可驗證的工程款 1,531,000（拆除到燈具窗簾）計，5%＝76,550、10%＝153,100。6 張圖：自訂分類、Excel 預算 vs 實際、月別長條圖、Excel 累積支出、查詢明細、Excel 結算；Excel 由 openpyxl 產出 `/tmp/opencode/renovation-case.xlsx`，網頁截圖以 Playwright 產生，Excel 截圖取自使用者並裁白邊，全部 OCR 驗證。依指示未加反思段、未加參考來源、不具名真實人物；使用 cocoweb 自訂類別輔助記帳。線上文章／分類頁／6 張圖均 200。commit `c985031`、日期修正 `7d61a57`→`65664e9`（頁面發布日最終為 2026-12-14）。
- 2026-12-14 下架 `financial-freedom-intro`（`draft: true`，檔案保留，待財務自由系列補寫後再發布）。原因：該篇只是系列導讀，內含指向從未存在的 `/posts/milestone-1-see-the-truth/` 連結，線上 404 且被 GSC 回報；內容空洞也不利 AdSense。Hugo 的 `--cleanDestinationDir` **不會清掉已移除頁面的舊產物**，故 `deploy.sh` 改為建置前先 `rm -rf public`。另於 `deploy/nginx/cocobook.conf` 加入 301：`/posts/financial-freedom-intro/`、`/posts/milestone-1-see-the-truth/` → `/posts/`，避免 GSC 持續回報 404；**日後重新發布時要移除對應 slug 的 301 規則**。因 VPS 的 sudo 需要使用者密碼、nginx 設定尚未套用，先放 `static/posts/financial-freedom-intro/index.html` 與 `static/posts/milestone-1-see-the-truth/index.html` 作為 meta-refresh 轉址（`noindex, follow` + canonical 指向 `/posts/`）。nginx 301 套用後，這兩組 static 檔即被 `location ~` 蓋過，可刪除；重新發布該篇時務必一併刪除。全站篇數 26 → 25。

### 廣告版位（`params.ads`）

`hugo.toml` 的 `[params.ads]`：

| 參數 | 預設 | 說明 |
|---|---|---|
| `enabled` | `false` | 總開關。`false` 時全站不輸出 script、容器，也不會留下空白 |
| `client` | `""` | AdSense Publisher ID，例如 `ca-pub-1234567890123456` |
| `autoAds` | `false` | 保留欄位；啟用自動廣告時仍以 `client` 載入同一支 script |
| `articleBottomSlot` | `""` | 文章底部廣告單元 ID；`ad-slot` shortcode 未指定時也共用此值 |

檔案分工：

| 檔案 | 作用 |
|---|---|
| `layouts/_partials/extend_head.html` | 載入 `adsbygoogle.js`（需 `enabled` 且 `client` 有值） |
| `layouts/_partials/extend_post_content.html` | 文章底部自動版位（只在 `posts`、`enabled`、slot 有值時輸出） |
| `layouts/_shortcodes/ad-slot.html` | 文章中段手動版位，例如 `{{< ad-slot >}}` |
| `layouts/_partials/ad-slot.html` | 實際的廣告容器與 `ins.adsbygoogle` |
| `assets/css/extended/custom.css` | `.ad-slot` 的固定最小高度（降低 CLS） |

文章中加入中段版位：

```markdown
## 小標

段落……

{{< ad-slot >}}

下一個段落……
```

- 指定不同單元：`{{< ad-slot slot="1234567890" >}}`
- 單篇文章不想出現底部廣告：front matter 加 `hideAds: true`
- `about`、`privacy`、`sites`、404 不會出現廣告

啟用進度與剩餘步驟：

**已完成（2026-11-28，送審階段）**

1. ✅ 已取得 Publisher ID（`ca-pub-5283128150767055`）。
2. ✅ `hugo.toml` 設 `enabled = true`、填入 `client`；`articleBottomSlot` 保持空白。
3. ✅ `rm -rf public && hugo --minify` 驗證：全站 `<head>` 有 `adsbygoogle.js`，沒有任何 `ad-slot` 容器。
4. ✅ `./deploy.sh` 上線；線上驗證首頁／文章／`about`／`privacy`／`sites`／404 皆有 script，無廣告容器。
5. ✅ 放置 `static/ads.txt`（標準格式，內容見上方約定）；線上 `https://cocobook.cc/ads.txt` 回 `200`，`Content-Type: text/plain; charset=utf-8`，與本機檔案完全一致。

**待審核通過後**

6. 在 AdSense 後台建立「響應式」廣告單元，取得 slot ID 填入 `articleBottomSlot`（文章底部版位才會出現）。
7. 重新 build、部署，用瀏覽器確認廣告載入前後沒有明顯跳版。
8. 若後台之後提供不同格式的 `ads.txt`，以後台內容為準覆蓋 `static/ads.txt`。

---

## 5. 發文流程（標準作業）

### 步驟 1：建立文章檔

檔名用**英文小寫 + 連字號**，例如 `content/posts/three-budgeting-methods.md`。

### 步驟 2：填 front matter

```markdown
---
title: "三種記帳法比較：流水帳、分類預算、信封法"
date: 2026-11-20T09:00:00+08:00
draft: false
description: "一句話摘要，約 60–120 字，會用在列表與 SEO description。"
tags: ["記帳", "預算"]
categories: ["記帳技巧"]
ShowToc: true
TocOpen: false
---

導言：先用 2–4 段說明讀者會遇到什麼問題、這篇能解決什麼。

<!--more-->

## 第一個小標
...
```

規則：

- `categories` **只能使用** `記帳技巧`、`理財觀念`、`App 教學`、`記帳範例`、`記帳故事` 之一（錯字會多出分類頁）。
- `date` 用 `+08:00`；建議排在未來或當天，維持穩定發文節奏。
- `<!--more-->` 之前是首頁摘要，建議 2–4 段；沒有這個標記時 Hugo 會自動截斷。
- 草稿用 `draft: true`：本機 `hugo server -D` 看得到，`./deploy.sh` 不會輸出。

### 步驟 3：本機預覽

```bash
cd /home/darius/vscode_prj/cocoblog
hugo server -D
```

開 <http://localhost:1313/> 確認：標題、日期、分類、目錄、內部連結、程式碼區塊（若有）。`Ctrl+C` 停止。

沒有瀏覽器時，至少做建置檢查：

```bash
rm -rf public && hugo --minify 2>&1 | grep -E 'WARN|ERROR|Total'
test -f public/posts/<slug>/index.html && echo OK
```

### 步驟 4：部署

```bash
./deploy.sh
```

腳本內容：`hugo --minify --cleanDestinationDir` → `rsync -az --delete public/ darius@139.162.119.111:/var/www/cocobook/`。

> `--delete` 會讓遠端與本機完全一致。**不要在 VPS 的 `/var/www/cocobook/` 手動放檔案**，下次部署會被刪掉。

### 步驟 5：線上驗證

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://cocobook.cc/posts/<slug>/
curl -s https://cocobook.cc/posts/<slug>/ | grep -oE '<title>[^<]*</title>'
```

首頁也確認新文章有出現：

```bash
curl -s https://cocobook.cc/ | grep -o 'posts/<slug>/' | head -1
```

### 步驟 6：commit & push

```bash
git add content/posts/<slug>.md docs/content-roadmap.md
git commit -m "Add post: <中文標題>"
git push origin main
```

發文後記得把 `docs/content-roadmap.md` 該篇狀態改成 `✅`。

### 圖片

- 全站共用：放 `static/images/`，文章寫 `![說明](/images/檔名.jpg)`。
- 單篇專屬：改成 page bundle（`content/posts/<slug>/index.md` + 圖片），文章寫 `![說明](檔名.jpg)`。
- 建議壓縮到寬度 1200px 以內，並填 alt 文字（SEO 與無障礙）。

### 已排程草稿（2026-12-14 建立，勿提前部署）

以下三篇已完稿並 commit，front matter 為 `draft: true` + 未來日期。**當天或之後**再把 `draft` 改成 `false` 並部署；若提前發布，必須同步把 `date` 改成部署當天，避免 `buildFuture=false` 造成 404。三篇不要同日上線。

| 預定日 | slug | 分類 | 圖數 |
|---|---|---|---|
| 2026-12-19 | `company-subsidy-case` | 記帳範例 | 6 |
| 2026-12-24 | `family-expense-merge` | 記帳範例 | 7 |
| 2026-12-30 | `family-category-split` | 記帳範例 | 5 |

當天執行：

```bash
cd /home/darius/vscode_prj/cocoblog
# 1) 只改當天那篇（以 12/19 為例）
sed -i 's/^draft: true/draft: false/' content/posts/company-subsidy-case/index.md
# 2) 部署與驗證
./deploy.sh
curl -s -o /dev/null -w '%{http_code}\n' https://cocobook.cc/posts/company-subsidy-case/
# 3) 更新 docs/content-roadmap.md（E3～E5 改 ✅、加發布紀錄）與 docs/handover.md 全站篇數，再 commit
```

---

## 6. 絕對不要動的地方

| 項目 | 說明 |
|---|---|
| `/home/darius/linebot` | LINE Bot App 本體，與部落格無關 |
| `/webhook` | Nginx 代理到 `127.0.0.1:3000`，App 用 |
| `/static/*` | Nginx alias 到 linebot 的 publicWeb 目錄，App 用 |
| 其他 Nginx site | `cocoweb`、`cocowebml`、`bot13` 都不要改 |
| Cloudflare DNS | 除了 AdSense / GSC 要求的 TXT，不要改動 |
| 憑證 | 不要手動改 `/etc/letsencrypt/`；續約由 `certbot.timer` 負責 |
| `/var/www/cocobook/` | 只由 `deploy.sh` 寫入，不要手動編輯 |

部落格若要放圖片，用 `static/images/`，**不要**建立 `content/static/` 之類會與 `/static/` 衝突的路徑。

---

## 7. VPS / sudo 操作規則

- **需要 sudo 的指令一律由使用者本人執行**，agent 只負責：準備指令、說明預期輸出、提供回滾方式。
- 一次只給一組指令，執行後回報結果再做下一組。
- 改 Nginx 前一定先備份，並先跑 `sudo nginx -t` 再 `reload`。

### 修改 Nginx 的標準流程

```bash
# 1. 本機改 deploy/nginx/cocobook.conf，上傳
scp deploy/nginx/cocobook.conf darius@139.162.119.111:~/cocobook.conf.new
ssh darius@139.162.119.111 'md5sum ~/cocobook.conf.new'
md5sum deploy/nginx/cocobook.conf   # 兩邊要一致

# 2. 由使用者在 VPS 執行
sudo cp /home/darius/cocobook.conf.new /etc/nginx/sites-available/cocobook \
  && sudo nginx -t \
  && sudo systemctl reload nginx
```

> 2026-12-14：`~/cocobook.conf.new` 已同步為 repo 最新版（含「已下架文章 301」與 `gzip_types text/xml`），可直接執行上面步驟 2。

### 回滾

```bash
sudo cp /home/darius/cocobook.conf.bak.20261112_132927 /etc/nginx/sites-available/cocobook \
  && sudo nginx -t \
  && sudo systemctl reload nginx
```

---

## 8. 上線驗收清單

部署後跑這一段，全部要是 `200`（404 測試頁要是 `404`）：

```bash
for u in / /posts/ /about/ /privacy/ /categories/ /sitemap.xml /robots.txt /favicon.ico; do
  printf '%-20s ' "$u"
  curl -s -o /dev/null -w '%{http_code}\n' --max-time 20 "https://cocobook.cc$u"
done

curl -s -o /dev/null -w '404 test: %{http_code}\n' https://cocobook.cc/this-page-does-not-exist/
curl -s -o /dev/null -w 'www: %{http_code} -> %{redirect_url}\n' https://www.cocobook.cc/
curl -s -o /dev/null -w 'static: %{http_code}\n' https://cocobook.cc/static/main.html
```

| 檢查 | 預期 |
|---|---|
| `/`、`/posts/`、文章、`/about/`、`/privacy/` | 200 |
| `/sitemap.xml`、`/robots.txt`、`/favicon.ico` | 200 |
| 不存在的網址 | 404 + 中文 404 頁 |
| `https://www.cocobook.cc/` | 301 → `https://cocobook.cc/` |
| `/static/main.html` | 200（LINE Bot 路徑仍在） |
| `/webhook` | 502 是正常的（App 沒在跑）；重點是不要變成 404 |

搜尋引擎收錄與 GSC 相關檢查，見第 9 節。

---

## 9. Search Console 與 Google 收錄檢查

「搜尋成效」是 0 筆，通常不是被擋，而是**還沒索引**或**還沒有曝光**。先確認技術面，再看 GSC 狀態。

### 9.1 技術面自查（部署後可重跑）

```bash
# robots.txt 內容（應為 Allow: /，只擋 /static/ 與 /webhook）
curl -s https://cocobook.cc/robots.txt

# 首頁與文章頁的 meta robots（應為 index, follow）
curl -s https://cocobook.cc/ | grep -oiE '<meta[^>]*robots[^>]*>'
curl -s https://cocobook.cc/posts/practice-data/ | grep -oiE '<meta[^>]*robots[^>]*>'

# 文章頁不應有 X-Robots-Tag（只有 /static/* 與 /webhook 會有 noindex）
curl -sI https://cocobook.cc/posts/practice-data/ | grep -i 'x-robots-tag'

# sitemap 可被 Googlebot 抓取
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' \
  -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' \
  https://cocobook.cc/sitemap.xml

# 404 頁應為 noindex, nofollow
curl -s https://cocobook.cc/404.html | grep -oiE '<meta[^>]*robots[^>]*>'
```

預期：`robots.txt` 為 `Allow: /`；首頁與文章 `index, follow`；文章頁沒有 `X-Robots-Tag`；sitemap `200` + `text/xml`；404 頁 `noindex, nofollow`。

### 9.2 GSC 該看哪裡

| 目的 | GSC 位置 | 判讀 |
|---|---|---|
| 有沒有被索引 | 索引 → 頁面 | 要看到「已建立索引」才算收錄；「已找到／已檢索 - 尚未建立索引」代表還要等 |
| 單一網址狀態 | 網址審查 | 貼網址 → 測試實際網址 → 確認「網頁已可建立索引」 |
| sitemap 狀態 | 網站地圖 | 應為「成功」，已探索 URL 數要與 sitemap 相符 |
| 有沒有被懲罰 | 安全性與手動動作 | 全綠 |
| 曝光與查詢 | 搜尋成效 | 只統計 Google 搜尋；有曝光才會有資料 |

- 搜尋成效有 **2–3 天延遲**，且只計 Google 搜尋，不含直接流量與 Bing。
- **網域資源**（DNS TXT 驗證）與 **網址前置字元資源**（`https://cocobook.cc/`）的資料是分開的，確認看的是有驗證的那一個。
- 畫面空白時，先清掉查詢／頁面篩選，日期選「過去 28 天」。

### 9.3 完全 0 筆的常見原因

1. **新站還沒被索引**（最常見）：新網域通常要數天到數週。
2. **報表延遲**：最近 1–2 天本來就還不會有資料。
3. **看錯資源或套了篩選**。
4. **沒有外部連結**：Google 沒有優先爬取這個站的理由。
5. **Cloudflare 誤擋**：若開了 Bot Fight Mode 或 Block AI bots，到 Security → Events 看 Googlebot 是否被挑戰。

### 9.4 建議處理順序

1. 網址審查首頁 + 2–3 篇主力文章，按「要求建立索引」。
2. 網站地圖確認成功；必要時重新提交，但不要反覆刪除重送。
3. Cloudflare → Security → Bots 關閉 Bot Fight Mode／Block AI bots，並確認 Googlebot 沒被 challenge。
4. 持續發文並累積外部連結，內容到 10–15 篇後再觀察。

### 9.5 預期時間

- 要求建立索引後：**1–3 天** 有機會出現在 `site:cocobook.cc`。
- 搜尋成效開始有曝光：**1–2 週**（且要有實際排名）。
- 穩定自然流量：**1–3 個月**，取決於內容量與外部連結。

### 9.6 GSC sitemap 顯示「無法擷取」

判讀關鍵：`類型＝未知`、`上次讀取時間` 空白、`探索到的網頁＝0` 代表 **Google 從沒成功讀到內容**，不是「讀到了但有錯」。先分清是「Google 沒來抓」還是「抓了失敗」，看 nginx log（需 sudo，由使用者執行）：

```bash
# Googlebot 對 sitemap 的請求
sudo bash -c 'zgrep -hi "googlebot" /var/log/nginx/access.log* | grep -i "sitemap.xml" | tail -20'
# Googlebot 對本站的所有請求（確認有沒有來過）
sudo bash -c 'zgrep -hi "googlebot" /var/log/nginx/access.log* | tail -20'
```

| log 結果 | 意義 | 處理 |
|---|---|---|
| 沒有 Googlebot 打 `/sitemap.xml` | 請求沒到 origin，多半是 Cloudflare 那層擋掉 | Cloudflare → Security → **Events** 篩 `Bot = Googlebot`；關閉 **Bot Fight Mode**、確認 **Allow verified bots**、**Under Attack Mode** 沒開、WAF 沒有自訂規則誤擋 |
| 有 Googlebot 且 `200` | Google 抓得到，只是 GSC 狀態沒更新 | GSC「網站地圖」把 `https://cocobook.cc/sitemap.xml` 刪掉再重新加入（觸發重抓），等 24–72 小時 |
| 有 Googlebot 但 `4xx/5xx` | 抓取當下 origin 出錯（多半剛好部署中） | 看 `sudo tail -50 /var/log/nginx/error.log`；再回 GSC 重新提交 |

2026-12-14 起 Nginx 設定了 Cloudflare `real_ip`，套用後 access.log 第一欄會是真實訪客 IP：

- `66.249.x.x`、`66.102.x.x` 等 = **真 Googlebot**（Google 官方網段）。
- Cloudflare 邊緣 IP（`172.x`、`104.x`、`162.x`）但 UA 寫 Googlebot = **偽造 UA**（掃描器），不要當成 Google 來過。

```bash
# 只看真 Googlebot
sudo grep -h '^66\.249\.' /var/log/nginx/access.log /var/log/nginx/access.log.1
# 真 Googlebot 且打 sitemap
sudo bash -c 'zgrep -h "^66\.249\." /var/log/nginx/access.log* | grep -i sitemap.xml'
```

判讀補充（2026-12-14）：GSC「測試線上網址」抓 sitemap 回 `200`，代表 Google 的網路到得了本站；但同期 **沒有任何真 Googlebot（`66.249.x`）** 打 `/sitemap.xml`，且 12/7 之後也沒再看過 Googlebot 爬文章頁，但偽造 Googlebot UA 的掃描器卻能拿到 `200`。這種「假 Googlebot 過、真 Googlebot 不過」的組合，最像是 Cloudflare 對 **verified bot** 的處理（例：Super Bot Fight Mode 關掉 Allow verified bots、或 Bot Fight Mode）所致，優先查 Security → Events 與 Security → Bots 的設定。

補充：

- 重新提交**一次**就好，不要反覆刪除重送。
- 也可用 GSC「網址審查」貼 sitemap 網址 →「測試線上網址」，確認 Google 這一側拿到 200。
- 即使 sitemap 顯示失敗，Google 仍會靠內部連結收錄；去「索引 → 頁面」看文章是否已「已建立索引」，那才是流量關鍵。
- 本機自查（不用 sudo）：
  ```bash
  curl -s -o /dev/null -w '%{http_code} %{content_type}\n' \
    -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' \
    https://cocobook.cc/sitemap.xml
  ```

---

## 10. 疑難排解

### 本機 `hugo` 找不到或版本太舊

```bash
hugo version   # 需要 ≥ 0.158 extended
```

若 `hugo` 不在 PATH，用 `~/.local/bin/hugo`，或把 `~/.local/bin` 加進 PATH。

### 部署後線上看不到新文章

1. 確認 `public/posts/<slug>/index.html` 存在。
2. `curl -s https://cocobook.cc/posts/<slug>/ | head` 看是舊內容還是 404。
3. HTML 是 `cf-cache-status: DYNAMIC`，正常不會被 Cloudflare 快取；若懷疑快取，到 Cloudflare 做 **Purge Everything**。
4. 確認 `deploy.sh` 沒有錯誤訊息（rsync 失敗會中止）。

### 404 頁變成英文或變成 `/404/`

- 確認 `content/404.md` 有 `url: "/404.html"` 與 `layout: "notfound"`。
- 確認 `layouts/_default/notfound.html` 與 `layouts/_partials/404-content.html` 存在。
- 本機 `rm -rf public && hugo --minify` 後確認 `public/404.html`（不是 `public/404/index.html`）。

### GSC sitemap 顯示「無法擷取」

先分清「Google 沒來抓」還是「抓了失敗」，完整判讀表與 log 指令見 **9.6 節**。重點：

1. 用 Googlebot UA curl `sitemap.xml`（200 + `text/xml` 只是基本條件，不代表 Google 那側沒被擋）。
2. `sudo zgrep -hi googlebot /var/log/nginx/access.log*` 看 Googlebot 有沒有打到 `/sitemap.xml`。
3. log 有 200 → GSC 刪掉再重新提交一次，等 24–72 小時；log 沒有 → 查 Cloudflare Security Events；log 有 5xx → 看 `error.log` 與部署時間。

### 文章網址變成中文

代表有人改了 `permalinks` 或用了 `slug`。維持 `/posts/:contentbasename/`，並確認檔名是英文。

### Nginx 設定改壞

用第 7 節的回滾指令還原，再 `nginx -t` + `reload`。

---

## 11. 常用指令速查

```bash
# 版本與狀態
hugo version
git status -sb
git log --oneline -5

# 本機預覽
hugo server -D

# 建置
rm -rf public && hugo --minify

# 部署
./deploy.sh

# 線上檢查
curl -sI https://cocobook.cc/ | grep -iE 'HTTP|strict-transport-security'

# 發文後 commit
git add content/posts/<slug>.md docs/content-roadmap.md
git commit -m "Add post: <中文標題>"
git push origin main
```

---

## 12. 待辦（依優先序）

1. **AdSense（low value 改善）**：2026-12-11 未通過（low value content），勿立即原樣重送。已完成 About 改寫、`financial-freedom-intro` 下架；待辦為挑 4–6 篇最短文章加厚獨特價值、必要時補 2–4 篇高品質原創。等 2–4 週並確認 GSC 收錄後再重新送審。通過後建立廣告單元填入 `articleBottomSlot`（依第 4 節「廣告版位」）。
2. **寫文章**：目前 25 篇，已超過原設定門檻。理財觀念 7 篇已全部完成；可等通知寫「記帳故事」S1～S3（先 `draft: true`），或等 App 教學 #28～#29 的截圖與 review。
3. **App 教學素材**：需要使用者提供 CocoBook App 的實際畫面與操作流程（截圖最好），才能寫出準確教學。
4. **GSC sitemap 重新提交**：先依 9.6 節判讀（nginx log + Cloudflare Security Events），再到 GSC「網站地圖」把 `https://cocobook.cc/sitemap.xml` 刪掉再加回，觸發重抓，等 24–72 小時。
5. **Nginx 設定待套用**：`deploy/nginx/cocobook.conf` 比 VPS 上的多三段（已下架文章的 301、`gzip_types` 加 `text/xml`、Cloudflare `real_ip`），已同步到 VPS `~/cocobook.conf.new`（md5 `e3670b2fb629f1eefc065a27bd62b0b6`）；套用與回滾指令見第 7 節。套用後可刪 `static/posts/financial-freedom-intro/`、`static/posts/milestone-1-see-the-truth/` 兩組 meta-refresh 檔（`location ~` 的 301 會先命中）。
6. （選配）Cloudflare SSL 改「完整（嚴格）」。
7. （選配）GSC 觀察「索引 → 頁面」，確認文章陸續被收錄（檢查步驟見第 9 節）。
