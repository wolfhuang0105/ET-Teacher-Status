# ETalking Teacher StatusMap v1.0.0

## 檔案清單

```
你的 repo/
├── index.html       ← 網站本體（前端）
├── config.json      ← GAS 連線設定（不要 commit！）
├── .gitignore       ← 加入 config.json
└── Code.gs          ← GAS 後端程式碼（部署到 Apps Script）
```

## 部署

### 1. GAS 後端
- 新增 Apps Script 專案
- 貼上 `Code.gs` 內容
- 改 `SHARED_SECRET` 為自己的隨機字串
- 部署 → 網頁應用程式 → 執行身分「我」、存取「任何人」
- 拿到 Web App URL

### 2. 前端
- 把 `index.html` 放到任何靜態網站（GitHub Pages / 本機）
- 同層放 `config.json`：
```json
{
  "url": "https://script.google.com/macros/s/.../exec",
  "secret": "你的 SHARED_SECRET"
}
```
- 打開網站，自動載入

### 3. GitHub Pages 注意
- `config.json` 包含密鑰，不可 commit 到公開 repo！
- 在 `.gitignore` 加入：
```
config.json
```
- 部署時手動上傳，或用 GitHub Actions secrets 動態產生

## 版本歷史
- v1.0.0 — 第一個可用版本：老師清單 + 日曆 + 推薦引擎 + 影片管理 + 學員回饋
