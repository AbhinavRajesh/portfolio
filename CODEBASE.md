# Codebase Overview

This repository contains the fifth iteration (`v5`) of Abhinav Rajesh's personal portfolio website, live at [abhinavrajesh.com](https://abhinavrajesh.com). It is a server-rendered Next.js 15 application with MDX-driven notes and project showcases, minimal client-side JavaScript, no relational database, and a Redis-backed Spotify Web API integration, deployed on Vercel.

---

## Tech Stack

- **Framework & Runtime:** Next.js 15 (`15.3.8`, App Router, React Server Components, Turbopack), React 19, TypeScript 5 (strict mode), Node 20+
- **Package Manager:** Yarn (`yarn.lock`)
- **Styling:** Tailwind CSS v4 (CSS-first config in `src/app/globals.css` with `@theme inline`, no `tailwind.config.*`), `clsx` + `tailwind-merge` via `cn()`
- **Typography & Icons:** `Geist` and `Geist_Mono` via `next/font/google`, `lucide-react` icons
- **Content & Syntax Highlighting:** MDX via `next-mdx-remote` (`serialize` + `MDXRemote` RSC), `sugar-high` for code syntax highlighting
- **External Integration & Caching:** Spotify Web API (`/v1/me/top/tracks`) with OAuth tokens cached in Redis (`ioredis`)
- **Analytics & Monitoring:** Vercel Analytics (`@vercel/analytics`), Vercel Speed Insights (`@vercel/speed-insights`), Google Analytics (`@next/third-parties/google`), and global client error reporting (`src/app/instrumentation-client.ts`)

---

## Architecture & Directory Layout

The codebase follows a layered structure under `src/` (aliased as `@/*` in `tsconfig.json`):

```text
public/
  assets/                       Profile photo, logos, OG images, SVG brand mark
  llms.txt                      Plain-text portfolio summary for AI crawlers
  rss.xsl                       XSLT stylesheet for human-readable RSS viewing

src/
  app/                          App Router pages, layouts, metadata, and API handlers
    layout.tsx                  Root layout, fonts, analytics, zero-flash theme script
    globals.css                 Tailwind v4 entry, theme CSS tokens, accordion animations, syntax colors
    instrumentation-client.ts   Captures window "error" events and forwards them to GTM
    robots.ts                   Generates /robots.txt pointing to /sitemap.xml
    sitemap.ts                  Exports baseUrl; aggregates static pages, /llms.txt, notes, and projects
    (marketing)/                Route group (does not affect URLs)
      page.tsx                  Home page (/)
      about/page.tsx            About page (/about) with Suspense-wrapped Spotify mosaic
    notes/
      page.tsx                  Notes index (/notes) sorted newest first
      [slug]/page.tsx           Static-generated MDX note page (/notes/:slug) with BlogPosting JSON-LD
    projects/
      page.tsx                  Projects index (/projects)
      [slug]/page.tsx           Static-generated MDX project page (/projects/:slug)
    og/route.tsx                Dynamic 1200x630 Open Graph PNG generator (/og?title=...)
    rss.xml/route.ts            RSS 2.0 feed for notes (/rss.xml)
    api/spotify/
      route.ts                  API-key-gated GET handler for Spotify top tracks (/api/spotify)
      utils.ts                  Spotify top tracks fetcher and TopTracks wire type

  content/                      Server-only authored content and typed loaders (uses Node fs/path)
    index.ts                    NoteMetadata, ProjectMetadata, getNotes(), getProjects()
    work.tsx                    WorkEntry[] (embeds JSX fragments and <AccentLink>)
    education.ts                EducationEntry[]
    stack.ts                    string[] of core technologies
    notes/*.mdx                 MDX source files for /notes/*
    projects/*.mdx              MDX source files for /projects/*

  features/                     Self-contained vertical feature slices (UI + domain logic)
    work-list/
      work-list.tsx             WorkEntry type and native <details> accordion component
    spotify-mosaic/
      spotify-mosaic.tsx        Async server component rendering the "Recently on repeat" grid
      get-spotify-data.ts       Fetches /api/spotify with API_KEY header and 12h revalidation
    mdx/
      load.ts                   Reads .mdx files and parses frontmatter via next-mdx-remote/serialize
      mdx.tsx                   Wrapper around next-mdx-remote/rsc <MDXRemote>
      components.tsx            Custom MDX elements (Anchor, Code, Image, YouTube, Socials, Table, typography)
      content-page.tsx          Shared <article> layout for notes and projects (supports JSON-LD)
      note-header.tsx           Note title and formatted date header
      project-header.tsx        Project title, tagline, GitHub repo, and live URL header
      format-date.ts            Date formatting utility (full date and optional relative label)

  components/                   Shared, feature-agnostic UI and layout chrome
    layout/
      nav.tsx                   Client navigation bar with active-route highlighting
      footer.tsx                Copyright, source repo link, socials, RSS icon, theme toggle
    ui/
      accent-link.tsx           Internal (<Link>) or external (<a>) styled accent link with optional arrow
      socials.tsx               GitHub, LinkedIn, Twitter/X, and email icon links
      theme-toggle.tsx          Client component switching light/dark data-theme + localStorage

  lib/                          Pure, UI-free helpers and site configuration
    cn.ts                       clsx + tailwind-merge utility
    site-config.ts              Author metadata, social links, analytics ID, and repository URL
```

### Layering Rules

- **`lib/`** holds pure utilities and static site configuration with no React or feature coupling.
- **`components/`** contains shared primitives and layout chrome with no data fetching or domain logic.
- **`features/`** owns self-contained verticals combining UI and domain behavior.
- **`content/`** stores authored content and filesystem loaders; because `src/content/index.ts` reads from disk via `fs`/`path`, it is strictly server-only.
- **`app/`** keeps route files thin by composing feature components and data from `@/content`.

---

## Routes & Endpoints

| Route | Type | Purpose |
|---|---|---|
| `/` | Page (RSC) | Home page featuring bio, freelance availability indicator, resume link, collapsible Experience list, Education, and Stack. |
| `/about` | Page (RSC) | Personal background, engineering values, and a `<Suspense>`-streamed Spotify "Recently on repeat" mosaic. |
| `/notes` | Page (RSC) | Chronological list of MDX notes plus a link to older archived posts at `blog.abhinavrajesh.com`. |
| `/notes/[slug]` | Static Page (RSC) | Pre-rendered via `generateStaticParams`; renders MDX content, dynamic OG metadata, and Schema.org `BlogPosting` JSON-LD. |
| `/projects` | Page (RSC) | Index of personal projects displaying each project's title and tagline/short description. |
| `/projects/[slug]` | Static Page (RSC) | Pre-rendered via `generateStaticParams`; renders MDX content with auto-generated GitHub and live URL header links. |
| `/api/spotify` | Route Handler (`GET`) | Protected by the `api_key` header; refreshes Spotify OAuth access tokens via Redis and returns short-term top tracks. |
| `/og` | Route Handler (`GET`) | Generates a 1200x630 dark-themed PNG card via `next/og` (`ImageResponse`) with the site logo and `?title=` query param. |
| `/rss.xml` | Route Handler (`GET`) | Serves an RSS 2.0 feed of all notes styled with `/rss.xsl` and cached for 1 hour (`max-age=3600, s-maxage=3600`). |
| `/sitemap.xml` | Metadata Route | Dynamically lists static routes, `/llms.txt`, notes, and projects. |
| `/robots.txt` | Metadata Route | Allows all user agents and references `/sitemap.xml`. |
| `/llms.txt` | Static Asset | Plain-text overview advertised in `<head>` alternates and the sitemap for AI crawlers. |

---

## Key Features & Implementation Details

### Native CSS Experience Accordion (`WorkList`)
`src/features/work-list/work-list.tsx` renders work history using native `<details name="experience">` elements rather than client-side JavaScript state. Sharing the same `name` attribute gives exclusive-open behavior in modern browsers while preserving accessibility and progressive enhancement. Smooth height transitions are handled purely in CSS (`src/app/globals.css`) via `interpolate-size: allow-keywords` and `details::details-content`, with transitions disabled under `prefers-reduced-motion: reduce`.

### Zero-Flash Light/Dark Theme
`src/app/layout.tsx` injects a small synchronous inline `<script>` in `<head>` that checks `localStorage.getItem("theme")` and sets `data-theme="light"` or `data-theme="dark"` on `<html>` before first paint. In `src/app/globals.css`, CSS custom properties (`--background`, `--foreground`, `--muted`, `--subtle`, `--accent`) default to light mode, follow `@media (prefers-color-scheme: dark)` when no explicit light override is set, and switch via `[data-theme="dark"]`. `ThemeToggle` (`src/components/ui/theme-toggle.tsx`) reads/updates `localStorage` and `data-theme` without needing a React context provider.

### MDX Content Pipeline
1. **Discovery & Frontmatter Parsing (`src/features/mdx/load.ts`):** `getMDXData()` scans `src/content/notes/` or `src/content/projects/` for `.mdx` files, derives each `slug` from the filename, parses YAML frontmatter via `next-mdx-remote/serialize`, and returns the raw MDX body alongside typed frontmatter.
2. **Schemas (`src/content/index.ts`):**
   - `NoteMetadata`: `title`, `publishedAt` (ISO date string), `summary`, optional `image`.
   - `ProjectMetadata`: `title`, `github_repo` (`owner/repo`), `tagline`, `short_description`, `highlight`, `is_group_project`, `tags`, `description`, optional `image`, `year`, `live_url`.
3. **Rendering (`src/features/mdx/mdx.tsx` & `components.tsx`):** `<Mdx>` wraps `next-mdx-remote/rsc`'s `<MDXRemote>` (with `blockJS: false`) and provides custom components: smart internal/external `Anchor`, `sugar-high` syntax-highlighted `Code`, `Image`, `YouTube` iframe embed, `Socials`, `Table`, and styled typography elements.

### Spotify "Recently on Repeat" Mosaic
1. `src/app/(marketing)/about/page.tsx` wraps `<SpotifyMosaic />` in React `<Suspense>` with an 8-tile pulsing skeleton fallback (`MosaicFallback`).
2. `SpotifyMosaic` (`src/features/spotify-mosaic/spotify-mosaic.tsx`) calls `getSpotifyData()` (`src/features/spotify-mosaic/get-spotify-data.ts`), which fetches `/api/spotify` with the `api_key` header and a 12-hour Next.js fetch cache (`next: { revalidate: 43200 }`).
3. `GET /api/spotify` (`src/app/api/spotify/route.ts`) validates `api_key` against `process.env.API_KEY`, connects to Redis (`REDIS_URL`), reads `spotify:access_token` and `spotify:refresh_token`, refreshes the access token against `https://accounts.spotify.com/api/token` when expired, and queries Spotify's `/v1/me/top/tracks?time_range=short_term` endpoint via `getTopTracks()`.
4. `SpotifyMosaic` deduplicates tracks by album artwork URL, trims the list to a multiple of 4 for clean grid alignment, and hides the section entirely if no tracks are returned.

### Accessibility & Styling Conventions
- Skip-to-main-content link in `src/app/layout.tsx` targeting `#main-content`.
- `scrollbar-gutter: stable` on `<html>` to prevent layout shift across routes.
- `prefers-reduced-motion` honored on both accordion animations and the pulsing availability dot.
- `aria-label` provided on icon-only controls (social icons, RSS link, theme toggle, Spotify tiles).
- Monospace typography (`font-mono`) is consistently used for metadata, periods, tags, and section labels.

---

## Content Inventory

- **Work Experience (`src/content/work.tsx`):** Entries for Google, Victoria's Secret & Co., GitHub (two consulting engagements and a DevRel internship), and GrowthCX.
- **Education (`src/content/education.ts`):** B.Tech in Computer Science & Engineering (School of Engineering, CUSAT) and Higher Secondary (Saraswathi Vidyaniketan).
- **Tech Stack (`src/content/stack.ts`):** TypeScript, React, React Native, Next.js, Node.js, TailwindCSS.
- **Projects (`src/content/projects/*.mdx`):** `aura`, `chatbotish`, `cryptostack`, `sahaay`, and `wordle-cli`.
- **Notes (`src/content/notes/*.mdx`):**
  - `adding-sassscss-to-your-reactnextjs-application.mdx`
  - `difference-between-call-bind-apply.mdx`
  - `how-i-built-cli-version-of-wordle-game.mdx`

---

## Configuration & Local Development

### Scripts

Run all commands with Yarn:

```bash
yarn install   # Install dependencies
yarn dev       # Start Next.js dev server with Turbopack (http://localhost:3000)
yarn lint      # Run ESLint (eslint-config-next)
yarn build     # Production build
yarn start     # Serve production build
```

### Environment Variables

Copy `.env.example` to `.env.local` for local development:

| Variable | Required For | Notes |
|---|---|---|
| `SPOTIFY_CLIENT_ID` | `/api/spotify` | Spotify Developer Dashboard client ID |
| `SPOTIFY_CLIENT_SECRET` | `/api/spotify` | Spotify Developer Dashboard client secret |
| `REDIS_URL` | `/api/spotify` | Redis connection string storing `spotify:access_token` and `spotify:refresh_token` |
| `API_KEY` | `/api/spotify` | Shared secret sent in the `api_key` header by `getSpotifyData()` |
| `NEXT_PUBLIC_GA_ID` | Analytics | Optional Google Analytics measurement ID |

> Note: `spotify:refresh_token` is seeded manually in Redis via an out-of-band Spotify OAuth flow.

### Next.js Configuration (`next.config.ts`)
- `transpilePackages: ["next-mdx-remote"]` is enabled for ESM compatibility.
- `images.remotePatterns` whitelists `*.scdn.co`, `*.spotifycdn.com`, and `cdn.hashnode.com` for `next/image`.
