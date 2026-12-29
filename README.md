# Enterprise Website Template

**English** | [简体中文](README_zh-CN.md)

A modern enterprise website template built with Next.js and Tailwind CSS,
supporting static site generation (SSG).

## Technology Stack

- **Frontend Framework**: Next.js 15 (Pages Router, static export)
- **Style Scheme**: Tailwind CSS 3.4
- **UI Components**: Custom components built with Tailwind CSS, Heroicons
  and React Icons
- **Type System**: TypeScript
- **Code Standards**: ESLint

## Features

- 📱 Responsive design, perfectly adapted to various devices
- 🎨 Modern UI design built with Tailwind CSS
- 🚀 Static site generation (SSG), excellent performance
- 🔍 SEO friendly
- 💻 TypeScript support, providing complete type definitions

## Page List

- 🏠 Homepage (`/`)
- 📄 About Us (`/about`)
- 🛠️ Service Introduction (`/services`)
- 📊 Case Studies (`/case-studies`)
- 📝 Blog (`/blog`)
- 👥 Team Introduction (`/team`)
- 💼 Job List (`/careers`)
- 💰 Pricing (`/pricing`)
- 📞 Contact Us (`/contact`)
- 🚀 Get Started (`/get-started`)
- 🧩 UI Blocks Demo (`/blocks`)

## Quick Start

1. **Clone the project**

   ```bash
   git clone https://github.com/yfd5224/enterprise-website-template.git
   cd enterprise-website-template
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Build the production version**

   ```bash
   npm run build
   # or
   yarn build
   ```

5. **Preview the production build**

   ```bash
   npm start
   ```

## Integrating with CMS (Optional)

The project provides a script to integrate with Contentful CMS, which can pull
blog data from Contentful to Markdown.

The project provides a data structure that can be directly [imported](https://www.contentful.com/developers/docs/tutorials/cli/import-and-export/) into Contentful:

`contentful space import --content-file contentful/data/contentful-export-data.json --space-id ${your-space-id}`

Configure environment variables locally:

```text
CONTENTFUL_SPACE_ID=Your Contentful space ID
CONTENTFUL_DELIVERY_TOKEN=Your Contentful delivery token
CONTENTFUL_PREVIEW_TOKEN=Your Contentful preview token
DEV=true
```

## Project Structure

```text
├── public/          # Static resources
├── src/
│   ├── components/  # Components
│   │   ├── cards/   # Card components
│   │   ├── layouts/ # Layout components
│   │   └── ui/      # UI components
│   ├── config/      # Configuration files
│   ├── pages/       # Pages
│   └── styles/      # Style files
├── content/         # Blog markdown content
├── contentful/      # Optional Contentful CMS import script
├── eslint.config.mjs    # ESLint configuration
├── next.config.ts       # Next.js configuration
└── tailwind.config.js   # Tailwind configuration
```

## Configuration File Explanation

The project uses multiple configuration files to manage data:

- `src/config/articles.ts`: Blog article data
- `src/config/careers.ts`: Job information
- `src/config/case-studies.ts`: Case study data
- `src/config/get-started.ts`: Quick start guide
- `src/config/team.ts`: Team member information
- `src/config/pricing.ts`: Pricing plans
- `src/config/navigation.ts`: Navigation links

## Development Guidelines

### Component Development Standards

1. Develop all components using TypeScript
2. Use PascalCase for component naming
3. Ensure proper Props type definitions are added
4. Follow the project's established style guidelines

### Style Development Standards

1. Prioritize using Tailwind CSS class names
2. Follow responsive design principles
3. Maintain consistency in color and spacing

### Page Development Standards

1. Use the MainLayout component as the page layout
2. Implement appropriate SEO optimization
3. Ensure responsive performance on pages

## Deployment Instructions

The project uses static site generation (SSG), which can be deployed to any static
hosting service:

1. Build the project:

   ```bash
   npm run build
   ```

2. The generated static files are located in the `out` directory

3. Deploy the `out` directory to your hosting service

## Contribution Guidelines

1. Fork the project
2. Create a feature branch
3. Submit changes
4. Push to the branch
5. Create a Pull Request

## License

[MIT License](LICENSE)

## Credits

This project is based on the EdgeOne Pages enterprise website template and is
released under the MIT License.
