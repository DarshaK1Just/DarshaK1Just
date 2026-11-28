# Profile motion and quality benchmarks

Measured locally against the generated files, not a global ranking.

| Asset | Resolution | Decoded frames | Cycle | Size (KiB) |
|---|---:|---:|---:|---:|
| hero.gif | 1280×314 | 144 | 12.0 s | 3423 |
| project-1.gif | 740×396 | 96 | 9.6 s | 150 |
| project-2.gif | 740×396 | 96 | 9.6 s | 890 |
| project-3.gif | 740×396 | 96 | 9.6 s | 127 |
| project-4.gif | 740×396 | 96 | 9.6 s | 218 |

- Five optional SVG lanes: 36-second cycles, 1,152 source pixels of translation, alternating directions; 32 source px/s or about 17 CSS px/s at a 640px content width.
- All local image references exist; all GIF frames decode; SVG XML parses.
- Chromium local rendering checked at 720px and 390px viewports; no horizontal overflow, all image elements decoded, and motion was verified by comparing two SVG image screenshots.
- Total assets: 5.27 MiB (including alternate stills and optional motion).
- No third-party icon or repo-card services. Existing Komarev counter is external and may be cached.
- Static alternative available via PROFILE-STATIC.md.
- No live GitHub rendering, browser-network timing, WCAG conformance certification, or independent comparison against top GitHub profiles has been established. The local preview uses a GitHub-like stylesheet and substitutes a clearly marked counter placeholder.
