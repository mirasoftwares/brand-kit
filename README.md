# Mira Software Brand Kit

Logos, colours and fonts for Mira Software Solutions, with stable HTTPS URLs any project can link to.

Base URL (jsDelivr CDN, serves the `main` branch with correct file types):

```
https://cdn.jsdelivr.net/gh/mirasoftwares/brand-kit@main/
```

Preview page: `index.html` (open it from a local clone or via GitHub Pages if enabled).

## Use it

```html
<!-- colours, fonts and logo variables -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/mirasoftwares/brand-kit@main/brand.css">

<!-- logo -->
<img src="https://cdn.jsdelivr.net/gh/mirasoftwares/brand-kit@main/logo/mira-mark.svg" alt="Mira Software" width="32" height="32">
```

```js
const brand = await fetch("https://cdn.jsdelivr.net/gh/mirasoftwares/brand-kit@main/brand.json").then(r => r.json());
```

To pin a version, replace `@main` with a tag (e.g. `@v1.0.0`). After pushing a change, jsDelivr can take up to 12 hours to refresh `@main`; purge it at `https://purge.jsdelivr.net/gh/mirasoftwares/brand-kit@main/<file>`.

## Files

| Path | What |
|---|---|
| `brand.css` | CSS variables (`--mira-*`) + Google Fonts import |
| `brand.json` | Same tokens as JSON |
| `logo/mira-mark.svg` | Mark, colour (light backgrounds) |
| `logo/mira-mark-white.svg` | Mark, white (dark backgrounds) |
| `logo/mira-mark[-white]-{64,128,256,512,1024}.png` | Mark as PNG |
| `logo/mira-logo-horizontal[-white].png` | Mark + "Mira Software" |
| `logo/mira-logo-full.png`, `mira-logo-dark-bg.png`, `mira-logo-icon.png` | Previous logo, kept so existing links (e.g. email signatures) keep working |

## Colours

| Token | Hex |
|---|---|
| Purple | `#6B4FA0` |
| Cyan | `#5BB8D4` |
| Cyan light (white logo) | `#9FD8EA` |
| Ink | `#0B0C0E` |
| Soft | `#3B4046` |
| Faint | `#6B7078` |
| Paper | `#FFFFFF` |
| Mist | `#F5F5F2` |
| Line | `#E6E6E1` |

## Fonts (Google Fonts)

- Headings: Sora 600/700
- Body: Hanken Grotesk 400–600
- Wordmark: Bricolage Grotesque 700

## Usage guidelines

- Do not alter colours, proportions, or add effects.
- Keep clear space around the logo.
- Use the colour mark on white/light backgrounds and the white mark on dark backgrounds.
- Keep file names stable; add new files rather than renaming, since other sites link here.

## Trademark

The Mira Software name and logo are trademarks of **Mira Software Solutions**.
© 2025 Mira Software Solutions. All rights reserved.

Website: https://www.mirasoftware.co.za
