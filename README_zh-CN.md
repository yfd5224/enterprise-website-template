<div align="center">

<img src="./public/readme-avatar.png" alt="企业官网模板" width="128" height="128" />

# 企业官网模板

**基于 Next.js 与 Tailwind CSS 的现代化企业官网模板，支持静态导出。**

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15.5.29-black?logo=nextdotjs" alt="Next.js 15">
  <img src="https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-5.3-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#about">项目说明</a> •
  <a href="#features">功能特性</a> •
  <a href="#preview">页面预览</a> •
  <a href="#quick-start">快速开始</a> •
  <a href="#structure">项目结构</a> •
  <a href="#configuration">配置说明</a> •
  <a href="#deployment">部署</a>
</p>

</div>

---

<a id="about"></a>

## 📝 项目说明

企业官网模板是一个面向企业官网场景的 Next.js 起步模板。项目使用 Pages Router 和静态导出，配合 Tailwind CSS 与配置驱动的内容模型，既可以快速替换成自己的品牌内容，也可以直接作为静态网站部署。

模板覆盖了企业官网常见页面：公司介绍、服务、案例研究、博客、团队、招聘、定价、联系我们和可复用的 UI 区块。博客内容既支持本地 Markdown，也支持从 Contentful 同步。

> [!NOTE]
> 项目最终生成 `out/` 静态目录，可部署到 GitHub Pages、Vercel、Netlify、Cloudflare Pages、EdgeOne Pages 或任意静态文件服务器。

---

<a id="features"></a>

## ✨ 功能特性

| 模块 | 能力 |
| --- | --- |
| 框架 | Next.js 15 Pages Router，`output: "export"` 静态生成 |
| 样式 | Tailwind CSS 3.4、统一主题配置和响应式布局 |
| 组件 | 自定义卡片、导航、Hero、定价、招聘、团队和表单组件 |
| 页面 | 公司、服务、案例、博客、团队、招聘、定价、联系和 UI 区块 |
| 内容 | Markdown 博客与 frontmatter，可选 Contentful 同步 |
| 导航 | 集中式站点配置、导航和页脚 |
| SEO | 页面标题、描述和静态页面元信息 |
| UI 区块 | 可复用区块示例，方便组合新的企业官网内容 |
| 类型 | 页面、组件和配置均使用 TypeScript |
| 质量检查 | ESLint 和生产构建检查 |

---

<a id="preview"></a>

## 🖼️ 页面预览

仓库内置了演示图片，正式使用时可以直接替换为自己的品牌素材。

| 案例展示 | UI 区块 |
| --- | --- |
| [![案例展示画面](./public/case-study-2.png)](./public/case-study-2.png) | [![UI 区块示意图](./public/case-study-3.png)](./public/case-study-3.png) |

---

## 🧱 技术栈

| 层级 | 技术 |
| --- | --- |
| 框架 | Next.js 15.5.29 |
| UI 运行时 | React 18.2 |
| 语言 | TypeScript 5.3 |
| 样式 | Tailwind CSS 3.4 |
| UI 基础组件 | Headless UI、Heroicons、React Icons |
| 内容 | Markdown + gray-matter + remark；可选 Contentful |
| 静态服务 | `serve out` |
| 代码规范 | ESLint 9 + `eslint-config-next` |

---

<a id="quick-start"></a>

## 🚀 快速开始

### 环境要求

- Node.js 18.18+（建议使用当前 LTS）
- npm

### 安装与启动

```bash
git clone https://github.com/yfd5224/enterprise-website-template.git
cd enterprise-website-template
npm ci
npm run dev
```

打开 `http://localhost:3000`。

### 构建与预览

```bash
npm run build
npm start
```

`npm run build` 会生成 `out/` 静态目录。

### 代码检查

```bash
npm run lint
```

---

<a id="structure"></a>

## 📂 项目结构

```text
enterprise-website-template/
├── public/                 # 静态图片、图标和演示素材
├── content/
│   └── blog/               # Markdown 博客文章
├── contentful/             # 可选的 Contentful 导入和拉取脚本
├── src/
│   ├── components/         # 公共 UI、卡片、布局和表单组件
│   ├── config/             # 导航、定价、招聘、团队和文章配置
│   ├── pages/              # Next.js Pages Router 页面
│   ├── styles/             # 全局样式
│   └── utils/              # Markdown 和内容工具
├── next.config.ts          # 静态导出配置
├── tailwind.config.js      # Tailwind 主题配置
└── LICENSE                 # MIT License
```

---

<a id="configuration"></a>

## ⚙️ 配置说明

页面内容和组件保持分离，常见内容集中在下列配置文件：

| 文件 | 用途 |
| --- | --- |
| `src/config/navigation.ts` | 主导航和站点信息 |
| `src/config/articles.ts` | 博客文章元数据 |
| `src/config/careers.ts` | 招聘职位 |
| `src/config/case-studies.ts` | 案例研究 |
| `src/config/features.ts` | 功能区块 |
| `src/config/get-started.ts` | 快速开始内容 |
| `src/config/offices.ts` | 办公地点信息 |
| `src/config/pricing.ts` | 定价方案 |
| `src/config/team.ts` | 团队成员 |
| `src/config/testimonials.ts` | 客户评价 |

### 可选的 Contentful 集成

项目包含 Contentful 导出示例和拉取脚本。启用同步时，在 `.env.local` 中配置：

```env
CONTENTFUL_SPACE_ID=your-contentful-space-id
CONTENTFUL_DELIVERY_TOKEN=your-contentful-delivery-token
CONTENTFUL_PREVIEW_TOKEN=your-contentful-preview-token
DEV=true
```

没有配置 Contentful 环境变量时，启动前的脚本会跳过远程拉取，直接使用本地 Markdown 内容。

也可以先把仓库内的示例数据导入 Contentful：

```bash
contentful space import \
  --content-file contentful/data/contentful-export-data.json \
  --space-id your-space-id
```

---

<a id="deployment"></a>

## ☁️ 部署

`next.config.ts` 已配置静态导出，部署时只需要上传构建生成的 `out/` 目录。

```bash
npm run build
```

可以将 `out/` 部署到任意静态托管平台：

- GitHub Pages
- Vercel
- Netlify
- Cloudflare Pages
- EdgeOne Pages
- 任意 Nginx 或静态文件服务器

---

## 🛠️ 开发约定

- 组件使用 TypeScript 和 PascalCase 命名。
- 优先使用 Tailwind 工具类和统一的主题变量。
- 页面内容放在 `src/config/` 或 `content/`，不要混入组件逻辑。
- 页面结构统一使用 `MainLayout`。
- 提交前执行 `npm run lint` 和 `npm run build`。

---

## 📜 许可证与来源

- 模板代码采用 [MIT License](./LICENSE)。
- 本项目基于 EdgeOne Pages 企业官网模板整理。
- 仓库中的演示图片和内容用于模板展示，正式上线前请替换为实际品牌素材。

---

<div align="center">

### Enterprise Website Template

**Next.js · TypeScript · Tailwind CSS · Static Export**

</div>
