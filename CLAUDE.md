# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Dev server (Turbopack, port 2025)
pnpm dev

# Build / deploy
pnpm build
pnpm deploy          # OpenNext Cloudflare deploy

# Generate SVG icon index (run after adding/removing SVGs)
pnpm svg

# Prettier (tabs, singleQuote, noSemi, printWidth 160)
npx prettier --write .
```

## Architecture

Next.js 16 App Router blog with **GitHub-as-CMS** — content stored in the repo itself under `public/`, saved via GitHub API using a GitHub App (JWT auth → installation token → Git Data API to create commits).

```
public/blogs/{slug}/
  ├── config.json    ← { title, tags, date, summary, hidden, category }
  └── index.md       ← Markdown body
public/blogs/index.json   ← Registry array of all posts
src/config/site-content.json  ← Site title, username, theme colors, social buttons
src/config/card-styles.json   ← Home page draggable card layout
```

## Blog post CRUD

- All content changes go through `src/lib/github-client.ts` and `src/lib/blog-index.ts`
- Local file edits are visible in dev but **not persisted** — the GitHub API is the source of truth
- Saving from the web UI requires a GitHub App private key (`.pem` file uploaded via site settings)
- Direct file edits in `public/blogs/` + `index.json` work for local preview only

## Adding a blog post manually (without GitHub API)

1. Create `public/blogs/{slug}/config.json` with `title`, `tags`, `date`, `summary`, `hidden`, `category`
2. Create `public/blogs/{slug}/index.md` with the markdown content
3. Insert the entry at the top of `public/blogs/index.json` array

## Site configuration

- `src/config/site-content.json` — site title, username, theme colors (8 CSS custom properties), social buttons, background colors, art images, hat, Christmas toggle, ICP filing
- `src/config/card-styles.json` — draggable home page card positions and dimensions
- Avatar: `public/images/avatar.png`
- Favicon: `public/favicon.png`

## Environment variables (all have defaults, no .env required)

| Variable | Default |
|----------|---------|
| `NEXT_PUBLIC_GITHUB_OWNER` | `yysuni` |
| `NEXT_PUBLIC_GITHUB_REPO` | `2025-blog-public` |
| `NEXT_PUBLIC_GITHUB_BRANCH` | `main` |
| `NEXT_PUBLIC_GITHUB_APP_ID` | `-` |

## Key source directories

| Path | Purpose |
|------|---------|
| `src/app/(home)/` | Home page with config dialog, Zustand stores |
| `src/app/blog/` | Blog list + `[id]` detail route |
| `src/app/write/` | Blog editor (markdown) + `[slug]` editing |
| `src/lib/` | GitHub client, JWT auth, blog-index CRUD, markdown renderer, AES encryption |
| `src/layout/` | Root layout wrapper (nav, backgrounds, music, toasts) |
| `src/components/` | Shared UI (card, code-block, markdown-image, liquid-grass, etc.) |
| `src/styles/` | globals.css (Tailwind v4), article.css, theme.css |
| `public/images/` | Static images, art, avatars, hats, project screenshots |
| `scripts/gen-svgs-index.js` | Auto-generates `src/svgs/index.ts` from SVG files |

## Windows notes

- This project runs on Windows with MSYS2 bash; use `/d/项目/2025-blog-public/` style paths
- The `src/` directory must be at `D:\项目\2025-blog-public\src\` — if missing, check if it was moved elsewhere
