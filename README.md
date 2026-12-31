# 宸宸每週課外讀物（GitHub Pages 雲端版）

每週兩本適合 7 歲二年級的課外讀物，國字＋注音（注音在國字右側直式），
封面標記未讀／想讀／閱讀中／已讀完與收藏，標記存在該裝置瀏覽器 localStorage。

網站：https://rod68721-design.github.io/chen-chen-weekly-books/

## 每週更新方式

只改 `books.json`，不要刪舊書：

1. 在 `books` 陣列**新增**兩本新書（舊書全部保留，網站會依 `weekKey` 分組到「過去推薦」）。
2. 把 `currentWeekKey` 改成新一週的週六日期（`YYYY-MM-DD`）。
3. 每本書欄位：`id`（唯一，如 `2027-01-02-1`）、`weekKey`、`slot`、`title`、`author`、
   `illustrator`、`translator`（國外書必填，繁體中文譯本）、`origin`、`publisher`、`pages`、
   `isbn`、`ageLabel`、`hasZhuyin`、`coverUrl`（真實封面圖，出版社／書店公開圖）、
   `buyUrl`、`libraryUrl`、`tags`、`summary`（段落以空行分隔）、`highlights`（3 項）、
   `storySteps`（3 項）、`whyFit`、`discussion`（3 題）。
4. `annotated` 為逐字注音：`title`／`byline`／`whyFit` 是 `[{t:字, z:注音}]` 陣列；
   `summary`／`highlights`／`storySteps`／`discussion` 是「段落陣列的陣列」。
   注音格式：聲調符號（ˊˇˋ）放字串尾、輕聲 ˙ 放字串頭、一聲可加 ˉ 或省略；
   每個國字都要有注音，多音字依詞義選音，一／不注意變調。
5. push 到 `main` 後 GitHub Actions 會自動部署 Pages。

## 檔案

- `index.html`：網站本體（讀 `books.json` 渲染）
- `books.json`：書目資料（每週只改這個）
- `.github/workflows/pages.yml`：Pages 自動部署

## 故事內容規格（v1.3 起，每週新書必填）

每本書新增 `storyContent`：用自己的話詳細改述故事，不可抄錄原書原文、
不可整段複製出版社文案。分 4-6 段、每段小標題，總長約 800-1500 字
（孩子讀約 5-10 分鐘，頁面不顯示閱讀時間標示），寫清主角、發生什麼事、
遇到什麼困難、怎麼解決、結局與學到什麼。內容須查證出版社／書店／圖書館
公開介紹，查不到的情節不要編造。另加 `storyNote` 標明是介紹改述、
完整內容請看原書。`annotated.storyContent` 為 [{heading:[逐字注音], text:[逐字注音]}]，
`annotated.storyNote` 同步標注音，每個國字都要有注音。

## 閱讀狀態自動偵測（v1.4 起）

未讀／閱讀中／已讀完由系統自動偵測，不靠手動點：打開故事內容開始計時並
追蹤捲動進度（存 localStorage：progress／readSeconds 累計／reachedBottom）。
沒翻到故事底部：進度 >5% 或累計 ≥10 秒＝閱讀中，幾乎沒讀＝未讀。
翻到最後一頁但累計時間太短（合理時間＝clamp(120,180,字數×0.13) 秒，
約 950 字需 ≥124 秒）仍算閱讀中；翻到最後且時間合理才自動已讀完。
多次閱讀時間加總判定。「想讀」與收藏保留手動點選。介面只顯示進度條，
不顯示計時數字。

## 國語／英文切換（v1.5 起）

每本書有 `language` 欄位（`zh` 國語／`en` 英文）。每週六更新國語 2 本＋
英文 2 本，舊書保留；本週／過去依週分組／收藏／自動偵測閱讀狀態／想讀
手動，國語英文各自獨立。英文繪本：適合 7 歲、簡單英文句子，作者／書名／
故事內容英文改述 4-6 段（讀約 5-10 分鐘、不顯示閱讀時間），每段可附
中文小提示 `hint`，主體英文；真實封面、適讀年齡、購買／圖書館連結查證後上架。
