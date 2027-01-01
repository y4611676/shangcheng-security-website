# 上誠通訊監視官網

一個現代化、響應式的公司形象網站，專為「上誠通訊監視」打造。採用 Next.js 14 + Tailwind CSS 構建，支援靜態導出並可部署至 GitHub Pages。

[上誠通訊監視](https://shangchengsecurity.com/)

## 🎯 專案特色

- ✨ **現代化設計**：採用深藍色調與漸層效果，展現專業與科技感
- 📱 **完全響應式**：完美支援桌機、平板、手機等各種裝置
- 🚀 **高效能**：使用 Next.js 14 App Router，靜態導出優化載入速度
- 🎨 **Tailwind CSS**：原子化 CSS 框架，易於維護與客製化
- 🔍 **SEO 優化**：完整的 Meta 標籤、Open Graph 與 robots.txt
- 💫 **流暢動畫**：柔和的 hover 效果與過場動畫
- 📞 **浮動聯絡按鈕**：固定底部浮動按鈕，提升轉換率

## 🎨 設計系統

### 配色方案
- **主色 (Primary)**：`#1E2A5E` - 深藍色，代表專業與信任
- **副色 (Secondary)**：`#EEF1F7` - 淺藍灰，提供柔和背景
- **強調色 (Accent)**：`#A7B5FF` - 淡紫色，突顯重要元素

### 字體
- Noto Sans TC（繁體中文）
- Inter（英文與數字）

## 📄 頁面架構

1. **首頁 Hero 區塊**
   - 公司標語與服務簡介
   - 行動呼籲按鈕
   - 信任指標展示

2. **三大核心優勢**
   - AI 智慧偵測
   - 高畫質夜視
   - 雲端儲存方案

3. **施工項目**
   - 8 大服務項目卡片展示
   - 網路工程、廣播系統、保全系統等

4. **聯絡我們**
   - 公司資訊與營業時間
   - 電話、LINE、Email、地址
   - 快速聯絡按鈕

5. **浮動元件**
   - 固定諮詢按鈕
   - 回到頂部按鈕
   - 手機版快速撥號與 LINE

## 🛠️ 技術架構

- **框架**：Next.js 14 (App Router)
- **語言**：TypeScript
- **樣式**：Tailwind CSS 3.3
- **部署**：靜態導出 (Static Export)

## 📦 安裝與使用

### 環境需求
- Node.js 20（LTS）或更高版本
- npm 套件管理工具

### 安裝步驟

1. **Clone 專案**
```bash
git clone https://github.com/y4611676/shangcheng-security-website.git
cd shangcheng-security-website
```

2. **安裝依賴套件**
```bash
npm ci
```

3. **啟動開發伺服器**
```bash
npm run dev
```

4. **開啟瀏覽器**
前往 [http://localhost:3000](http://localhost:3000) 查看網站

5. **本機檢查**
```bash
npm run lint
npm run build
```

建置完成後，靜態檔案會輸出到 `out/` 目錄。

## 📤 部署到 GitHub Pages

本站使用自訂網域 `https://shangchengsecurity.com/`，並以 GitHub Actions 自動部署。

**正式上線方式：將變更以一般 `git push` 推送到 `main` 分支。** 推送後，`.github/workflows/deploy.yml` 會自動安裝依賴、執行 `npm run build`，並把 `out/` 部署到 GitHub Pages。請使用一般推送，不要使用強制推送。

### 首次設定（僅需一次）

1. 確認遠端倉庫為 `https://github.com/y4611676/shangcheng-security-website.git`
2. 前往 Repository → **Settings** → **Pages**
3. **Source** 選擇 **GitHub Actions**
4. 之後每次更新網站，只需：

```bash
git add .
git commit -m "更新說明"
git push origin main
```

5. 可在倉庫的 **Actions** 分頁查看建置與部署進度。網站會發布在 [https://shangchengsecurity.com/](https://shangchengsecurity.com/)。

### 本機預覽靜態檔

```bash
npm run build
npm run serve
```

## 🔧 客製化設定

### 修改顏色主題
編輯 `tailwind.config.js`：
```javascript
colors: {
  primary: '#1E2A5E',    // 主色
  secondary: '#EEF1F7',  // 副色
  accent: '#A7B5FF',     // 強調色
}
```

### 修改聯絡資訊
電話、LINE、Email、地址與營業時間定義在 `lib/constants.ts`。畫面上的聯絡區塊會讀取這些常數。

### 修改服務項目
編輯 `components/Services.tsx` 中的 `services` 陣列。

### 修改 SEO 資訊
編輯 `app/layout.tsx` 中的 `metadata` 物件與結構化資料。

## 📝 專案結構

```
shangcheng-security-website/
├── app/
│   ├── globals.css          # 全局樣式
│   ├── layout.tsx           # 根佈局與 SEO 設定
│   └── page.tsx             # 首頁
├── components/
│   ├── Navbar.tsx           # 導覽列
│   ├── Hero.tsx             # Hero 區塊
│   ├── Advantages.tsx       # 三大核心優勢
│   ├── Services.tsx         # 施工項目
│   ├── Contact.tsx          # 聯絡我們
│   └── FloatingButton.tsx   # 浮動按鈕
├── lib/
│   └── constants.ts         # 聯絡資訊與營業時間
├── public/
│   ├── robots.txt           # SEO robots 設定
│   ├── sitemap.xml          # 網站地圖
│   └── .nojekyll            # GitHub Pages 設定
├── .github/workflows/
│   └── deploy.yml           # 推送到 main 後自動部署
├── next.config.js           # Next.js 設定
├── tailwind.config.js       # Tailwind CSS 設定
├── tsconfig.json            # TypeScript 設定
└── package.json             # 專案依賴
```

## 🌐 瀏覽器支援

- Chrome（最新版）
- Firefox（最新版）
- Safari（最新版）
- Edge（最新版）
- iOS Safari 12+
- Android Chrome

## 📞 聯絡資訊

聯絡電話、LINE、Email、地址與營業時間請以 `lib/constants.ts` 為準。

## 📄 授權

© 2025 上誠通訊監視 版權所有

---

**Built with ❤️ using Next.js & Tailwind CSS**
