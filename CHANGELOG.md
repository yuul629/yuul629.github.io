# Changelog

All notable changes to as-folio are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.0.2](https://github.com/yuul629/yuul629.github.io/compare/v2.0.1...v2.0.2) (2027-01-02)


### Miscellaneous

* update citation counts [skip ci] ([1064940](https://github.com/yuul629/yuul629.github.io/commit/10649406d81d134a4ec8c96cbb0242cd98e61a05))
* update citation counts [skip ci] ([21b3487](https://github.com/yuul629/yuul629.github.io/commit/21b348708e3ec2eacdedc4c715de60025a13229a))
* update citation counts [skip ci] ([9e3c016](https://github.com/yuul629/yuul629.github.io/commit/9e3c016bae704faa609af26a6c18a972124bd7e5))
* update citation counts [skip ci] ([05289ce](https://github.com/yuul629/yuul629.github.io/commit/05289cead44a43568e765d0767b49cc5ef53b7d7))
* update citation counts [skip ci] ([9abaa63](https://github.com/yuul629/yuul629.github.io/commit/9abaa63cb3a55305381655c9c6dc6d53bff793fc))
* update citation counts [skip ci] ([777b0cf](https://github.com/yuul629/yuul629.github.io/commit/777b0cf59c394091c2c3adb68a825771fa850480))
* update citation counts [skip ci] ([176c8bd](https://github.com/yuul629/yuul629.github.io/commit/176c8bdecb612d7f9879dab1ca54c4d1115b4264))
* update citation counts [skip ci] ([cbb1727](https://github.com/yuul629/yuul629.github.io/commit/cbb17276d8842d7bd7e8b98eedc175523663988e))
* update citation counts [skip ci] ([40d1649](https://github.com/yuul629/yuul629.github.io/commit/40d16495d31fdbbcc5dbedd084bbde85d6549091))
* update citation counts [skip ci] ([4e6a075](https://github.com/yuul629/yuul629.github.io/commit/4e6a0751859a9f9d5bbc410b637c10c959018bac))
* update citation counts [skip ci] ([34ef166](https://github.com/yuul629/yuul629.github.io/commit/34ef166a50f412a93f9c04d94d112fcc224ac3d4))
* update citation counts [skip ci] ([f1383e2](https://github.com/yuul629/yuul629.github.io/commit/f1383e27b12efe04322af725478839390082a7fa))
* update citation counts [skip ci] ([8dd4ddd](https://github.com/yuul629/yuul629.github.io/commit/8dd4ddd278b38d76305602ef65e8b1c1789200af))
* update citation counts [skip ci] ([3cb6bfe](https://github.com/yuul629/yuul629.github.io/commit/3cb6bfecd1f80baf35cd21fd24539a7d30514dff))
* update citation counts [skip ci] ([2ee38b8](https://github.com/yuul629/yuul629.github.io/commit/2ee38b814805cd3eb3d299d557f0798bc91a7555))
* update citation counts [skip ci] ([22364b3](https://github.com/yuul629/yuul629.github.io/commit/22364b346007f31aec089a8fa86d07599b409769))
* update citation counts [skip ci] ([37b0ef3](https://github.com/yuul629/yuul629.github.io/commit/37b0ef3d7b711c167a31c892f514d6f57a8d98e6))
* update citation counts [skip ci] ([ed01372](https://github.com/yuul629/yuul629.github.io/commit/ed01372817c39af43f5dfbd65f2b1034e6ef0d07))
* update citation counts [skip ci] ([a2ba1aa](https://github.com/yuul629/yuul629.github.io/commit/a2ba1aa173fee7e83ac229ce25a7d69ff3142640))

## [2.0.1](https://github.com/dadangnh/as-folio/compare/v2.0.0...v2.0.1) (2026-08-02)

### Bug Fixes

- **config:** move markdown plugins onto the unified() processor ([#13](https://github.com/dadangnh/as-folio/issues/13)) ([ff08be6](https://github.com/dadangnh/as-folio/commit/ff08be6d746e48f71ff798d7d58e788e78742d5b))

## [2.0.0](https://github.com/dadangnh/as-folio/compare/v1.2.2...v2.0.0) (2026-08-01)

### ⚠ BREAKING CHANGES

- **icons:** custom icons must move from `<Icon name="col:name" />` + astro.config `icon.include` to a `~icons/col/name` import. Default icon size is now 1.2em (unplugin default); add `scale: 1` to restore 1em.

### refactor

- **icons:** replace astro-icon with unplugin-icons ([#11](https://github.com/dadangnh/as-folio/issues/11)) ([623f890](https://github.com/dadangnh/as-folio/commit/623f8900f01840277a44307161a3be8beaf161cd))

### Bug Fixes

- **theme:** honor site theme.color, add hover config ([#10](https://github.com/dadangnh/as-folio/issues/10)) ([2f1cd36](https://github.com/dadangnh/as-folio/commit/2f1cd366a2802acc0d8cced90b2b51b7c71141d6))

## [1.2.2](https://github.com/dadangnh/as-folio/compare/v1.2.1...v1.2.2) (2026-07-17)

### Miscellaneous

- **deps:** bump checkout & setup-node to v5 (Node 24 runtime) ([#6](https://github.com/dadangnh/as-folio/issues/6)) ([882aaf3](https://github.com/dadangnh/as-folio/commit/882aaf3d9781d28cde143ab1e74daac0757ce161))

## [1.2.1](https://github.com/dadangnh/as-folio/compare/v1.2.0...v1.2.1) (2026-07-17)

### Bug Fixes

- **og:** pass the font Buffer to satori instead of its pooled .buffer ([#7](https://github.com/dadangnh/as-folio/issues/7)) ([059d3b4](https://github.com/dadangnh/as-folio/commit/059d3b4a7b63b20e2f795b5534cfd04939df2d29))

## [1.2.0](https://github.com/dadangnh/as-folio/compare/v1.1.0...v1.2.0) (2026-06-21)

### Features

- add GitLab CI/CD pipeline and deployment instructions ([#3](https://github.com/dadangnh/as-folio/issues/3)) ([5233003](https://github.com/dadangnh/as-folio/commit/5233003fbf2881b9978f0c643b1c328aff19379f))

### Miscellaneous

- upgrade all deps to latest stable + pagefind search enhancements ([#5](https://github.com/dadangnh/as-folio/issues/5)) ([0ad52f4](https://github.com/dadangnh/as-folio/commit/0ad52f450796b870cb54a4242f7b330bbdabe433))

## [1.1.0](https://github.com/dadangnh/as-folio/compare/v1.0.0...v1.1.0) (2026-05-04)

### Features

- add announcements, tutorials, and interactive code examples for advanced post features ([11749e0](https://github.com/dadangnh/as-folio/commit/11749e02f14df1a14b76cca19d41d203b0cb1ebe))
- add breadcrumb navigation and structured data for SEO ([0eaf598](https://github.com/dadangnh/as-folio/commit/0eaf59818fc8d149944cdf972b36e67910dd67d1))
- add CI workflow and improve project configuration ([e934a85](https://github.com/dadangnh/as-folio/commit/e934a858e204b9c59b67b358bd9a4969323741d1))
- add citation badges, coauthor profiles, and improved metadata for publications ([b693279](https://github.com/dadangnh/as-folio/commit/b693279f9605b0330384ae6528f81aa91363394a))
- add featured posts, tag/category list, and improve blog page layout ([a5322b5](https://github.com/dadangnh/as-folio/commit/a5322b502210dac92bf0512c5fb6394661e39da1))
- add foundational physics project pages and enhance publication search functionality ([dd036e5](https://github.com/dadangnh/as-folio/commit/dd036e5fc4a51e479077e4ea0f2dd853201db1b7))
- add image optimization domains to Astro config ([46671f8](https://github.com/dadangnh/as-folio/commit/46671f89608bbd1915b310ebaac52b75618fd8a6))
- add pseudocode support with KaTeX and MathJax integration, and enhance breadcrumb navigation ([fff2630](https://github.com/dadangnh/as-folio/commit/fff26307eed17d0611a96e523c99e5619a2f7c72))
- add smoke tests, JSON schemas, and utility tests for improved validation and coverage ([d457799](https://github.com/dadangnh/as-folio/commit/d4577994a898748a8384019ae1e4a6186b169ff2))
- add styled tooltips for interactive annotations and icons ([611bff7](https://github.com/dadangnh/as-folio/commit/611bff7bac3ee389d88e6e1a4763a1f6aa280874))
- automate citation updates with OpenAlex integration and GitHub Actions workflow ([a5f4181](https://github.com/dadangnh/as-folio/commit/a5f4181376bf82787131742a58353b164d7f2c05))
- bundle KaTeX CSS locally and enhance Shiki dark mode styles ([e68761a](https://github.com/dadangnh/as-folio/commit/e68761aff54cab3283fcf36c81239e985e6740dc))
- enhance as-folio features with dark mode, selected publications, and external posts integration ([738315b](https://github.com/dadangnh/as-folio/commit/738315bcff30d9b7c51e4f3dc7255f6a58a621e6))
- enhance blog structure with pagination, tag/category pages, and social sharing ([dfec5ea](https://github.com/dadangnh/as-folio/commit/dfec5ea15caf43a2a142d3605289c82192e19fec))
- enhance build process, dependencies, and RSS customization ([d992691](https://github.com/dadangnh/as-folio/commit/d992691edf581e274386faa66ae6e4292cb3c7b2))
- enhance navbar functionality with AbortController for improved View Transition support ([f65a32f](https://github.com/dadangnh/as-folio/commit/f65a32f795318d7ef236422aa97343e7e0bec47f))
- enhance projects page layout and add support for related publications with references ([6a16851](https://github.com/dadangnh/as-folio/commit/6a16851d5e21ae486458b9eb47271021977987f9))
- enhance SEO, improve accessibility, and refine layouts ([b8fff88](https://github.com/dadangnh/as-folio/commit/b8fff8852f3f39c750828d82b209d385affac08d))
- extract `ProjectCard` component and enhance projects layout ([b5350ae](https://github.com/dadangnh/as-folio/commit/b5350aec870b81a3474797bb553bdea48b1c6836))
- group blog posts by year, add support for draft and last modified dates ([0da42ec](https://github.com/dadangnh/as-folio/commit/0da42ec262dda5729fab40709aedde6554dbad8b))
- implement custom sitemap generator and remove dependency on @astrojs/sitemap ([b3b505a](https://github.com/dadangnh/as-folio/commit/b3b505a7b3f43f5d10179e10b99f0f755cee99dc))
- improve sitemap generation with git-based `<lastmod>` dates fallback ([69aed7d](https://github.com/dadangnh/as-folio/commit/69aed7d97a18053376dc878be173f11f34ebfa71))
- initial as-folio commit ([4ee075d](https://github.com/dadangnh/as-folio/commit/4ee075dd58fab2f97aaaa63e89e2239ae1edd200))
- integrate content-based search with ninja-keys and improve theme sync ([76d3e41](https://github.com/dadangnh/as-folio/commit/76d3e41731149a6be2e2ebc369f7603a27313c1a))
- integrate release-please workflow and improve project documentation ([054e733](https://github.com/dadangnh/as-folio/commit/054e73361eec334dea223844e771774e096243c0))
- integrate Satori for dynamic OG image generation and enhance lazy loading for comments ([70f448c](https://github.com/dadangnh/as-folio/commit/70f448c23cdd83c29eeeeb9ae199b6f10861aad0))
- introduce `withBase` utility for base path management and update image/script handling ([60d4cef](https://github.com/dadangnh/as-folio/commit/60d4cefc742e78fcaede6a1ceaf3ad2fc0bb8f55))
- make deployment workflow and site config customizable via environment variables ([0c2ba3e](https://github.com/dadangnh/as-folio/commit/0c2ba3e65051677cfc27e025e3304bf8479aa35a))
- refine typography and layout for improved readability and consistency ([2667a5a](https://github.com/dadangnh/as-folio/commit/2667a5a45309ed5dd9f601450551e7f64a427f35))
- self-host fonts via Fontsource and add sticky footer support ([26dd4c6](https://github.com/dadangnh/as-folio/commit/26dd4c60b564715d172ddff5402d2e5de5f82314))
- update bio template, enhance project visuals, and improve publication search ([44039f8](https://github.com/dadangnh/as-folio/commit/44039f84a7ac848e44d557c3880dee719133a6ff))

### Miscellaneous

- add MIT license file to repository ([b6160a9](https://github.com/dadangnh/as-folio/commit/b6160a9878c71af1e68bc813a1a36e927b3a37fb))
- add width and height attributes for images and adjust dependencies ([2c0f8f3](https://github.com/dadangnh/as-folio/commit/2c0f8f346114d4be78eae434a10e4e5b3cf91326))
- update citation counts [skip ci] ([11f19bd](https://github.com/dadangnh/as-folio/commit/11f19bd8c9fbec5e7b572419640ea7ee3e9510c3))
- update citation counts [skip ci] ([6e82f43](https://github.com/dadangnh/as-folio/commit/6e82f433b10b1f83ab1395abb8e6cead5ceab8e1))
- update citation counts [skip ci] ([6ac9a27](https://github.com/dadangnh/as-folio/commit/6ac9a273375dc01149b577e2974fb1089e790c4f))
- update citation counts [skip ci] ([94f1251](https://github.com/dadangnh/as-folio/commit/94f12512dd694a772777c9b88441a8a3db3f9cb3))
- update citation counts [skip ci] ([92bea82](https://github.com/dadangnh/as-folio/commit/92bea8279da69152e5c3aa5788131e204cd439cb))

## [Unreleased]

---

## [1.0.0] — Initial public release

### Features

- Publications page with BibTeX parser, author highlighting, citation badges (Altmetric, Dimensions, Google Scholar, InspireHEP), co-author profile links, and auto-updated citation counts via OpenAlex
- Blog with MDX, KaTeX math, syntax highlighting, reading time, table of contents, image zoom, related posts, year groupings, draft support, and per-post CDN widgets (Mermaid, Chart.js, ECharts, Vega, Plotly, Pseudocode, TikzJax, Leaflet, img-comparison-slider, diff2html, PhotoSwipe)
- Projects card grid with GitHub star counts, category groupings, and project detail pages
- CV page supporting RenderCV YAML and JSONResume JSON formats with PDF download
- Books shelf with Open Library cover art, star ratings, and reading status badges
- GitHub Repositories page with readme-stats cards, repo pins, and trophy cards
- Teaching page with current/past groupings and optional Google Calendar embed
- People page with current members and alumni sections
- Full-text search via Pagefind + ninja-keys (⌘K)
- System-aware dark mode with flash-free toggle
- Distill layout for academic paper posts
- JupyterNotebook component for rendering `.ipynb` cells
- Dynamic OG image generation via Satori
- Analytics: GA4, Pirsch, OpenPanel, Cronitor (all via Partytown)
- Comments: Giscus (GitHub Discussions) and Disqus
- Newsletter via Loops.so integration
- Cookie consent via vanilla-cookieconsent
- RSS feed and XML sitemap with git-based `lastmod` dates
- Announcements section on homepage
- Social sharing buttons on blog posts
- Breadcrumb navigation and JSON-LD structured data
- Back-to-top button and reading progress bar
- `withBase` utility for consistent asset path handling across all deploy targets
- GitHub Pages, Netlify, Vercel, Cloudflare Pages deployment configs
- Husky pre-commit hooks with lint-staged, ESLint, Prettier, and Commitlint
- Vitest unit tests and Playwright e2e tests
- GitHub Actions: deploy, CI, and weekly citation auto-update workflows
- `template.json` for `create-astro` CLI integration

### Bug Fixes

- Navbar dropdown hover text invisible in certain themes — fixed with dedicated CSS tokens
- Light/dark mode secondary text contrast improved to meet WCAG AA
- `width`/`height` attributes added to all images to prevent layout shift (CLS)
- Profile photo marked `fetchpriority="high"` as LCP element
- Repository page switched from `fs.readFileSync` to `?raw` Vite import
- Medium-zoom attaches only to `img[data-zoomable]` with `transitionend` failsafe
- BibTeX internal fields (`selected`, `altmetric`, etc.) stripped from copyable citation block
- Inline code background changed to neutral `#f3f4f6` (was purple-tinted)

---

## [0.0.2] — Pre-release

### Added

- `template.json` for richer `create-astro` CLI integration
- `CHANGELOG.md`
- `bugs` field in `package.json` pointing to GitHub Issues
- `astro-theme`, `astro-component`, `bibtex`, `publications` keywords in `package.json`
- `files` field in `package.json` for clean npm distribution
- `peerDependencies` declaring `astro >= 6.0.0`
- `--global-dropdown-hover-bg` and `--global-dropdown-hover-text` CSS tokens for accessible navbar dropdown hover
- `--color-purple-dark: #8a0686` to base color palette

### Fixed

- Navbar dropdown hover text was invisible (used theme color as both background and text)
- Light mode body text softened from pure `#000` to `#1a1a1a`
- Light mode secondary text improved from `#828282` to `#6c757d` (WCAG AA: 5.0:1 on white)
- Dark mode secondary text improved from `#828282` to `#9e9e9e` (WCAG AA: 6.7:1 on dark bg)
- Link hover color differentiated from normal link color (darker purple in light mode)
- Inline code background changed from purple-tinted `rgba(181,9,172,0.05)` to neutral `#f3f4f6`
- Card background in light mode changed from `#ffffff` (same as page) to `#f8f9fa` (subtle elevation)
- `width`/`height` attributes added to all images preventing layout shift (CLS)
- Profile photo marked with `fetchpriority="high"` (LCP element)
- Repository page no longer uses `fs.readFileSync` — switched to `?raw` Vite import

### Changed

- `@types/js-yaml`, `@types/react`, `@types/react-dom` moved from `dependencies` → `devDependencies`
- `@astrojs/check`, `typescript` moved from `dependencies` → `devDependencies`
- `node-addon-api` removed (was never used)
- `notebookjs` removed (was never imported; `JupyterNotebook.astro` is self-contained)
- README tech stack: corrected BibTeX entry from "citation-js" to "Custom build-time parser"

---

## [0.0.1] — Initial development release

### Added

- Astro 6 + Tailwind CSS v4 + TypeScript strict mode
- Publications page with BibTeX parser, author highlighting, Altmetric/Dimensions/Scholar badges
- Blog with MDX, KaTeX math, syntax highlighting, reading time, TOC, image zoom, related posts, year groupings, draft support
- Projects card grid with GitHub star counts and detail pages
- CV page supporting RenderCV YAML and JSONResume JSON
- Books page with Open Library cover art, star ratings, reading status badges
- GitHub Repositories page with readme-stats cards
- Teaching page with current/past groupings
- People page with current members and alumni sections
- Full-text search via Pagefind + ninja-keys (⌘K)
- System-aware dark mode with flash-free toggle
- Distill layout for academic paper posts
- JupyterNotebook component for rendering `.ipynb` cells
- Per-post CDN widgets: Mermaid, Chart.js, ECharts, Vega, Plotly, Pseudocode, TikzJax, Leaflet, img-comparison-slider, diff2html, PhotoSwipe
- Analytics: GA4, Pirsch, OpenPanel, Cronitor
- Comments: Giscus and Disqus
- Newsletter: Loops.so integration
- Cookie consent via vanilla-cookieconsent
- RSS feed and XML sitemap
- GitHub Pages, Netlify, Vercel, Cloudflare Pages deployment configs
- Security headers in `netlify.toml` and `vercel.json`
- Husky pre-commit hooks with lint-staged
- ESLint + Prettier configuration
- Vitest unit tests and Playwright e2e tests
- GitHub Actions workflow for GitHub Pages deployment

---

[Unreleased]: https://github.com/dadangnh/as-folio/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/dadangnh/as-folio/releases/tag/v1.0.0
[0.0.2]: https://github.com/dadangnh/as-folio/releases/tag/v0.0.2
[0.0.1]: https://github.com/dadangnh/as-folio/releases/tag/v0.0.1
