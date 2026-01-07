# 上傳到 GitHub 的步驟指南

## 步驟 1: 在 GitHub 上創建新倉庫

1. 登入您的 GitHub 帳號
2. 點擊右上角的 **+** 號，選擇 **New repository**
3. 填寫倉庫資訊：
   - **Repository name**: `professional-website` (或您喜歡的名稱)
   - **Description**: Belinda Huang's professional website
   - **Visibility**: 選擇 Public 或 Private
   - **不要**勾選 "Initialize this repository with a README"（因為我們已經有文件了）
4. 點擊 **Create repository**

## 步驟 2: 連接本地倉庫到 GitHub

在終端機中執行以下命令（將 `YOUR_USERNAME` 替換為您的 GitHub 用戶名，`REPOSITORY_NAME` 替換為您創建的倉庫名稱）：

```bash
cd /Users/belinda/Desktop/Cursor/professional

# 添加遠程倉庫（替換成您的 GitHub 倉庫 URL）
git remote add origin https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git

# 或者使用 SSH（如果您已設置 SSH key）
# git remote add origin git@github.com:YOUR_USERNAME/REPOSITORY_NAME.git

# 推送代碼到 GitHub
git branch -M main
git push -u origin main
```

## 步驟 3: 使用 GitHub Pages 部署網站（可選）

如果您想讓網站可以在網路上訪問：

1. 在 GitHub 倉庫頁面，點擊 **Settings**
2. 在左側選單中找到 **Pages**
3. 在 **Source** 部分：
   - 選擇 **Deploy from a branch**
   - Branch 選擇 **main**
   - Folder 選擇 **/ (root)**
4. 點擊 **Save**
5. 幾分鐘後，您的網站將可以在 `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/` 訪問

## 快速命令參考

```bash
# 查看當前狀態
git status

# 添加所有更改
git add .

# 提交更改
git commit -m "您的提交訊息"

# 推送到 GitHub
git push

# 查看遠程倉庫
git remote -v
```

## 注意事項

- 圖片文件已經包含在倉庫中
- `node_modules` 和編譯產物已通過 `.gitignore` 排除
- 如果使用 GitHub Pages，確保 `index.html` 在根目錄（目前已經在根目錄）
