# 鋼翼 星球討伐戰

1945 式縱版空戰 × 動畫機甲：16 台機體、12 名駕駛員，討伐 3 星系 12 顆星球，挑戰佔滿畫面的超巨型首領。

**線上遊玩：https://bboytpl-afk.github.io/GYG/**

手機、電腦都能玩，進度存於瀏覽器（localStorage），可加入主畫面當 App 玩。

## 部署方式

網站檔案（`index.html`、`assets/`、圖片）以 base64 文字分片放在 `payload/`，
推送後由 `.github/workflows/deploy.yml` 還原成真實檔案、提交回 `main` 根目錄，
並部署到 GitHub Pages。
