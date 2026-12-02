# ♥ 日本好好買 ♥（獨立版）

從 `shopping-evaluator` 拆出的獨立購物評估工具（`index.html` + `sw.js`）。

## 上線與設定步驟

1. **建立 GitHub Repo**：在 GitHub 建立空 Repo（例如 `elia1306/japan-shopping`），並在 **Settings → Pages → Source** 選擇 `GitHub Actions`。
2. **推送程式碼**：
   ```bash
   git remote add origin https://github.com/elia1306/japan-shopping.git
   git push -u origin main
   ```
3. **更換 Supabase 設定（拆開後端時）**：
   - 更新 `index.html` 內的 `SUPABASE_URL` 與 `SUPABASE_ANON_KEY`。
   - 到新 Supabase 專案的 **Authentication → URL Configuration → Redirect URLs** 加入新的 GitHub Pages 網址。
   - 建立資料表（`products`、`evaluations`、`product_images`、`purchase_options`、`upload_nonces`）、`shopping-products` Bucket 與 RLS，並匯入資料與壓縮後的圖片。
