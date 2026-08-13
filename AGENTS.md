# gym247-website — Marketing Site

Astro-powered static marketing site using Tailwind CSS v4 and Content Collections for Markdown blog posts.

## Stack & Architecture
- **Framework:** Astro 5
- **Styling:** Tailwind CSS v4 via `@tailwindcss/vite`
- **Blog:** Astro Content Collections (`src/content/blog/*.md`)
- **Commands:**
  - `npm run dev` — Start development server
  - `npm run build` — Build static site to `dist/`
  - `npm run preview` — Preview built static site locally

## Project Structure
- `src/pages/` — Page routes (`index.astro`, `404.astro`, `blog/index.astro`, `blog/posts/[slug].astro`, `features/*.astro`, `tools/*.astro`)
- `src/layouts/` — Reusable layouts (`BaseLayout.astro`, `BlogPostLayout.astro`)
- `src/components/` — Shared UI components (`Header`, `Footer`, `CTA`, `MetaSEO`, `Analytics`, `WhatsAppWidget`)
- `src/content/blog/` — Blog posts written in Markdown (`.md`) with frontmatter (`title`, `description`, `pubDate`, `ogImage`)
- `src/content.config.ts` — Content collections schema definitions
- `public/` — Static assets served directly (`assets/`, `favicon.ico`, `robots.txt`, `llms.txt`, `_headers`, `_redirects`)
