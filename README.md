<div align="center">

# Easy React SPA Starter

**Production-capable Vite + React starter for API-driven single-page applications.**

[![Use this template](https://img.shields.io/badge/use%20this%20template-2EA44F?logo=github&logoColor=white)](https://github.com/FonijBuild/easy-vite-react-spa-starter/generate)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/live%20demo-GitHub%20Pages-222222?logo=githubpages&logoColor=white)](https://fonijbuild.github.io/easy-react-spa-starter/)

![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?logo=pnpm&logoColor=white)

[Contribute](https://github.com/FonijBuild/.github/blob/main/CONTRIBUTING.md) . [Discussions](https://github.com/orgs/FonijBuild/discussions) · [Issues](https://github.com/FonijBuild/easy-react-spa-starter/issues)

</div>

> “What do we build for, if not to lessen each other’s hardship?”

## Best for

✅ Dashboards and internal tools

✅ SaaS and authenticated web applications

✅ API-driven frontends with dedicated backends

✅ Interactive client-side applications

**Not for:** SEO-heavy websites, Content-driven websites, Applications requiring server-side rendering

## Features

- Feature-oriented application architecture
- Type-safe file-based routing with TanStack Router
- Server state management with TanStack Query
- Centralized HTTP client and API error handling
- Schema and environment validation with Zod
- Reusable UI components with Tailwind CSS
- Light and dark themes
- Internationalization with i18next
- Global loading, error, and 404 states
- Page-level SEO metadata
- Strict TypeScript and Biome formatting and linting
- Static builds for flexible deployment
- Spec-driven AI agent guidelines (`AGENTS.md`)

## Quick start

**Using Fonij CLI (recommended):**

```bash
npx @fonijbuild/cli create my-docs
```

**Using GitHub CLI:**

```bash
gh repo create my-product \
  --template FonijBuild/easy-react-spa-starter \
  --private --clone

cd my-product
cp .env.example .env
pnpm install
pnpm dev
```
