# 牛頭牌拓荒神器｜綜合選物商城

品牌展示名稱：牛頭牌拓荒神器  
GitHub Repository：MOCHA-JUSTIN/niutou-pioneer-store

## 目前內容

- `index.html`：響應式商城前台展示原型
- `admin/index.html`：商家管理後台介面原型（尚未具備登入或資料寫入能力）

## 本版已有

- 首頁、品牌導覽、分類入口
- 商品展示、分類篩選、前端搜尋
- 前端購物車與數量調整
- 會員登入介面示意
- 管理後台功能版面示意
- 基本 SEO 標題、描述與行動版版型

## 重要：尚未啟用的正式營運能力

這個 Repository 目前是純前端靜態展示網站。會員註冊、密碼驗證、資料庫、商品管理寫入、正式訂單、庫存扣減、金流、退款、物流、LINE 通知及銷售報表尚未串接。請勿將測試商品或購物車視為真實交易，不要輸入真實付款資料。

## GitHub Pages 部署

1. 開啟 Repository 的 **Settings → Pages**。
2. 在 **Build and deployment** 選擇 **Deploy from a branch**。
3. Branch 選擇 `main`，資料夾選擇 `/ (root))，儲存。
4. 等待 GitHub Pages 部署完成後，網址通常為：
   `https://mocha-justin.github.io/niutou-pioneer-store/`

後台展示頁路徑：
`https://mocha-justin.github.io/niutou-pioneer-store/admin/`

## 下一階段建議

1. 先確認品牌商標可用性，避免投入後才需要改名。
2. 設定正式網域及網站政策頁面。
3. 建立 Supabase 專案與資料表（商品、分類、會員、訂單、訂單明細、庫存異動、優惠券）。
4. 啟用 Supabase Auth、管理員角色與 Row Level Security。
5. 商品圖片使用受控 Storage bucket。
6. 建置安全後端（例如 Supabase Edge Functions）處理訂單、金流通知驗證、退款及物流 API；秘密金鑰不得放進前端或公開 Repository。
7. 完成測試付款、取消、退款、庫存競態、個資與備份測試後才正式營運。

## 品牌資產

目前暫用文字／符號識別。正式 Logo 由品牌方提供後再替換。
