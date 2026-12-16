# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A personal portfolio site, built with Vite, TypeScript, GSAP, Lenis and Three.js and no framework. It deploys to Vercel. Its interaction design is a study of minhpham.design, filled with the owner's own content.

## Commands

```bash
npm run dev            # dev server on http://localhost:5173
npm run build          # tsc --noEmit && vite build -> dist/
npm run check          # typecheck + parity + vercel.json schema check
npm run parity         # layer alignment/clipping audit (needs `npm run dev` running)
npm run sections       # screenshot each section to /tmp/sec (needs dev server)
npm run preview:deploy # serve dist/ with Vercel's routing rules (port 4173)
```

There is no unit-test suite and no linter. "Testing" means `tsc` plus the Playwright scripts in `tools/`, which drive a running dev server. Point them somewhere else with `VERIFY_URL=...`; `sections.mjs` takes the URL as its first argument instead. `npm run check` runs `parity`, so it also needs the dev server up. `check:vercel` fetches Vercel's schema over the network, so it is kept out of `build` on purpose.

`verify` and `capture` compare against `reference/`, which is gitignored local material and is usually absent. `make-favicon.mjs` renders the favicons from the live dev server's font. `archive-dev-plugin.mjs` and `stage-netflix.mjs` belong to a `/netflix` archive build that is no longer wired into `vite.config.js` or `package.json`.

## Architecture

### The page is rendered at build time
`src/data/*.mjs` (all copy) → `src/templates/*.mjs` (plain string builders) → `vite.config.js`'s `render-page` plugin → it replaces `<!--@head-->` and `<!--@body-->` in `index.html`. The shipped HTML is static and complete; `src/main.ts` and `src/modules/*` only add motion on top of markup that already exists. The templates and data are `.mjs` because Node runs them at build time. In dev they load through `ssrLoadModule`, and edits under `src/data/` or `src/templates/` trigger a full page reload, not HMR.

Content changes almost always mean editing `src/data/` only. For example, adding a project means appending one object to `projects.mjs`; the rows, the orb parallax and the dots pagination all count off that array. Exactly one project should be `featured` (the showcase panel uses it).

### The page exists twice (the central constraint)
`renderBody()` in `page.mjs` emits `layerContent('dark')` and `layerContent('red')`. `.layer__red` is a full duplicate stacked on top and revealed through a cursor-following circle (`masker.ts`); on touch devices a hold-to-reveal button does this instead. Every section template takes `layer: 'dark' | 'red'`. Data fields prefixed `red` (`redLines`, `redDesc`, …) are the alternate copy.

Both layers must have **identical geometry**, or the reveal slides out of register. Rules that follow:
- Any new section or markup change must render in both layers with the same structure. Where the red layer has nothing to say, keep the block present at `op-0` (invisible, but holding its height). Don't omit it.
- Red copy must wrap to the same number of lines as the dark copy it sits over. The exception is hero lines, which `matchLayerWidths()` in `reveals.ts` scales horizontally to match, so hero words need not match in length.
- Animation hooks (`js-anim--chars`, etc.) are emitted on both layers so the DOM is split identically. The red layer opts out of the animation itself with `data-no-anim`.
- Interactive JS hooks (`js-heading-mask`, `js-cursor-contract`) go on the dark layer only (`interactive: false` in `headingMask()`). Red-layer ids get a `-red` suffix (`about-red`).
- Run `npm run parity` after any copy or layout change. It fails on >2px drift between twin blocks **or** on clipping. Two blocks cropped to the same wrong height measure as aligned, so the clipping check matters.

### Effects are mostly wipes, not fades
Text is rendered twice: once dimmed, once clipped to nothing. The animation opens the clip. Where each effect lives:
- `reveals.ts`: per-line paragraph wipes (`scrollParagraph`), char/line reveals, and `matchLayerWidths`
- `heading-mask.ts` + `masks.css`: the red hover band on skill, project and contact rows (`headingMask()` helper)
- `smooth-scroll.ts`: Lenis, plus `data-lenis-parallax` element parallax
- `webgl.ts` / `objects3d.ts`: procedural shader backgrounds and the orb. Three.js is code-split and loaded after the page is interactive; it is purely decorative.

### Boot order (`src/main.ts`)
1. Pointer tracking, email, heading masks, nav, sound and magnetic targets start right away.
2. Three.js chunks are imported lazily.
3. After the loader's `started` promise and `document.fonts.ready`, the next group starts in this order: smooth scroll, reveals, masker, showcase, achievements, then `ScrollTrigger.refresh()`.

Smooth scroll must come before any ScrollTrigger is created. The text split must wait for the webfont, because SplitText freezes line breaks against whatever font is loaded when it runs. Animated blocks stay at opacity 0 until `js-ready` is added to `<html>`.

`prefers-reduced-motion` disables the spotlight, scrubs and staggers, and shows masked text statically (`env.ts`).

## Conventions
- Styles: `src/styles/tokens.css` (design tokens), `grid.css` (bootstrap-like `row`/`col-*` utilities) and `sections/*.css`. Class names follow the reference site's `block_element__modifier` style, and `js-*` classes are reserved as JS hooks.
- Fonts: Jost (display, standing in for the licensed ITC Avant Garde) and Nunito Sans (body), self-hosted via `@fontsource`.
- `reference/` and `build-shots/` hold screenshots of someone else's site. They are deliberately gitignored and must never be committed.
- `vercel.json` must stay schema-valid: no `"//"` comment keys. A deploy once failed on that.
- Caching in `vercel.json` rests on one layout rule. Vite's hashed build output (`.js/.css/.woff*`) is the only thing directly in `/assets/`, and it is cached for a year as `immutable`. Anything hand-placed in `public/assets/` keeps a fixed name, so it **must** live in a subfolder (`hero/`, `bands/`, `textures/`, which are cached for 1 day). A file put at the top of `public/assets/` would be frozen in browsers for a year. When adding a new subfolder, add it to the 1-day rule.
- Photos in `public/assets/` should be real JPEGs at sensible quality. `webgl.ts` fetches them all at boot through the memoised `loadImage()`, and `page.mjs` preloads the hero portrait (its `crossorigin="anonymous"` must match Three's loader).
