# 研途小站 · GitHub Pages 部署说明（PWA 版）

单文件静态网站 + PWA 安装，不需要后端、不需要构建。

## 部署步骤

1. 新建 GitHub 公开仓库（例如 `yan`）。
2. 把本文件夹里的全部文件传到仓库根目录（保留 `icons` 文件夹）：
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icons/`（桌面图标）
   - `.nojekyll`
   - `README.md`
3. 仓库 **Settings → Pages** → Source 选 `Deploy from a branch` → Branch 选 `main`，目录 `/ (root)` → Save。
4. 等 1–3 分钟，打开 `https://你的用户名.github.io/yan/`。

## 放到手机桌面（PWA）

- **安卓（Chrome / 夸克 / 手机浏览器）**：打开网站 → 右上角菜单 →「安装应用」或「添加到主屏幕」，桌面就会多一个猫猫图标，从桌面打开是全屏 App 样式。
- **iPhone（Safari）**：打开网站 → 分享按钮 →「添加到主屏幕」。
- **电脑（Chrome / Edge）**：地址栏右侧的安装图标，或菜单 →「安装 研途小站」。

## 说明

- 页面必须走 HTTPS 才能装到桌面，GitHub Pages 自带 HTTPS。
- 断网也能打开页面（Service Worker 缓存了壳）；导入 PDF/Excel 和 AI 调用需要联网。
- 数据（记录、日程、学习、课表、主题、单词状态）保存在当前浏览器的本地存储中，不会上传。
