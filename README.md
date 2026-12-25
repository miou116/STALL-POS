# STALL POS ♡ v1.0

淡粉白色 iPad 優先擺攤收銀及記帳系統。

## v1.0 功能
- 每場擺攤獨立活動及獨立貨幣（MOP/HKD/JPY/CNY/TWD/USD/EUR）
- 商品新增、編輯、刪除、分類、圖片及售價
- 購物車、折扣及多付款方式混合付款
- 現金實收及找續計算
- 已完成訂單修改、全額退款（保留退款狀態）
- 每日結算、支出、付款方式統計
- PDF 收據／報表（使用瀏覽器列印，可選「儲存為 PDF」）
- Excel .xlsx 本機產生，不依賴 Excel CDN 或網絡
- IndexedDB 本機保存、JSON 備份及還原
- iPad 橫向優先，亦支援直向及手機尺寸

## GitHub Pages
1. 建立 GitHub repository。
2. 上載 `index.html`、`manifest.json`、`sw.js` 至根目錄。
3. Settings → Pages → Deploy from a branch。
4. 選擇 `main`、`/(root)` 並儲存。
5. 用 iPad Safari 開啟 Pages 網址，可加入主畫面。

## 資料安全
交易資料儲存在該裝置瀏覽器 IndexedDB，不會自動跨裝置同步。請定期使用「備份」下載 JSON。清除 Safari 網站資料或更換裝置前，先備份。

## 備註
每日結算會建立當日快照；同一日期只允許結算一次。訂單退款目前支援全額退款，退款會保留原訂單並在報表扣除。PDF 由瀏覽器列印視窗輸出。


## 最新介面更新
- 付款金額輸入使用 iPad 小數數字鍵盤（decimal input）。
- 活動列及報表操作按鈕保持單行排列，可橫向滑動查看。
- 新增「管理活動」：可修改活動名稱／貨幣及刪除活動；至少保留一個活動，刪除前會確認。
- 更新 Service Worker 快取版本；網頁標題仍維持 STALL POS ♡ v1.0。


## Cloud shared-event links
This build connects to the configured Supabase project using the publishable key.
In the POS, select the event and tap **分享同步** to create/copy a private event link.
Anyone with that link can operate the shared event. Shared event data is loaded from
Supabase and refreshed on a short polling interval; local IndexedDB remains available
for non-shared/local work. Revoke a link by running the matching
`stall_pos_revoke_share` RPC with its token (the token is in the URL fragment after
`#share=`). Keep the link private.


## Version 2.0
This release updates the displayed app version to v2.0 and adds deletion controls for individual expense records.


v2.2 新增：交易紀錄可永久刪除（包括已退款交易）。刪除前會要求確認；刪除後會同步至分享活動雲端資料。
