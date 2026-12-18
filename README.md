# Roller School 工作平台（`work.roller-school.org`）

極簡靜態入口殼站，用來取代 Google Sites 嵌入 4 個 Google Apps Script 系統：
- 無左下角 `i` 資訊圖示遮擋
- 鎖定 `100dvh` + `visualViewport` 真實可視高度，手機版底欄貼底、無雙捲軸
- 切換系統不重載（首次點擊才載入 iframe，保留原本登入狀態與畫面）
- 支援網址參數透傳（例如 `?app=sales&studentId=xxx`）
- 支援 PWA「加入主畫面」全螢幕使用

---

## 第一步：上傳到 GitHub Pages 免費試用（未改 DNS，零風險）

> 提示：免費版 GitHub 帳號開 GitHub Pages 需要將 repo 設為 **Public**。這 4 個 GAS 網址本身已經公開嵌喺 `work.roller-school.org`（而且系統內部有員工登入驗證），入面唔含任何密碼或私鑰。

1. 登入 GitHub → 右上角 `+` → **New repository**。
2. Repository name 填 `work-portal`（或任意名稱），揀 **Public** → 點 **Create repository**。
3. 上傳檔案（二選一）：
   - **網頁直接拖曳（最快）**：在空白 repo 頁面點 **uploading an existing file**，打開本機 `work-portal` 資料夾，把裡面所有檔案（`index.html`、`manifest.json`、`icon.svg`、`icon-192.png`、`icon-512.png`、`README.md`，以及隱藏檔 `.nojekyll`）全選拖進去 → 點 **Commit changes**。
     *(Mac Finder 按 `Cmd + Shift + .` 可顯示隱藏檔 `.nojekyll`；唔傳 `.nojekyll` 其實都正常運作，只是加上部署會快啲。)*
   - **或用 Terminal 推送**（將 `<你的帳號>` 換成你嘅 GitHub username）：
     ```bash
     cd "/Users/kcchoy/Documents/product system/work-portal"
     git init -b main
     git add .
     git commit -m "Initial work portal"
     git remote add origin https://github.com/<你的帳號>/work-portal.git
     git push -u origin main
     ```
4. 喺 repo 入面點 **Settings** → 左側 **Pages**。
5. 在 **Build and deployment** → **Source** 揀 **Deploy from a branch** → **Branch** 揀 `main` / `/ (root)` → 點 **Save**。
6. 等約 1–2 分鐘重新整理該頁，頂部會出現：
   `https://<你的帳號>.github.io/work-portal/`
7. **直接用手機開呢個網址試** 4 個系統嘅底欄、登入、掃碼/開單，亦可以試「加入主畫面」。

---

## 第二步：試完滿意後，綁定 `work.roller-school.org`

1. 到你管理 `roller-school.org` DNS 嘅地方：
   - 先記低原本 `work` 嘅 `CNAME`（Google Sites 一般係 `ghs.googlehosted.com`，方便萬一想還原）。
   - 將 `work` 嘅 `CNAME` 改成：`<你的帳號>.github.io`（**唔需要**加 `/work-portal/`）。
2. 返去 GitHub repo → **Settings** → **Pages** → **Custom domain** 填 `work.roller-school.org` → 點 **Save**（GitHub 會自動喺 repo 建立一個 `CNAME` 檔）。
3. 等 DNS 生效同 SSL 憑證簽發（通常幾分鐘，最長可達幾十分鐘），勾選 **Enforce HTTPS**。
4. 完成！可以用 `https://work.roller-school.org/` 開啟。

### 想還原 Google Sites？
只要去 DNS 將 `work` 嘅 `CNAME` 改返 `ghs.googlehosted.com` 即可，原本 Google Sites 完全唔受影響。

---

## 日後更新 GAS 網址

直接喺 GitHub 網頁打開 `index.html` → 點右上角鉛筆圖示編輯 → 改 `APPS` 物件入面對應系統嘅 `url` → **Commit changes**，約 1 分鐘自動更新生效。
