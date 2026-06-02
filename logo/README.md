# Call Intel brand assets

- Primary: `#0066ff` (Nextiva-style enterprise blue)
- Surfaces: warm neutrals (`#f7f8fa` workspace, `#e1deda` borders, `#1a1a1a` text)
- Fonts: Space Grotesk (body) + Fraunces (display)

## Asset files
- `light.svg` — for light backgrounds; used in Mintlify nav (light mode)
- `dark.svg` — for dark backgrounds; used in Mintlify nav (dark mode)
- `favicon.svg` (`apps/docs/favicon.svg`) — browser tab icon
- `favicon-32.png` / `favicon-192.png` (`apps/docs/`) — raster fallbacks for legacy browsers and PWA manifests
- Web app raster: `apps/web/public/logo.png`
- Web app vector: `apps/web/public/logo.svg`

Keep favicons ≤ 5 KB. Run `npx svgo` on any new SVG before committing. If a designer hands you an SVG with `<image xlink:href="data:image/png;base64,...">` embedded, that's not a real vector — re-export from the source vector file (Figma, Illustrator) or hand-author a clean path.
