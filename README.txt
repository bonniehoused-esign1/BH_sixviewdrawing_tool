商品六面圖工具｜PWA 安裝版

內容
- index.html：工具首頁
- manifest.webmanifest：PWA 安裝設定
- sw.js：離線快取
- icon-192.png / icon-512.png：App 圖示
- icon-maskable-512.png：Android maskable 圖示
- apple-touch-icon.png：iPhone 主畫面圖示

部署
1. 將 ZIP 解壓縮。
2. 把裡面的所有檔案（不要只上傳 index.html）放到同一個網站資料夾根目錄。
3. 部署到支援 HTTPS 的靜態網站空間。
4. 用 iPhone 的 Safari 開啟 HTTPS 網址。
5. 點分享按鈕 →「加入主畫面」→「加入」。

重要
- PWA 必須透過 HTTPS（或 localhost）提供服務；直接從 ZIP 或 file:// 開啟不能完成安裝。
- iPhone 請使用 Safari 的「加入主畫面」。
- 商品照片與草稿目前保存在各裝置的瀏覽器本機資料庫，不會自動跨裝置同步。
- 相機功能需要網站 HTTPS 權限。
- 本版尚未加入雲端同步、帳號登入、同事權限與 AI 去背。
- 上線前請先用測試商品確認流程；尚未完成公司資料存取控管，不建議放入機密商品資料。
