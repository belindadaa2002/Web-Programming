# Belinda Huang - 個人專業網站

這是一個使用 HTML、CSS 和 TypeScript 建立的純前端個人專業網站，風格參考 Notion。

## 專案結構

```
professional/
├── index.html          # 主頁面
├── styles.css          # 樣式表
├── src/
│   └── app.ts          # TypeScript 源代碼
├── dist/
│   └── app.js          # 編譯後的 JavaScript
├── package.json        # 專案配置
├── tsconfig.json       # TypeScript 配置
└── README.md          # 說明文件
```

## 功能特色

- **Notion 風格設計**：簡潔優雅的界面設計
- **固定導航欄**：標題和導航連結固定在頁面頂部
- **單頁應用**：三個頁面（關於我、課程說明、寶藏筆記）在同一頁面中切換
- **響應式設計**：支援不同螢幕尺寸
- **預設頁面**：網站載入時預設顯示「關於我」頁面

## 安裝與使用

### 前置需求

- Node.js (建議 v16 或以上)
- Yarn 套件管理器

### 安裝步驟

1. 安裝依賴：
```bash
yarn install
```

2. 編譯 TypeScript：
```bash
yarn build
```

3. 開發模式（自動編譯）：
```bash
yarn dev
```

4. 開啟網站：
```bash
yarn start
```

或直接在瀏覽器中開啟 `index.html` 檔案。

## 開發說明

- 修改 `src/app.ts` 來更改 JavaScript 邏輯
- 修改 `styles.css` 來更改樣式
- 修改 `index.html` 來更改頁面結構
- 執行 `yarn build` 來編譯 TypeScript 到 `dist/app.js`

## Git 管理

專案已初始化 Git 倉庫並創建初始提交。

### 上傳到 GitHub

詳細步驟請參考 [GITHUB_DEPLOY.md](./GITHUB_DEPLOY.md)

**快速步驟：**

1. 在 GitHub 上創建新倉庫
2. 連接本地倉庫到 GitHub：
```bash
git remote add origin https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
git branch -M main
git push -u origin main
```

3. （可選）啟用 GitHub Pages 讓網站可以在網路上訪問

### 日常版本控制

```bash
# 添加所有更改
git add .

# 提交更改
git commit -m "你的提交訊息"

# 推送到 GitHub
git push
```
