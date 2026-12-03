<div align="center">

# rainulhakim.vercel.app

**My personal portfolio: projects, research, experience and contact, all driven by one typed data file.**

[![CI](https://github.com/RainulHakim/my-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/RainulHakim/my-portfolio/actions/workflows/ci.yml)
[![Live](https://img.shields.io/badge/live-rainulhakim.vercel.app-111827)](https://rainulhakim.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[**Visit the site →**](https://rainulhakim.vercel.app)

<img src="docs/screenshot.png" alt="Portfolio home page" width="820">

</div>

## Highlights

- **Content separate from code.** Every project, role, skill and link lives in [`data/portfolio.ts`](data/portfolio.ts), a typed module. Adding a project means adding one object, and TypeScript catches missing fields.
- **Shareable project pages.** Each project opens in an accessible dialog driven by the URL hash (`#project-<slug>`), so a deep link takes a recruiter straight to it.
- **⌘K command palette** to jump to any section or project from the keyboard.
- **Light and dark themes** with no flash on load, plus a live local-time readout in the hero.
- **Fully static.** Every route prerenders at build time, with generated Open Graph images, `sitemap.xml` and `robots.txt` for clean link previews and SEO.
- **Accessible by default.** Semantic landmarks, focus management in dialogs and menus, and reduced-motion support.

## Tech stack

**Framework:** Next.js 16 (App Router, statically prerendered), React 19, TypeScript<br/>
**Styling:** Tailwind CSS v4, shadcn/ui primitives on Radix UI, `tw-animate-css`<br/>
**Metadata:** `next/og` image generation, typed `sitemap.ts` and `robots.ts`<br/>
**Hosting:** Vercel, with CI on GitHub Actions (lint, type check, build)

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

| Command         | Purpose                         |
| --------------- | ------------------------------- |
| `npm run dev`   | Development server              |
| `npm run build` | Production build (static)       |
| `npm run start` | Serve the production build      |
| `npm run lint`  | ESLint                          |

### Editing content

Everything shown on the site comes from `data/portfolio.ts`:

```ts
export const projects: Project[] = [
  {
    slug: "catfound",            // used in shareable links: #project-catfound
    category: "product",         // "product" | "ml" | "data-web"
    name: "CatFound",
    headline: "Post a found item in 15 seconds, no account",
    tech: ["Next.js", "TypeScript", "PostgreSQL"],
    image: "/catfound-thumbnail.png",
    liveUrl: "https://catsfound.vercel.app/",
    // ...
  },
];
```

## Project structure

```
app/
  layout.tsx            fonts, theme bootstrap, metadata
  page.tsx              single-page layout composed from sections
  opengraph-image.tsx   generated social preview
  sitemap.ts, robots.ts
components/
  sections/             Hero, Work, Experience, About, Contact
  CommandPalette.tsx    ⌘K navigation
  ProjectCard.tsx, ProjectDialog.tsx
  Nav.tsx, MobileMenu.tsx, ThemeToggle.tsx, ...
data/portfolio.ts       all site content, typed
lib/                    hash-driven dialog state, link helpers, utils
public/                 images, résumé PDF
```

## License

Code is [MIT](LICENSE) licensed. The written content, photos and résumé are © Rainul Hakim and are not covered by the license.
