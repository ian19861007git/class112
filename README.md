# 市大同112班｜班級網頁

網址：https://class112.pages.dev/

網站放在 Cloudflare Pages（免費），推上 main 就自動更新。舊網址（GitHub Pages）開啟時會自動轉到新網址。

班級官方帳號的網頁（佈告欄、課表、作業考試、有話要說、班費、相簿、選位、小天使…）都從這裡打開。

## 這個專案放什麼

只有一個載入頁 `index.html`：打開時向班級官方帳號的 Google Apps Script 抓網頁內容（JSON）再顯示出來。
直接打開 Apps Script 網址時，Google 會在最上面加一行「這個應用程式是由 Google Apps Script 的使用者建立」；
從這裡打開就不會出現，也少了 Google 那層外框，開得比較快。

**這裡沒有任何金鑰、名單或個人資料**，所以可以公開。網址後面的參數（頁面、權杖、金鑰）原樣交給 Apps Script 驗證。

例：`/?page=board`（佈告欄）、`/?page=tt`（課表）、`/?page=hw`（作業考試）

## 費用

0 元：Cloudflare Pages（免費方案）、Google Apps Script（免費額度內）。
