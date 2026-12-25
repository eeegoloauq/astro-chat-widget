# astro-chat-widget

Astro chat component shipping `src/` as TypeScript/CSS source (consumers compile it); `demo/` is not published. Public API: [docs/reference.md](./docs/reference.md).

## Commands & Release

- `npm ci` (lockfile; `.npmrc` disables install scripts)
- `npm run check` (`astro check` across package and demo)
- `npm run build` (static demo for GitHub Pages; no npm artifact)
- `npm run demo` (mock backend + playground at `http://localhost:4322`)
- No automated runtime tests: verify behavior, streamed markdown, and console in the demo. For iOS keyboard/touch scrolling, test on a real iOS device with `#kbdebug`.
- Demo deploys to GitHub Pages from `main` ([docs/pages.md](./docs/pages.md)). `v*` tags or manual dispatch publish to npm after `npm run check`; no package rollback (publish a fix version).

## Gotchas

- Dialog stays non-modal (`show()`) to avoid Safari keyboard clipping and allow browsing. Mobile sheet tracks `visualViewport`; keep `scroll.ts` touch-grace rules tuned on real iOS devices.
- Streamed markdown is append-only; do not replace emitted DOM while streaming. Stop freezes at `StreamingRenderer.shown()` and drops unrevealed text.
- Build answer content with DOM nodes, never interpolated `innerHTML`; reject unsafe links/images; keep production endpoints HTTPS.
- One conversation and widget instance per page. Config via `data-acw-config`; UI copy only in `DEFAULT_STRINGS`/`ChatStrings`. `src/` must work in consumers' Astro toolchains.
- Keep sole runtime dependency `streaming-markdown`. Update [docs/reference.md](./docs/reference.md) when props, strings, events, CSS tokens, SSE protocol, or storage shapes change.
- Panel screens (home, chat, all guides) switch instantly over one shared composer; `.acw-screens` is `overflow: clip` and focus uses `preventScroll`.
- Default surface uses `light-dark()` tokens (glass is opt-in); no ambient animation. Keep README short without screenshots.

Planned work: `ROADMAP.md`.
