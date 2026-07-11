# 每日口條主題抽籤器（GitHub Pages 版）

這是一個不需後端或資料庫的手機優先網頁工具。抽籤結果與練習紀錄都儲存在使用者目前瀏覽器的本機儲存空間（localStorage）。

## 放到 GitHub Pages

1. 在 GitHub Pages 網站的 repository 根目錄新增資料夾 `speaking-lottery`。
2. 將本資料夾內的 `index.html`、`style.css`、`app.js` 全部上傳至該資料夾。
3. 網頁網址會是：

   `https://owenwuwu.github.io/speaking-lottery/`

## 自訂題庫

打開 `app.js`，修改最上方的 `topics`、`audiences`、`styles`、`constraints`、`durations` 陣列即可。每個陣列新增一個文字項目，就會加入抽籤範圍。

## 注意事項

- 練習紀錄只存在目前的瀏覽器與裝置；更換手機、清除瀏覽資料或使用無痕模式時，不會保留。
- 這個版本適合 GitHub Pages 的靜態網站，不需要安裝套件。
