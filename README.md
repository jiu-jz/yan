# 研途小站 · GitHub Pages 部署说明

单文件静态网站，不需要后端、不需要构建。

## 部署步骤

1. 在 GitHub 新建一个公开仓库（例如 `yantu-site`）。
2. 把本文件夹里的全部文件上传到仓库根目录：
   - `index.html`（网站本体，必须叫这个名字）
   - `.nojekyll`（空文件）
   - `README.md`
3. 打开仓库的 **Settings → Pages**。
4. **Source** 选 `Deploy from a branch`，**Branch** 选 `main`，目录选 `/ (root)`，点 Save。
5. 等 1–3 分钟，访问 `https://你的用户名.github.io/仓库名/`。

## 功能说明

- 今日 / 记事 / 日程 / 背单词 / 课表 / 学习 六大板块
- 课表：支持导入学校导出的课表 PDF（浏览器内用 pdf.js 解析）
- 考试：支持导入考试安排 Excel（.xlsx / .xls，用 SheetJS 解析）
- 设置（右上角）：填写 DeepSeek API Key、切换 16 套主题配色
- 课表背景：从手机相册选图，磨砂玻璃强度可调
- 数据（记事、日程、学习计划、课表、考试、主题、单词状态）都保存在当前浏览器的 localStorage / IndexedDB 里，不联网同步
- 导入 PDF / Excel 和 AI 调用需要联网；不联网时页面本身仍可正常使用

## 注意事项

- API Key 只保存在本地浏览器；直接在浏览器调用 DeepSeek 可能受跨域限制，如失败可在设置里把接口地址改成自己的代理地址
- 换手机 / 清除浏览器数据会丢失本地数据
