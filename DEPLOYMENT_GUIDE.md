# 卫浴家居产品目录网站部署指南

本指南将帮助您将卫浴家居产品目录网站部署到互联网上，让您的经销商可以通过网址直接访问。

## 部署前的准备工作

1. 确保您已经安装了以下工具：
   - [Node.js](https://nodejs.org/) (v16 或更高版本)
   - [npm](https://www.npmjs.com/) 或 [pnpm](https://pnpm.io/) (本项目推荐使用pnpm)

2. 在部署前，先在本地测试网站是否能正常运行：
   ```bash
   # 安装依赖
   pnpm install
   
   # 运行开发服务器
   pnpm dev
   ```
   
   打开浏览器访问 `http://localhost:3000`，确认网站功能正常。

3. 构建生产版本：
   ```bash
   pnpm build
   ```
   
   这将在 `dist` 目录下生成生产版本的文件。

## 部署选项

### 选项 1：使用 Vercel 部署（推荐）

Vercel 是一个简单、免费的部署平台，特别适合 React 应用。

1. 访问 [Vercel](https://vercel.com/) 并注册账号
2. 点击 "New Project" 按钮
3. 选择 "Import Git Repository"
4. 连接您的 GitHub/GitLab/Bitbucket 账号
5. 选择包含本项目代码的仓库
6. 在 "Configure Project" 页面，保持默认设置，点击 "Deploy"
7. 部署完成后，Vercel 会提供一个可访问的域名（例如：your-project.vercel.app）

### 选项 2：使用 Netlify 部署

Netlify 也是一个流行的静态网站托管平台。

1. 访问 [Netlify](https://www.netlify.com/) 并注册账号
2. 点击 "New site from Git" 按钮
3. 连接您的 GitHub/GitLab/Bitbucket 账号
4. 选择包含本项目代码的仓库
5. 在部署设置中：
   - Build command: `pnpm build`
   - Publish directory: `dist`
6. 点击 "Deploy site"
7. 部署完成后，Netlify 会提供一个可访问的域名

### 选项 3：使用 GitHub Pages 部署

如果您使用 GitHub，可以直接使用 GitHub Pages 部署。

1. 确保您的项目已经推送到 GitHub 仓库
2. 在项目根目录创建一个 `gh-pages` 分支
3. 安装 `gh-pages` 包：
   ```bash
   pnpm add -D gh-pages
   ```
4. 在 `package.json` 中添加以下脚本：
   ```json
   "scripts": {
     "deploy": "gh-pages -d dist"
   }
   ```
5. 运行部署命令：
   ```bash
   pnpm build && pnpm deploy
   ```
6. 部署完成后，您的网站将可以通过 `https://your-username.github.io/your-repository-name` 访问

## 自定义域名设置

如果您有自己的域名，可以将其绑定到部署的网站上：

1. **Vercel**: 在项目设置的 "Domains" 选项卡中添加您的域名
2. **Netlify**: 在项目设置的 "Domain management" 中添加您的域名
3. **GitHub Pages**: 在仓库设置的 "Pages" 部分配置自定义域

## 部署后的验证

部署完成后，打开浏览器访问提供的域名，确保：
1. 网站能够正常加载
2. 产品列表能够正确显示
3. 登录功能正常工作
4. 上传产品功能正常（需要先登录）

## 常见问题及解决方案

1. **部署失败，显示缺少依赖**
   - 确保 `package.json` 中包含了所有必要的依赖
   - 尝试删除 `pnpm-lock.yaml` 文件，重新安装依赖后再部署

2. **网站加载后样式不正确**
   - 检查 Tailwind CSS 的配置是否正确
   - 确保 `index.html` 中正确引用了 CSS 文件

3. **产品数据不显示**
   - 本项目使用 localStorage 存储数据，首次访问时会使用模拟数据
   - 登录后可以通过上传功能添加新的产品数据

4. **图片显示不出来**
   - 检查图片链接是否正确
   - 确保图片文件已经正确上传

如果您在部署过程中遇到其他问题，可以参考各个平台的官方文档，或者在相关技术社区寻求帮助。