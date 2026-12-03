# Concise proof on the integrated commit

HEAD dcd06e598062f2e4d4ad6d461fa67597feb32328; tree 255a1636516de5511817556d85209a09fe3bbb38; parent 06d71378e18bd9d65b17c1780937c4aa97299894.

All screenshots and clicks use a synthetic loopback page and a supported isolated Chromium test browser through the real browser-tool image-return path. No capture, normalization, sanitizer or native input is mocked.

- DPR 1: CSS 1920×1080 -> saved 1920×1080 -> delivered 1200×675. Raw(924,524) hits BODY; mapped(1478,838) hits #target. Measured button bounds x1400,y800,w160,h80.
- Unscaled DPR 1: image 1920×1080; (1479,839) hits #target directly.
- Native DPR 2: delivered 1200×675; raw(924,525) hits BODY, mapped(1478,840) hits #target.
- Owned DPR 2: CSS 1280×720 -> saved 2000×1125 -> delivered 1200×675. Raw(1086,581) misses, mapped(1158,620) and ref click(1160,620) hit the same button. Bounds x1120,y600,w80,h40; DPR remains 2.
- Full-page, element/ref crops, pinch zoom, layout/visible mismatch, spoofed globals and unavailable/invalid geometry are covered. Desktop page zoom is verified through protocol semantics and a protocol fixture, not native browser UI.
- Upstream focus/render cleanup tests pass; a real route check preserves closed-select metadata together with viewport mapping.
- Final browser checks: 190/190; current sanitizer/prefix checks: 31/31. Types, lint, formatting, MDX, links and import-boundary checks pass.
- Independent Auto Review maxPriority=P2 (P0/P1/P2), exact HEAD/tree: scoped-clean, exit 0, no findings. The reviewer did not execute project code.

traces/final.json contains actual event targets and DOMRects. captures/ holds unchanged screenshot bytes, including clean and annotated images. Images show before/after the click, not an invented UI appearance change. Full release CI and provider-side image delivery/inference were not run.
