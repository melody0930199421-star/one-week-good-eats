# 一週好好吃｜大學生省錢食譜規劃

為忙碌的大學生設計的一週食譜規劃網頁。依每週餐費預算與可用鍋具，安排七天料理，並可展開查看材料、步驟與小撇步。

## 功能

- 設定每週預算（NT$350–10,000）
- 選擇平底鍋、湯鍋、電鍋、微波爐、快煮壺或免開火
- 自動規劃七日菜單，顯示估算總花費、平均每餐費用與預算餘額
- 查看每道料理的食材、做法與烹飪提示
- 支援手機與桌面版畫面

## 使用方式

直接用瀏覽器開啟 [`index.html`](./index.html)，調整預算和鍋具後，按「幫我規劃一週菜單」。不需要安裝套件或建置工具。

## 部署到 GitHub Pages

專案已包含 `.github/workflows/pages.yml`，可透過 GitHub Actions 部署：

1. 開啟此專案的 **Settings → Pages**。
2. 在 **Build and deployment** 的 **Source** 選擇 **GitHub Actions**。
3. 前往 **Actions → Deploy static site to GitHub Pages**，手動執行工作流程；之後推送到 `main` 會自動重新部署。

部署完成後，網站網址為：<https://melody0930199421-star.github.io/one-week-good-eats/>。

## 注意事項

食材價格為每人份估算，會依季節、地區與購買通路而不同；食譜與規劃結果僅供飲食靈感參考。