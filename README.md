# 水家卫浴家居产品目录

这是一个专业的卫浴家居产品目录网站，专为经销商设计，支持产品浏览和管理功能。网站采用现代设计风格，提供直观的产品展示、搜索过滤以及产品上传功能。

## 技术栈

- React 18+
- TypeScript
- Tailwind CSS
- Vite
- React Router
- Framer Motion (动画效果)
- Sonner (通知组件)

## 功能特点

- 产品浏览与搜索
- 分类过滤
- 产品详情查看
- 产品图片和视频上传
- 深色/浅色模式切换
- 响应式设计，支持移动端和桌面端

## 本地开发

### 环境要求

- Node.js 16+
- pnpm 或 npm

### 安装依赖

```bash
pnpm install
# 或
npm install
```

### 启动开发服务器

```bash
pnpm dev
# 或
npm run dev
```

开发服务器将在 http://localhost:3000 启动

## 构建生产版本

```bash
pnpm build
# 或
npm run build
```

构建后的文件将生成在 `dist` 目录中

## 部署指南

以下是几种常见的部署方式，您可以根据自己的需求选择其中一种：

### 1. 使用 Vercel 部署

1. 注册并登录 [Vercel](https://vercel.com/)
2. 点击 "New Project"
3. 选择您的代码仓库
4. Vercel 会自动识别这是一个 Vite 项目并配置构建设置
5. 点击 "Deploy" 按钮
6. 部署完成后，您将获得一个可访问的域名（如 `your-project.vercel.app`）

### 2. 使用 Netlify 部署

1. 注册并登录 [Netlify](https://www.netlify.com/)
2. 点击 "Add new site" -> "Import an existing project"
3. 选择您的代码仓库
4. 在构建设置中，设置：
   - Build command: `pnpm build` 或 `npm run build`
   - Publish directory: `dist`
5. 点击 "Deploy site"
6. 部署完成后，您将获得一个可访问的域名

### 3. 使用 GitHub Pages 部署

1. 确保您的项目已推送到 GitHub 仓库
2. 在 `package.json` 中添加 `homepage` 字段：
   ```json
   "homepage": "https://your-username.github.io/your-repo-name"
   ```
3. 安装 `gh-pages` 包：
   ```bash
   pnpm add -D gh-pages
   # 或
   npm install --save-dev gh-pages
   ```
4. 在 `package.json` 中添加部署脚本：
   ```json
   "scripts": {
     "predeploy": "pnpm build",
     "deploy": "gh-pages -d dist"
   }
   ```
5. 运行部署命令：
   ```bash
   pnpm deploy
   # 或
   npm run deploy
   ```
6. 部署完成后，您的网站将可通过 `https://your-username.github.io/your-repo-name` 访问

## 使用说明

### 访问产品目录

打开部署后的网站，您可以浏览所有产品，使用搜索框搜索特定产品，或通过分类筛选产品。

### 登录管理后台

1. 点击右上角的 "登录" 按钮
2. 使用演示账号（demo@example.com / password）或您自己的账号登录
3. 登录后，您将获得上传新产品的权限

### 上传新产品

1. 登录后，点击导航栏中的 "上传产品"
2. 填写产品信息，包括名称、分类、价格、描述等
3. 添加产品规格
4. 上传产品图片和视频（支持拖放上传）
5. 点击 "提交产品" 按钮完成上传

## 注意事项

- 所有数据存储在浏览器的本地存储中，刷新页面后数据不会丢失
- 产品图片和视频使用模拟上传服务，实际部署时可能需要集成真实的文件存储服务
- 如需定制域名，可以在各托管平台的设置中配置自定义域名

## License

MIT