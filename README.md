# 个人页面部署指南

## 项目介绍

这是广东科学技术职业学院商学院商务数据分析与应用专业老师操龙国的个人页面，包含个人信息、课程列表和联系方式。

## 技术栈

- HTML5 + CSS3 + JavaScript
- Tailwind CSS v3 (通过CDN)
- Font Awesome (通过CDN)
- 纯静态页面，无需后端

## 部署到Cloudflare Pages

### 步骤1: 准备代码

1. 将本项目的所有文件（主要是 `index.html`）上传到一个GitHub仓库或其他支持的版本控制系统。

### 步骤2: 创建Cloudflare Pages项目

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 点击左侧菜单中的 "Pages"
3. 点击 "Create a project"
4. 选择你的代码仓库
5. 配置构建设置：
   - **Production branch**: 选择你的主分支（如 `main` 或 `master`）
   - **Build command**: 留空（因为是纯静态页面）
   - **Build output directory**: 留空（默认为根目录）
   - **Root directory**: 留空（默认为根目录）
6. 点击 "Save and Deploy"

### 步骤3: 访问你的页面

部署完成后，Cloudflare Pages会为你生成一个URL，类似于 `your-project.pages.dev`。你可以通过这个URL访问你的个人页面。

### 步骤4: 自定义域名（可选）

如果你有自己的域名，可以在Cloudflare Pages项目设置中添加自定义域名。

## 页面结构

- **首页** (`index.html`): 包含个人信息、课程列表和联系方式

## 后续更新

如需添加或修改课程内容，只需编辑 `index.html` 文件中的课程卡片部分即可。