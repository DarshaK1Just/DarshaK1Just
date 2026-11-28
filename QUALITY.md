# Reference-layout profile validation

Recreated from the supplied browser-preview screenshots. These checks are local, not a claim of exact live GitHub rendering or a global design ranking.

- Hero: 774 x 224 viewBox, 75 shaded nodes and 197 projected edges, 20-second loop with typing text.
- Four illustrated rounded project cards: 381 x 232 viewBox, motion cycles of 6–8 seconds.
- Five logo lanes: 33 named technology entries, 40-second seamless alternating translation cycles. Original brand paths; selected icons use monochrome/contrast-adjusted variants.
- Desktop viewports: 810 and 680 px, with 774 and 644 px content widths. Mobile viewport: 390 px. No horizontal overflow in local Chromium tests.
- All local image references resolve; SVG XML parses; PNG stills decode; sampled hero, project-card and logo-lane motion confirmed by frame comparisons inside image elements.
- Static fallback included. The README uses no inline script or external logo widgets.
- GitHub's native styles, image filtering, mobile scaling and the externally hosted Komarev visitor badge can differ from the local rendering. No live GitHub push or rendering test was performed. The local browser preview uses a sample visitor count.
