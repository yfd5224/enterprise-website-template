<div align="center">

<img src="./public/readme-avatar.png" alt="Enterprise Website Template" width="128" height="128" />

# Enterprise Website Template

**A modern, static-ready corporate website template built with Next.js and Tailwind CSS.**

<p align="center">
  <strong>English</strong> | <a href="./README_zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15.5.29-black?logo=nextdotjs" alt="Next.js 15">
  <img src="https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-5.3-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#about">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#preview">Preview</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#structure">Structure</a> •
  <a href="#configuration">Configuration</a> •
  <a href="#deployment">Deployment</a>
</p>

</div>

---

<a id="about"></a>

## 📝 Overview

Enterprise Website Template is a production-oriented starter for corporate websites. It uses the Next.js Pages Router with static export, Tailwind CSS for styling, and a config-driven content model so pages can be customized without rebuilding the component layer.

The template includes a complete page set for company introduction, services, case studies, blog content, team members, careers, pricing, contact, and reusable UI blocks. Blog content can be edited directly as Markdown or synchronized from Contentful.

> [!NOTE]
> The project exports to plain static files in `out/`, making it suitable for GitHub Pages, Vercel, Netlify, Cloudflare Pages, EdgeOne Pages, or any static file host.

---

<a id="features"></a>

## ✨ Features

| Area | Capability |
| --- | --- |
| Framework | Next.js 15 Pages Router with `output: "export"` static generation |
| Styling | Tailwind CSS 3.4 with shared theme tokens and responsive layouts |
| Components | Custom cards, navigation, hero, pricing, careers, team and form components |
| Pages | Company, services, case studies, blog, team, careers, pricing, contact and more |
| Content | Markdown blog content with frontmatter and optional Contentful sync |
| Navigation | Centralized navigation, footer and site configuration |
| SEO | Page titles, descriptions and static-friendly metadata |
| UI Blocks | Reusable blocks demo for composing new enterprise sections |
| Type Safety | TypeScript across pages, components and configuration |
| Quality | ESLint and production build checks |

---

<a id="preview"></a>

## 🖼️ Preview

The repository includes demo imagery that can be replaced with your own brand assets.

| Case study visual | UI blocks visual |
| --- | --- |
| [![Case study workspace visual](./public/case-study-2.png)](./public/case-study-2.png) | [![UI blocks diagram](./public/case-study-3.png)](./public/case-study-3.png) |

---

## 🧱 Technology Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15.5.29 |
| UI runtime | React 18.2 |
| Language | TypeScript 5.3 |
| Styling | Tailwind CSS 3.4 |
| UI primitives | Headless UI, Heroicons, React Icons |
| Content | Markdown + gray-matter + remark; optional Contentful |
| Static server | `serve out` |
| Linting | ESLint 9 + `eslint-config-next` |

---

<a id="quick-start"></a>

## 🚀 Quick Start

### Requirements

- Node.js 18.18+ (recommended: current LTS)
- npm

### Install and run

```bash
git clone https://github.com/yfd5224/enterprise-website-template.git
cd enterprise-website-template
npm ci
npm run dev
```

Open `http://localhost:3000`.

### Build and preview

```bash
npm run build
npm start
```

`npm run build` generates the static site in `out/`.

### Lint

```bash
npm run lint
```

---

<a id="structure"></a>

## 📂 Project Structure

```text
enterprise-website-template/
├── public/                 # Static images, icons and demo assets
├── content/
│   └── blog/               # Markdown blog posts
├── contentful/             # Optional Contentful import and fetch scripts
├── src/
│   ├── components/         # Shared UI, cards, layouts and forms
│   ├── config/             # Navigation, pricing, careers, team and article data
│   ├── pages/              # Next.js Pages Router pages
│   ├── styles/             # Global styles
│   └── utils/              # Markdown and content helpers
├── next.config.ts          # Static export configuration
├── tailwind.config.js      # Tailwind theme configuration
└── LICENSE                 # MIT License
```

---

<a id="configuration"></a>

## ⚙️ Configuration

Content and navigation are intentionally kept separate from components:

| File | Purpose |
| --- | --- |
| `src/config/navigation.ts` | Main navigation and site metadata |
| `src/config/articles.ts` | Blog article metadata |
| `src/config/careers.ts` | Job listings |
| `src/config/case-studies.ts` | Case studies |
| `src/config/features.ts` | Feature sections |
| `src/config/get-started.ts` | Quick-start content |
| `src/config/offices.ts` | Office information |
| `src/config/pricing.ts` | Pricing plans |
| `src/config/team.ts` | Team members |
| `src/config/testimonials.ts` | Testimonials |

### Optional Contentful integration

The project includes a sample export and fetch script for Contentful. Add these variables to `.env.local` when Contentful sync is needed:

```env
CONTENTFUL_SPACE_ID=your-contentful-space-id
CONTENTFUL_DELIVERY_TOKEN=your-contentful-delivery-token
CONTENTFUL_PREVIEW_TOKEN=your-contentful-preview-token
DEV=true
```

When the Contentful variables are absent, the pre-dev script skips remote fetching and the local Markdown content is used.

Imported content can be created from the included export data:

```bash
contentful space import \
  --content-file contentful/data/contentful-export-data.json \
  --space-id your-space-id
```

---

<a id="deployment"></a>

## ☁️ Deployment

`next.config.ts` uses static export, so deployment only needs the generated `out/` directory.

```bash
npm run build
```

Upload `out/` to any static hosting provider, including:

- GitHub Pages
- Vercel
- Netlify
- Cloudflare Pages
- EdgeOne Pages
- Any Nginx or static file server

---

## 🛠️ Development Guidelines

- Write components in TypeScript and use PascalCase names.
- Prefer Tailwind utility classes and shared theme tokens.
- Keep page content in `src/config/` or `content/` instead of mixing it into components.
- Use `MainLayout` for page-level layout consistency.
- Run `npm run lint` and `npm run build` before submitting changes.

---

## 📜 License and Credits

- Template code is released under the [MIT License](./LICENSE).
- This project is based on the EdgeOne Pages enterprise website template.
- Demo images and content are included for template preview and should be replaced for production use.

---

<div align="center">

### Enterprise Website Template

**Next.js · TypeScript · Tailwind CSS · Static Export**

</div>
