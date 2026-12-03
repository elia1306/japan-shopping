# ♥ 日本好好買 ♥（`japan-shopping`）專案交接文件

> **目前版本**：`v2.20`（Commit：`2b9bacd`）  
> **Service Worker 快取版本**：`ehon-shopping-v36`  
> **更新日期**：2026-12-03

---

## 1. 專案資訊與部署環境

| 項目 | 內容 |
|---|---|
| 線上網址 | https://elia1306.github.io/japan-shopping/ |
| GitHub Repository | https://github.com/elia1306/japan-shopping.git |
| 本機路徑 | `D:\Claude\Elia\japan-shopping` |
| 主分支 / 部署方式 | `main` 分支透過 `.github` Actions 自動部署至 GitHub Pages |
| 備份還原點 | Git Tag `v1-ehon-backup`（Commit `dc9970b`，已存在於本機與 `origin`） |
| 跨頁連結 | 「旅遊工具 ↗」連往 `https://elia1306.github.io/shopping-evaluator/trip.html` |

### 檔案結構
- [index.html](file:///D:/Claude/Elia/japan-shopping/index.html)：單頁應用主體（HTML + Tailwind CSS CDN `3.4.17` + 原生 JavaScript + Supabase JS v2）
- [sw.js](file:///D:/Claude/Elia/japan-shopping/sw.js)：Service Worker（離線快取與版本更新控制，每次發布新版需遞增 `CACHE_NAME`）
- [README.md](file:///D:/Claude/Elia/japan-shopping/README.md)：專案說明文件
- `.github/`：GitHub Pages 自動部署 Workflow

---

## 2. 視覺風格與配色規範（v2.20）

目前採用**「暖奶油底色 ＋ 五色復古插畫調色盤 ＋ 繪本風粗黑框」**混搭設計：

| 色彩角色 | 色碼 | 主要套用位置 |
|---|---|---|
| 暖奶油底色 | `#FAF6F0` / `#F2E5D5` | 頁面背景、Header 底色、頂部五色緞帶 |
| 墨黑框與主文字 | `#24242B` | `.ehon-box`、`ehon-btn`、Header、導覽列、搜尋欄的 `2px–2.5px` 粗黑框與硬陰影、主標題文字 |
| 珊瑚紅 | `#E35B48` | 購物袋圖示、`v2.20` 徽章、`＋ 新增評估商品`、`★ 想買`／`隱藏放棄` 啟用狀態、放棄圖示啟用、`很好` 心得膠囊、缺點／注意事項區塊 |
| 鮭魚粉 | `#EF9987` | `📷 快速傳圖` 按鈕、個人化設定橫幅底色（`/30`）、可購買地點與價錢區塊（`/40`） |
| 湖水藍 | `#A3C4CC` | `☁️ 雲端同步` 按鈕、`全部`／分類選中狀態、`縮圖模式`、`踩雷` 心得膠囊、近六個月評價區塊（`/30`） |
| 陽光黃 | `#F0C258` | `推薦好物` 導覽標籤、`切換編輯模式` 按鈕、`⚙️ 篩選` 按鈕、`普通` 心得膠囊、星星想買狀態、是否適合我＆優點區塊（`/30`） |

### 卡片與圖示細節
- **商品卡片（`article.group`）**：保留柔和細框 `#E5DFD7` 與輕陰影（未套用粗黑框），圖片直接貼齊卡片頂部無額外色條。
- **標題寬度**：品牌標籤與右上角「想買星星／放棄 `⊘`」置於同一列，品名、日文品名、規格吃滿卡片寬度。
- **SVG 線條圖示**：Header 與篩選列（眼睛／鉛筆、雲朵、相機、人像、星星、漏斗）與買過心得（`很好`、`普通`、`踩雷`）皆改用統一風格的極簡線條 SVG，不依賴系統 emoji。

---

## 3. 核心功能與資料邏輯

### 購物進度與篩選
- **三段切換（可取消）**：
  - 卡片右上角（詳細模式與縮圖模式皆有）提供「星星（想買）」與「`⊘`（放棄）」兩個快捷按鈕。
  - 再點一次已選中的按鈕可**取消回到未選擇狀態（`尚未列入`）**，不會強制二選一。
  - 資料庫對應：`想買` ↔ `want_to_buy`、`放棄` ↔ `not_interested`、`尚未列入` ↔ `researching`。
- **獨立「隱藏放棄」開關**：
  - 位於「全部」按鈕右側，啟用時無條件隱藏所有 `放棄`（含舊資料 `不考慮`）商品，不受分類、`★ 想買`、`全部` 或搜尋條件影響。
- **表單精簡**：
  - 已從「新增／編輯商品評估」表單移除 `個人預算上限 (NT$)` 欄位（儲存時沿用 `existing?.budget || 0` 以維持資料庫欄位相容）。

### 圖片、快速操作與雲端同步
- **快速傳圖與剪貼簿貼上**：支援多圖壓縮快速建檔（`#quick-upload-files`）與 `Ctrl+V` 貼圖。
- **Supabase Signed URL 快取**：透過 `localStorage`（`ehon_signed_url_cache_v1`）快取簽名網址並搭配圖片 `loading="lazy"`。
- **檢視／編輯模式切換**：透過 `ehon_view_mode` 記憶模式，檢視模式下隱藏新增、編輯與刪除操作。

---

## 4. 後續開發與維運注意事項

> [!IMPORTANT]
> 每次修改 [index.html](file:///D:/Claude/Elia/japan-shopping/index.html) 準備部署時，請務必同步：
> 1. 遞增頁首版本徽章（目前 `v2.20`）。
> 2. 遞增 [sw.js](file:///D:/Claude/Elia/japan-shopping/sw.js) 第 1 行的 `CACHE_NAME`（目前 `'ehon-shopping-v36'`），否則瀏覽器 PWA 快取可能仍顯示舊版畫面。

> [!WARNING]
> 本專案使用 **Tailwind CSS v3 CDN**（`3.4.17`），使用任意色碼搭配透明度時（如 `bg-[#EF9987]/30`），透明度數字必須屬於 Tailwind 內建階距（`10, 15, 20, 25, 30, 35, 40, 50, 60, 70, 75, 80, 90, 95`），否則該背景樣式會失效變成透明。

### 近期重要版本脈絡
- `2b9bacd` (`v2.20`)：星號與放棄按鈕支援再次點擊取消回到未選擇
- `a4f2aa6` (`v2.19`)：修正縮圖模式右上角按鈕底色透明度
- `ff9fd08` (`v2.18`)：Header 與篩選列全面改用極簡線條 SVG 圖示
- `d60fc0c` (`v2.17`)：縮圖模式補上快速放棄圖示
- `5af0b45` (`v2.16`)：移除卡片頂部色條，商品卡片改回柔和細框
- `713260f` (`v2.15`)：卡片品名、日文品名與規格改為全寬
- `698ac8a` (`v2.11`)：套用珊瑚紅／鮭魚粉／湖水藍／陽光黃／暖奶油配色，並對調「很好」與「踩雷」顏色
- `bde461a` (`v2.8`)：購物進度精簡、新增「隱藏放棄」按鈕、手繪心得 SVG 圖示
- `ddf027c` (`v2.6`)：表單移除個人預算上限欄位
