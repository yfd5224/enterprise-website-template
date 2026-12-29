# 企业官网模板

[English](README.md) | **简体中文**

基于 Next.js 和 Tailwind CSS 构建的现代化企业官网模板，支持静态页面生成（SSG）。

## 技术栈

- **前端框架**: Next.js 15（Pages Router，静态导出）
- **样式方案**: Tailwind CSS 3.4
- **UI 组件**: 基于 Tailwind CSS、Heroicons 与 React Icons 的自定义组件
- **类型系统**: TypeScript
- **代码规范**: ESLint

## 功能特点

- 📱 响应式设计，完美适配各种设备
- 🎨 现代化 UI 设计，使用 Tailwind CSS 构建
- 🚀 静态页面生成（SSG），优秀的性能表现
- 🔍 SEO 友好
- 💻 TypeScript 支持，提供完整的类型定义

## 页面列表

- 🏠 首页 (`/`)
- 📄 关于我们 (`/about`)
- 🛠️ 服务介绍 (`/services`)
- 📊 案例研究 (`/case-studies`)
- 📝 博客 (`/blog`)
- 👥 团队介绍 (`/team`)
- 💼 职位列表 (`/careers`)
- 💰 定价方案 (`/pricing`)
- 📞 联系我们 (`/contact`)
- 🚀 快速开始 (`/get-started`)
- 🧩 UI 区块示例 (`/blocks`)

## 快速开始

1. **克隆项目**

   ```bash
   git clone https://github.com/yfd5224/enterprise-website-template.git
   cd enterprise-website-template
   ```

2. **安装依赖**

   ```bash
   npm install
   # 或
   yarn install
   ```

3. **启动开发服务器**

   ```bash
   npm run dev
   # 或
   yarn dev
   ```

4. **构建生产版本**

   ```bash
   npm run build
   # 或
   yarn build
   ```

5. **预览生产构建**

   ```bash
   npm start
   ```

## 结合 CMS（可选）

项目提供了结合 Contentful CMS 的脚本，可以将 Contentful 上的博客数据拉取到 Markdown。

本项目提供了数据结构，可以直接[导入](https://www.contentful.com/developers/docs/tutorials/cli/import-and-export/)到 Contentful：

`contentful space import --content-file contentful/data/contentful-export-data.json --space-id ${your-space-id}`

在本地配置环境变量：

```text
CONTENTFUL_SPACE_ID=Contentful 空间 ID
CONTENTFUL_DELIVERY_TOKEN=Contentful API 密钥
CONTENTFUL_PREVIEW_TOKEN=Contentful 预览密钥
DEV=true
```

以上环境变量的获取方式参考 [Contentful 认证文档](https://www.contentful.com/developers/docs/references/authentication/)。

再执行 `npm run dev` 即可预览到 Contentful 数据了。

## 项目结构

```text
├── public/          # 静态资源
├── src/
│   ├── components/  # 组件
│   │   ├── cards/   # 卡片组件
│   │   ├── layouts/ # 布局组件
│   │   └── ui/      # UI 组件
│   ├── config/      # 配置文件
│   ├── pages/       # 页面
│   └── styles/      # 样式文件
├── content/         # 博客 Markdown 内容
├── contentful/      # 可选的 Contentful CMS 导入脚本
├── eslint.config.mjs    # ESLint 配置
├── next.config.ts       # Next.js 配置
└── tailwind.config.js   # Tailwind 配置
```

## 配置文件说明

项目使用了多个配置文件来管理数据：

- `src/config/articles.ts`: 博客文章数据
- `src/config/careers.ts`: 职位信息
- `src/config/case-studies.ts`: 案例研究数据
- `src/config/get-started.ts`: 快速入门指南
- `src/config/team.ts`: 团队成员信息
- `src/config/pricing.ts`: 定价方案
- `src/config/navigation.ts`: 导航链接

## 开发指南

### 组件开发规范

1. 所有组件使用 TypeScript 开发
2. 组件命名采用 PascalCase
3. 确保添加适当的 Props 类型定义
4. 遵循项目既定的样式规范

### 样式开发规范

1. 优先使用 Tailwind CSS 类名
2. 遵循响应式设计原则
3. 保持颜色和间距的一致性

### 页面开发规范

1. 使用 MainLayout 组件作为页面布局
2. 实现适当的 SEO 优化
3. 确保页面的响应式表现

## 部署说明

项目使用静态页面生成（SSG），可以部署到任何静态托管服务：

1. 构建项目：

   ```bash
   npm run build
   ```

2. 生成的静态文件位于 `out` 目录

3. 将 `out` 目录部署到您的托管服务

## 贡献指南

1. Fork 项目
2. 创建特性分支
3. 提交更改
4. 推送到分支
5. 创建 Pull Request

## 许可证

[MIT License](LICENSE)

## 来源说明

本项目基于 EdgeOne Pages 企业官网模板，遵循 MIT 许可证发布。
