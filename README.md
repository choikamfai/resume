# 個人履歷網站

這是一個可直接上線的靜態履歷頁面。

## 本地預覽

直接雙擊 `index.html` 開啟，或使用任何本地伺服器工具預覽。

## 部署方式（推薦）

### 1) GitHub Pages

1. 建立 GitHub repository（例如：`resume`）
2. 上傳 `index.html`、`styles.css`、`README.md`
3. 到 repository 的 **Settings > Pages**
4. Source 選擇 `Deploy from a branch`
5. Branch 選 `main` + `/root`
6. 儲存後等待 1~3 分鐘即可取得公開網址

### 2) Vercel

1. 到 [https://vercel.com](https://vercel.com)
2. 匯入你的 GitHub repository
3. Framework 選 `Other`（靜態網站）
4. 直接 Deploy，完成後會得到公開網址

## 客製化建議

- 改手機、信箱：編輯 `index.html` 裡的 `tel:` 與 `mailto:`
- 改配色：編輯 `styles.css` 裡的 `:root` 色彩變數
- 加入作品連結：在「項目經歷」中新增 `<a>` 連結即可
