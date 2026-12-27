# 飛揚細籽 FEYOND · 當前狀態同步檔

**最後更新：** 2026-12-18
**用途：** 任何 Claude 對話或協作者開始工作前，**先讀這個檔案對齊現況**。
---

## 2026-12-02 網站全面開放（Feyond 決定）
- 首頁不再加 `?paywall=true`、不顯示 Premium 標記：所有文章直接全文閱讀（文章頁的付費牆只在網址帶 ?paywall=true 時出現）。
- 移除尚無內容的「等候解鎖」佔位卡：oud-time、vietnam-oud、frankincense（檔案不存在）、rosewood（內文待補充）；desert-spirit 解鎖。
- 首頁子分類篩選可用：文章加 `sub` 欄位（植物誌：針葉木／樹脂香／花香／根木…；產區尋香：台灣／越南／歐洲…），無文章的子分類自動隱藏；篩選結果以圖卡呈現。

## 2026-12-18 追蹤與搜尋設定
- 付費維持不鎖：文章普及之前先全面開放（Feyond 決定）。haridwar-ganga 原本仍被鎖住，已改為只有網址帶 ?paywall=true 才顯示付費牆。
- GA4 完整追蹤起算日：2026-12-18（15 篇文章、首頁、about 都有基本碼與 js/feyond-analytics.js）。
- 每篇文章已補搜尋摘要、canonical、分享縮圖（`images/og/檔名.jpg`，1200×630 JPG）與文末延伸閱讀。
- 首頁 `#section-list` 內有一份靜態文章清單給搜尋引擎讀，畫面仍由 JS 產生。

**新增文章時要一起做：**
1. `</head>` 前放 GA4 基本碼，`</body>` 前放 `<script src="js/feyond-analytics.js"></script>`
2. 補 description、canonical、og 標籤與分享縮圖
3. 文末放延伸閱讀
4. 更新 articles.json、index.html 的 ARTICLES 與靜態清單、sitemap.xml

---

## 已發布文章（14 篇，按上架日期排序）

| 上架日 | 檔名 | 標題 | 分類 | Premium |
|---|---|---|---|---|
| 2026-12-25 | rose-centifolia.html | 千葉玫瑰（深度全球精油情報）【2026-12-27 暫不公開：已從列表／sitemap 移除、加 noindex，網址仍可開】 | 植物誌 botany | —（免費） |
| 2026-12-17 | patchouli.html | 廣藿香（深度全球精油情報） | 植物誌 botany | —（免費） |
| 2026-12-02 | boswellia.html | 乳香（深度全球精油情報） | 植物誌 botany | —（免費） |
| 2026-11-23 | helichrysum-italicum.html | 義大利永久花（深度全球精油情報） | 植物誌 botany | —（免費） |
| 2026-11-22 | helichrysum.html | 巴爾幹半島｜摺痕大地綻出的不凋花（2022-10-02 撰） | 產區尋香 journey | —（免費，原為等候解鎖） |
| 2026-05-24 | haridwar-ganga.html | 恆河水流過的聖性 | 香氣哲思 philosophy | ✓（限時免費至 6/5） |
| 2026-05-16 | sirsasana.html | Śīrṣāsana：翻轉，才是回家 | 身覺 embodied | ✓（限時免費已到期 5/23） |
| 2026-04-17 | geranium-bourbon.html | 從銀杏到天竺葵：空不是虛無 | 香氣哲思 philosophy | — |
| 2026-04-10 | pratyahara.html | 收攝 | 香氣哲思 philosophy | — |
| 2026-04-05 | cistus-labdanum.html | 慈悲的淚珠 | 產區尋香 journey | ✓ |
| 2026-04-03 | vaidurya.html | 從企業修羅場到東方淨琉璃光 | 調香手記 blending | — |
| 2026-03-10 | blue-spruce.html | 藍雲杉 | 植物誌 botany | — |
| 2022-08-28 | michelia-alba.html | 月光下的華韻香 — 白玉蘭 | 產區尋香 journey | — |
| 2013-06-25 | bulgarian-rose.html | 保加利亞玫瑰特輯報導 | 產區尋香 journey | ✓ |

---

## 等候解鎖文章（5 篇占位卡，未實際撰寫）

| 規劃日期 | 檔名（未建） | 標題 | 分類 |
|---|---|---|---|
| 2026-03-15 | oud-time.html | 沉香與時間 | 香氣哲思 philosophy |
| 2026-03-05 | rosewood.html | 花梨木 | 植物誌 botany |
| 2026-02-28 | desert-spirit.html | 沙漠之靈 | 香氣哲思 philosophy |
| 2026-02-20 | vietnam-oud.html | 越南芽莊沉香 | 產區尋香 journey |
| 2026-02-15 | frankincense.html | 阿曼乳香 | 植物誌 botany |

**等候解鎖文章規則：**
- 在 articles.json 與 index.html ARTICLES 陣列必須有 `locked: true` 欄位
- 首頁卡片顯示「等候解鎖」標籤
- 不可點擊（沒有實際 .html 檔案）

---

## 分類系統（5 個類別）

| 分類 | 代號 | 主題色 |
|---|---|---|
| 植物誌 | botany | `#2D4A3E` 森綠 |
| 產區尋香 | journey | `#8B5A3C` 木褐 |
| 香氣哲思 | philosophy | `#B8965A` 琥珀金 |
| 調香手記 | blending | `#3D4A6B` 靛藍 |
| 身覺 | embodied | `#4A6358` 鼠尾深綠 |

---

## 核心慣例（修改時務必遵守）

### 1. 雙圖系統（自 sirsasana 確立）
- **首頁卡片 + CYB 部落格** 用設計封面 `xxx-cover.jpg`（含 typography）
- **文章內頁 hero** 用真實照片 `xxx-hero.jpg`

### 2. 限時開放工作流程（自 geranium-bourbon 起）
Premium 文章可先免費開放一週引流。實作：
1. 文章頂部加 `.free-banner` 橫幅
2. JS 加 `FREE_UNTIL = new Date('YYYY-MM-DDTHH:MM:SS+08:00')` 判斷
3. 文末加 `.membership-invite` 區塊

### 3. articles.json 與 index.html ARTICLES 陣列必須同步
**修改任何一邊，另一邊也要改**。檔案分裂是過去最大問題的來源。

### 4. 日期欄位規則
- `date` = 上架日（首頁排序用此）
- `written` = 原始撰寫日（顯示給讀者用）

### 5. 圖片路徑
GitHub `/images/` 資料夾，URL 為 `https://feyond.muzen.store/images/檔名.jpg`

---

## 待補資料 / 未解決事項

- [ ] 「沉香與時間」如果要正式上架，需移除 `locked: true` 並真的建立 .html 檔案

---

## 工作模式建議

**新對話開頭，協作者第一件事應該做：**
1. 讀本檔（`_STATUS.md`）
2. 比對線上 `https://feyond.muzen.store/articles.json` 與本檔是否一致
3. 不一致時：以線上為準，先更新本檔，再開始任何修改

**每次新增/修改文章後：**
1. 同步更新 articles.json 與 index.html
2. 更新本檔的「已發布文章」表格
3. 一起提交到 GitHub

---

**Maintained by:** Feyond Yen
**Repository:** github.com/feyondtw/feyond-blog
**Live site:** https://feyond.muzen.store
