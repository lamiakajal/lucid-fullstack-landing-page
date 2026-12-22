# AI Handoff: Lucid

> Read this before changing the project. It is the project-specific part of the owner's master handoff.

## 0. Owner and working agreement

- **Owner:** Lamia Kajal. GitHub `lamiakajal`, website `lamiakajal.com`.
- **Language:** she writes in Bengali (often dictated, colloquial). Reply in Bengali. Code, comments, commit messages, README and docs stay in English.
- **She works on Windows (PowerShell, VS Code).** Give copy-paste commands. In PowerShell use `curl.exe` (not `curl`), `Copy-Item`, `Remove-Item`.
- **She wants:** professional, complete, full-stack work; exact files or exact edits; honesty about what was and was not verified.
- **Content rule:** no lorem ipsum and no dummy text. All copy is original English written for the site.
- **Every website is a separate project with its own repo, folder, design and speciality.** They must never look alike.
- **Each finished site is delivered as a zip** (project folder with its `.git` history inside, no remote configured). She unzips it, runs `npm install`, then pushes to a new empty GitHub repo.
- **SEO goal:** searching "Lamia Kajal" or `lamiakajal.com` should surface these projects. All sites carry her name in metadata, JSON-LD (`Person`, `sameAs`), `rel="author"` links, sitemap and robots.
- **Git style:** Conventional Commits, one small real change per commit, one feature per branch merged with `git merge --no-ff` (`Merge branch 'x' into main`), tags `v0.1.0`, `v0.5.0`, `v1.0.0`. Target about 200 commits per project. **Never backdate commits and never invent "Merge pull request #N" messages.**
- **Git identity used in every repo:** `Lamia Kajal <136801889+lamiakajal@users.noreply.github.com>`.

## 1. Environment facts (important for anyone continuing the work)

- The sandbox Claude works in has **no internet**: `npm install` and `next build` cannot run there. Because of this, work is verified in other ways (listed below) and the owner runs `npm install`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` on her computer. **Never claim `next build` passed unless it really ran.**
- Verification methods used: (1) TypeScript compiler with hand-written ambient stubs for packages that are not installed (React, Next, MongoDB/Mongoose), but with the **real Zod types**; (2) tests bundled with esbuild and run with `node --test`; (3) server-side rendering of every page with `react-dom/server`; (4) a **preview harness** that runs the real pages, the real compiled Tailwind CSS (Tailwind 4 core compiler) and the real API route handlers in headless Chromium (Playwright). The harness produced the screenshots, GIFs and the visual QA of Minimo (4 screen sizes x 2 editions, no overflow, no console errors).
- The working folder `/home/claude` can be reset at any time. Only `/mnt/user-data/outputs` survives, and files placed there may be re-encoded (images change), so do git work in `/home/claude/work` and keep zip checkpoints in outputs.
- `git` needs `git config --global --add safe.directory '*'` on mounted folders. Use `git config core.fileMode false` there.
- Google Fonts are loaded with a `<link>` in `layout` (not `next/font/google`) because a build-time font download failed in GitHub Actions. Keep it that way.

## 2. Project index

| # | Project | Folder / repo name | Language | Backend | Status |
| - | ------- | ------------------ | -------- | ------- | ------ |
| 1 | Lucid (SaaS theme landing page) | `lucid-fullstack-landing-page` | JavaScript | Next.js route handlers, JSON-file store, admin API key | delivered (already pushed by the owner) |
| 2 | Quick. (digital studio) | `quick-digital-studio` | TypeScript | Next.js route handlers, Store interface (MongoDB driver or JSON file), admin API key | delivered |
| 3 | Minimo (magazine) | `minimo-journal` | TypeScript | Next.js route handlers, Mongoose, JWT, Zod | delivered |
| 4 | Tinyone (app landing) | planned | TypeScript | planned: Express server | not started |
| 5 | E-School (school) | planned | TypeScript | planned: Express server | not started |

Original uploads: `lucid-landing-page.zip`, `1__Quick.zip`, `2__Minimo.zip`, `3__Tinyone.zip`, `4__E-School.zip` (static HTML/Bootstrap templates). The earlier `coding-school.zip` and Cat-Hermione assignment are separate topics.

## 3. Architecture decision for the next two sites

Tinyone and E-School will use **one repository with two folders**: `client/` (Next.js, TypeScript, Tailwind) and `server/` (Express, TypeScript, Mongoose, JWT, Zod), plus root scripts and one CI workflow. Reasons: one link, one README and one history for a portfolio; atomic commits that change API and UI together; the Express server is a visible, separate skill; client deploys to Vercel and server to Render/Railway independently. Two repositories only make sense for separate teams or release cycles. Lucid, Quick and Minimo stay as single Next.js full-stack apps unless the owner asks to convert them.

## 4. Lucid: `lucid-fullstack-landing-page`

**What it is:** a dark SaaS-theme landing page ("Lucid") rebuilt from the owner's Next.js template into a full-stack app. JavaScript (not TypeScript).
**Stack:** Next.js 16.3.8, React 19.2.8 with React Compiler, Tailwind CSS 4, react-icons. No database dependency.

**Design:** dark base `#15171e`, electric blue `#008ed6`. Sections: Navbar (progress bar, active link, mobile drawer), Hero, Features, DeviceShowcase, Customization, Testimonials (CSS-timed carousel with swipe), CallToAction, Pricing (4 plans), Contact (floating form card + map), Footer (newsletter, social links).
**Motion:** floating mockups, drifting orbs, pulsing rings, shimmer buttons, scroll reveal, heading underline loop, back-to-top, circular **Preloader**, animated 404, route-safe `GoBackButton`, `prefers-reduced-motion` support.

**Backend (`src/app/api`, `src/lib`):** `GET /api/health`, `/api/plans`, `/api/testimonials`; `POST /api/contact`, `/api/newsletter`; admin (header `x-api-key` = `ADMIN_API_KEY`): `GET /api/admin/messages`, `/subscribers`, `/stats`. Validation, honeypot (`website`), per-IP rate limit (`RATE_LIMIT_MAX`), same-origin check, 10 KB body limit, security headers in `next.config.mjs`.
**Data:** `src/lib/db.js` JSON-file store with an adapter interface (`insert`, `list`, `count`, `findOne(filter)`, `insertUnique(filter, doc)`), stored in `./.data` (`/tmp/lucid-data` on Vercel, temporary). `docs/examples/mongodb-db.js` is a drop-in MongoDB replacement (tested only against a fake driver). Data shared by UI and API: `src/data/plans.js`, `testimonials.js`.
**SEO:** metadata with author name, Open Graph image `public/og-image.png`, `JsonLd` (Person, WebSite, WebPage), `robots`, `sitemap`, `manifest`.
**Tests:** 28 tests (`npm test`, plain `node --test`) covering validators, rate limiter, store and every API route.
**Docs:** README, `docs/API.md`, `DEPLOYMENT.md`, `MONGODB.md`, `SEO.md`, `GITHUB_SETUP.md`, CONTRIBUTING, SECURITY, CHANGELOG, LICENSE, CI, issue/PR templates, Dependabot.
**Env:** `ADMIN_API_KEY`, `NEXT_PUBLIC_SITE_URL`, optional `GOOGLE_SITE_VERIFICATION`, `DATA_DIR`, `RATE_LIMIT_MAX`, `MONGODB_*` only for the MongoDB example.

**Change history (A to Z):**
1. Original upload had an existing git repo (33 commits). First round added the backend, tests, security headers, WebP images (hero 1.7 MB to 10 KB), removed unused assets, rewrote components with shared UI primitives, added docs and CI.
2. Fixed bugs found in review: Safari could not type in the contact form (`select-none` on the section), dead `#download` links, `alert()` on submit, missing alt/aria labels, README broken link, `consectetu` typo, mobile menu tabbable while closed.
3. Second round (after the owner asked for more): Preloader, improved 404, global error page, JSON-LD, manifest, robots, sitemap, author-focused metadata.
4. Rebuilt as a brand-new repository history (125 commits, 12 branches, tags v0.1.0, v0.5.0, v1.0.0) named `lucid-fullstack-landing-page`.
5. After the owner ran it locally: lint error in `global-error.js` (intentional plain `<a>`, added eslint-disable), unused eslint directive in `validators.js` removed, package name changed to `lucid-fullstack-landing-page` in `package.json` and `package-lock.json`.
6. CI failed because `next/font/google` could not download fonts: replaced by `<link>` tags in `layout.js`. Also `suppressHydrationWarning` on `<body>` (a browser extension, ColorZilla, adds attributes).
7. Contact form: success and error messages are now visible boxes; honeypot positioned with `-left-[9999px]`; select option colours fixed for dark background.

**Known limits:** no dark/light toggle (the theme is dark by design). The JSON store is temporary on Vercel: use the MongoDB example for production. The owner's GitHub repo is the source of truth after her own later commits.

## 8. Prompt to give another Claude

> You are a Principal Full-Stack Architect and Senior Code Reviewer. Read `PROJECT_HANDOFF.md` (or `docs/AI_HANDOFF.md` in the repo) first. The project is one of Lamia Kajal's separate websites; keep its style, stack and conventions. Before changing code, state what you will change. After changing, run what you can (type check, tests, render) and say honestly what you could not verify. Commit with Conventional Commits on a feature branch and merge with `--no-ff`; never backdate commits. Reply to the owner in Bengali, write code, comments and docs in English, give copy-paste PowerShell commands, and never use lorem ipsum.
