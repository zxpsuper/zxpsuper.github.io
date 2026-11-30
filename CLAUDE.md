# CLAUDE.md — 小皮咖博客

## Commands
- `npm run docs:dev` — dev server (localhost:8080)
- `npm run docs:build` — pre-build search index + VuePress build
- `npm run deploy` **broken** — `package.json` still runs `node publish.js`, but that file is gone, so it fails with `Cannot find module`; deploy via GitHub Actions on push to `master`

## Architecture
- **VuePress 1.x** + **@vuepress/theme-blog 2.3.3** (local copy at `theme-blog/`, not npm). Loaded in `docs/.vuepress/config.js` via `theme: require.resolve('../../theme-blog')`.
- **Posts**: `docs/_posts/YYYY-MM-DD-title.md`. Required frontmatter: `title`, `date`, `tags`. Optional: `author`, `location`, `summary`.
- **Summary priority**: `frontmatter.summary` > auto-generated `page.summary` (`theme-blog/index.js:137-155`, first `summaryLength` chars — 200 by default — of strippedContent, plus `" ..."`). A `frontmatter.summary` also overwrites `frontmatter.description`, which list pages and SEO read.
- **Element UI**: Static import in `enhanceApp.js` (`import ElementUI` + `Vue.use`). Do NOT use dynamic `import()`.
- **Custom components**: `comment.vue` (Giscus), `tongji.vue` (stats), `element-ui.js` (UMD bundle, single line — do not format).
- **lunar.js** (`docs/.vuepress/utils/`): 1237 lines. ES module with `export function getCalendarData`. Internal `calendar()` uses `target` object, NOT `this` (ES module strict mode makes `this` undefined).
- **Search index**: Generated pre-build by `scripts/generate-search-index.js` → `docs/.vuepress/public/search.json`. Not VuePress native search.
- **Styles**: `docs/.vuepress/styles/index.styl` (Stylus), font LXGW WenKai Screen R.
- **Theme fonts**: `theme-blog/index.js` aliases `fonts` → `theme-blog/fonts/` (the woff2 files live in the theme, not `public/`); `docs/.vuepress/config.js` logs the resolved fonts path at the top — harmless debug noise.
- **Page helpers**: `docs/.vuepress/utils/index.js` exports `selectSingleFile` / `getBlobURL` / `downloadImageByUrl` etc. for inline post `<script>` blocks (see `2024-8-13-video_image_text.md`); `html2canvas` is used only by `2024-10-23-etf.md`.
- **Search wiring**: `theme-blog/components/Search.vue:108` fetches `/search.json`; index paths are derived from the **filename** as `/YYYY/MM/DD/slug/`, body text is cut at `<!-- more -->` and trimmed to 500 chars. Renaming files changes both page URLs and search jump targets.
- **Plugins & output**: `docs/.vuepress/config.js:156` registers `vuepress-plugin-sitemap`; theme-blog ships its own feed (only `/_posts/` pages). Build emits `dist/sitemap.xml` (~61 entries) and `dist/rss.xml`; `docs/.vuepress/public/search.json` is a **committed** generated file, rewritten idempotently on build.

## Post Image Viewer
- **Implementation**: `docs/.vuepress/utils/imageViewer.js` (singleton viewer, plain DOM) + global directive `v-image-preview` registered in `docs/.vuepress/enhanceApp.js`.
- **Mount point**: root element of `theme-blog/layouts/GlobalLayout.vue` (`v-image-preview`). Delegates click events to all `<img>` inside container `.bp-post-content`.
- **Trigger**: click any in-article image (not wrapped in `<a>`). Viewer auto-collects all images in the same container as a gallery.
- **Interactions**:
  - `←` / `→` navigate prev / next (loops)
  - `ESC` close
  - Click mask / top-right × to close
  - Mouse wheel zoom (0.2× ~ 6×)
  - Drag to pan when zoomed
  - Double-click toggles 1× / 2×
- **Styling**: `.bp-image-viewer*` classes live at the end of `docs/.vuepress/styles/index.styl`. Body scroll locked via `body.bp-viewer-open` class.
- **History**: previously relied on `@vuepress/medium-zoom`, but its default selector (`.theme-default-content :not(a) > img`) did not match this theme's `.bp-post-content` container, so clicks had no effect; medium-zoom also lacks gallery mode. Plugin removed from `theme-blog/index.js`.

## Static Assets & Standalone Pages

- Files under `docs/.vuepress/public/` are copied verbatim — no theme or routing involved, so editing `activities/` or its JSON needs no rebuild.
- `public/activities/` (`index.html` + `js/` + `styles/`) is a hand-written vanilla page reading `activities.json` / `activities2.json`; other loose assets: `pay.html`, `config.json`, `ads.txt`, `favicon.ico`.
- `public/.nojekyll` must stay: CI deploys to `gh-pages` with `CLEAN: true`, and without it GitHub Pages' Jekyll drops underscore-prefixed paths.
- `docs/page/1.md` holds only `permalink: /page/1/` and backs the "文章" nav link — do not delete.

## CI
- `.github/workflows/deploy.yml`: push to `master`, Node 14, deploy to `gh-pages`. Uses `BLOB_DEPLOY_PRI` secret.

## Gotchas
- `[]` lines in build log are **harmless** (debug output from lunar.js).
- Equally harmless log lines: `[BABEL] deoptimised the styling of element-ui.js`, `Browserslist: caniuse-lite is outdated`, `warning Override existing page /`.
- A full local build takes ~7 min (client and server compile ~2.5 min each). Node 24 works; CI is pinned to Node 14, so re-test locally before bumping `vuepress`.
- `element-ui.js` is a UMD-bundled single-line file — do not format or edit. Replace by re-bundling.
- No lint / typecheck / test commands available.
- 35 posts in `docs/_posts/`, all with handwritten `frontmatter.summary`.
- Nav links: home `/`, post list `/page/1/`, tags `/tag/`, timeline `/archives`.
- After modifying `theme-blog/`, `docs/.vuepress/config.js`, or any theme-related files, run `npm run docs:build` to verify.

## Post Format Spec

### Filename
- `docs/_posts/YYYY-M-D-slug.md` (month/day may be unpadded, but dict order must equal chronological order)
- Multiple posts on the same day: disambiguate with `YYYY-M-D-slug_N` (rare)

### Frontmatter

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `title` | ✅ | string | Article title |
| `date` | ✅ | `YYYY-M-D` or `YYYY-MM-DD` | Both formats accepted |
| `tags` | ✅ | string \| array | Inline `[A, B]` or block `- A\n- B` both work |
| `summary` | ✅ | string | **Handwritten** short blurb (1st-person, ~50–150 chars); overrides auto-summary |
| `author` | ❌ | string | Old posts use `小皮咖` uniformly; new posts may omit |
| `location` | ❌ | string | City name (广州 / 佛山 etc.) |
| `description` | ❌ | string | Legacy field, overridden by `summary`, safe to keep |
| `image` | ❌ | string | Cover image URL, used by a few posts only |

### Body Structure

```markdown
---
title: xxx
date: 2026-6-4
tags: [A, B]
summary: "一句开场白……"
---

Intro paragraph(s) — 1–3 short paragraphs of setup or banter.

<!-- more -->          ← legacy convention: list-page cutoff (posts from 2026 on usually omit it)

<tongji/>              ← stats component

## Section 1

Body text + images + quotes + code blocks + lists …

## Section 2

More sections …

<tongji/>              ← old posts already placed one at the top; not repeated

<comment/>             ← required: Giscus comments

<script>               ← optional: inline Vue component (for interactions)
  import { xxx } from '../.vuepress/utils/index'
  export default { data() {...}, mounted() {...}, methods: {...} }
</script>
<style scoped>         ← optional: scoped styles
  ...
</style>
```

> Posts from 2026 on usually drop `<!-- more -->` and put `<tongji/>` and `<comment/>` as adjacent lines at the end, with no `<tongji/>` at the top.

### Images
- Local: `![alt](/images/<file>.webp)`, files live in `docs/.vuepress/public/images/`
- Remote: image host `https://img.cdn1.vip/i/xxx.webp` (most recent posts)
- The image viewer makes every `<img>` click-to-zoom with ←/→ navigation

### Code Blocks
- Fenced: ` ``` lang … ``` `; common langs: `js` `bash` `vue` `html` `css`
- Inline: `` `code` ``

### Inline Interaction (Element UI)
- Element UI is globally registered (`enhanceApp.js` + `element-ui.js`); use `el-form` / `el-table` / `el-button` / `el-row` / `el-col` directly in markdown
- For non-trivial interactions, append a `<script>` block exporting a Vue component and a `<style>` block at end of post (see `2024-10-23-etf.md`)
- **Do NOT** use dynamic `import()` for Element UI in markdown (race condition); all deps are static imports

### Custom Component Tags
- `<tongji/>` — stats (no props)
- `<comment/>` — Giscus comments (no props)
- `<myqrcode code="resource-name">button text</myqrcode>` — download QR code

### Writing Style
- `summary`: first-person, conversational, emotional (rant / surprise / empathy), often ends with `~` `😄` `😂`
- Body: Chinese-first with occasional English terms; short paragraphs, no long sentences; use `**bold**` to highlight keywords
- Spaces around numbers / English words (e.g. `100 台`, `300 亿`)

