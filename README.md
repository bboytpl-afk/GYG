# 鋼翼 星球討伐戰

1945 式縱版空戰 × 動畫機甲：16 台機體、12 名駕駛員，討伐 3 星系 12 顆星球，挑戰佔滿畫面的超巨型首領。

**線上遊玩：https://bboytpl-afk.github.io/GYG/**

手機、電腦都能玩，進度存於瀏覽器（localStorage），可加入主畫面當 App 玩。

## 部署方式

GitHub Pages 選 `main` 分支、`/(root)` 即可上線。根目錄 `index.html` 是載入器，
遊戲程式與圖片以文字分片放在 `assets/app-*.txt`（圖片內嵌），載入時組裝執行；
`payload/` 是完整網站的 base64 備份（還原可得原始檔案，含 `og-image.jpg`）。
