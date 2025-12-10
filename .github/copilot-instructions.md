<!-- Copilot / AI agent instructions for the `myaemsite` AEM boilerplate -->
# Quick Context

- Purpose: static site built from an Adobe AEM / Helix boilerplate. Client-side bootstrapping lives in `scripts/` and reusable UI pieces live under `blocks/`.
- Local dev uses the AEM proxy (`aem up`) and the AEM Code Sync GitHub App. Production preview/live URLs follow the `aem.live` pattern in `README.md`.

# Architecture (big picture)

- `scripts/aem.js` — central utilities and the block runtime (helpers: `createOptimizedPicture`, `loadCSS`, `readBlockConfig`, metadata helpers, RUM sample). Most blocks import utilities from here.
- `scripts/scripts.js` — app entry; runs `loadEager`, `loadLazy`, `loadDelayed`. Orchestrates: `decorateTemplateAndTheme`, `decorateSections`, `decorateBlocks`, header/footer loading and font CSS.
- `blocks/<name>/` — feature components. Each block is a small module with a JS decorator and a matching CSS file (e.g. `blocks/cards/cards.js`, `blocks/cards/cards.css`). Blocks export a default `decorate(block)` function and are loaded by the runtime.
- `blocks/fragment/fragment.js` — fragment loading utility used for nav/header fragments.
- `styles/` — global styles (`styles.css`, `lazy-styles.css`, `fonts.css`) while per-block styles live next to their block files.
- `head.html`, `404.html` — top-level HTML fragments used by the site shell.

# Developer workflows (commands and notes)

- Install deps: `npm i`
- Lint JS: `npm run lint:js` (uses `eslint` + Airbnb base rules)
- Lint CSS: `npm run lint:css` (uses `stylelint` + standard config)
- Run both linters: `npm run lint`
- Auto-fix lint problems: `npm run lint:fix`
- AEM proxy (local preview): install `@adobe/aem-cli` then run `aem up` (see `README.md`). This opens `http://localhost:3000` and mirrors AEM proxy behavior.

Notes: There are no test or build scripts in `package.json` — runtime behavior is exercised through the AEM proxy and the browser.

# Project-specific conventions and patterns

- Block structure: each block has a folder `blocks/<block-name>/` with at least `/<block-name>.js` and `/<block-name>.css`. The JS file should `export default function decorate(block){}` and perform DOM transformation on the passed `block` element.
  - Example: `blocks/cards/cards.js` converts rows into an `ul` of `li` items and replaces inline `img` with `createOptimizedPicture(...)` from `scripts/aem.js`.
  - Example: `blocks/header/header.js` loads the nav via fragment and wires a11y keyboard behavior and responsive toggling.

- Imports: block JS files import helpers using relative paths, e.g. `import { createOptimizedPicture } from '../../scripts/aem.js';` — keep the relative path pattern when adding new blocks or utilities.

- Image handling: use `createOptimizedPicture(src, alt, eager, breakpoints)` to return a `picture` element with WebP and fallbacks. Many blocks replace existing `img`/`picture` nodes with this optimized element.

- Fragments: link elements like `<a href="/fragments/...">` are replaced at runtime by `blocks/fragment/fragment.js` — to add a reusable nav or fragment, create a fragment page and link to it under `/fragments/`.

- Global vs lazy styles: global CSS loads in eager/lazy phases. `styles/fonts.css` is loaded early (see `scripts/scripts.js`), and `styles/lazy-styles.css` is loaded in the lazy phase.

# Integration points & external deps

- AEM CLI / AEM Proxy: the canonical local dev flow uses `aem up`. The README references adding the AEM Code Sync GitHub App and installing `@adobe/aem-cli`.
- Linting: `eslint` and `stylelint` are configured by devDependencies in `package.json` (Airbnb base + stylelint standard). Use `npm run lint` before PRs.
- RUM/analytics: `scripts/aem.js` contains `sampleRUM` and hooks for an RUM collector; tests/changes to telemetry should respect the existing RUM pattern.

# Typical changes and quick examples for AI edits

- Add a new block:
  1. Create `blocks/<name>/<name>.js` exporting `default function decorate(block){}`.
 2. Add `blocks/<name>/<name>.css` for styles.
 3. Use helpers from `scripts/aem.js` via relative imports (two levels up).

- Edit header/nav:
  - Header markup is assembled from a fragment path read from metadata (`getMetadata('nav')`) and loaded via `blocks/header/header.js`. Change fragment content or modify `blocks/header/header.js` for behavior.

- Change image optimization:
  - Use `createOptimizedPicture(...)` in blocks to ensure images get webp and sizing query parameters.

# Safety and style

- Keep to ES module style and default `decorate` exports in blocks.
- Follow existing lint rules — run `npm run lint` locally to validate changes.
- Avoid changing global bootstrapping in `scripts/aem.js` unless necessary — many blocks rely on its public helper surface (`createOptimizedPicture`, `readBlockConfig`, `getMetadata`, `loadCSS`, `loadScript`).

# Pull Request Checklist

- **Run linters:** `npm run lint` and fix problems; use `npm run lint:fix` to auto-fix when appropriate.
- **Preview locally:** Start the AEM proxy with `aem up` and verify changes at `http://localhost:3000` (check header/nav fragments and hero/blocks).
- **Blocks:** New/changed blocks must live under `blocks/<name>/` with `<name>.js` exporting `default function decorate(block){}` and a matching `<name>.css`. Use relative imports to `../../scripts/aem.js` for helpers.
- **Don't break public helpers:** Avoid modifying the public API surface of `scripts/aem.js` (especially `createOptimizedPicture`, `readBlockConfig`, `getMetadata`, `loadCSS`, `loadScript`). If you must change them, update callers across `blocks/`.
- **Images:** Replace inline images with `createOptimizedPicture(...)` to ensure WebP/size query params are used.
- **Accessibility:** Preserve header/nav keyboard behavior and `aria-*` attributes (Escape, focus handling, hamburger/toggle behavior) when editing `blocks/header/header.js`.
- **CI / scripts:** There are no CI/build scripts by default; if you add them, document new `package.json` scripts and update `README.md`.
- **Commit/PR note:** In PR description mention `aem up` previewed, linters passed, and list any public API changes.

# Useful files to inspect for context

- `scripts/aem.js` — runtime helpers and patterns (primary reference)
- `scripts/scripts.js` — entrypoint and load phases
- `blocks/*/*.(js|css)` — block implementations and examples (`cards`, `header`, `fragment`, `hero`)
- `styles/*.css`, `head.html`, `404.html` — site shell and global styling

# If something is unclear

- Ask the repo owner to point to any deployment scripts or CI pipelines (not present in `package.json`).
- If you need to run the AEM proxy, confirm that `@adobe/aem-cli` is installed locally and that the AEM Code Sync app is configured.

Please review and tell me if you'd like more examples (e.g., a sample new block scaffold or a checklist for PRs). 
