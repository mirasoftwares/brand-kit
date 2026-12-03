# Mira Software brand kit

Logos, colours and fonts for Mira Software Solutions, in one public place so any project, email signature or partner listing can link to them by URL.

Preview page: `index.html` (served at `https://brand.mirasoftware.co.za` once GitHub Pages is on).

## Use it

Raw GitHub URLs work today:

```html
<link rel="stylesheet" href="https://raw.githubusercontent.com/mirasoftwares/brand-kit/main/brand.css">
<img src="https://raw.githubusercontent.com/mirasoftwares/brand-kit/main/logo/mira-mark.svg" alt="Mira Software" width="32" height="32">
```

With GitHub Pages on the custom domain (preferred, correct content types and caching):

```html
<link rel="stylesheet" href="https://brand.mirasoftware.co.za/brand.css">
<img src="https://brand.mirasoftware.co.za/logo/mira-mark.svg" alt="Mira Software" width="32" height="32">
```

```js
const brand = await fetch("https://brand.mirasoftware.co.za/brand.json").then(r => r.json());
```

## Files

| Path | What |
|---|---|
| `brand.css` | CSS variables (`--mira-*`) + Google Fonts import |
| `brand.json` | Same tokens as JSON |
| `logo/mira-mark.svg` | Mark, colour (light backgrounds) |
| `logo/mira-mark-white.svg` | Mark, white (dark backgrounds) |
| `logo/mira-mark[-white]-{64,128,256,512,1024}.png` | Mark as PNG |
| `logo/mira-logo-horizontal[-white].png` | Mark + "Mira Software" |

### Older file names (kept so existing links keep working)

| Path | Now contains |
|---|---|
| `logo/mira-logo-full.png` | Horizontal logo (same as `mira-logo-horizontal.png`) |
| `logo/mira-logo-dark-bg.png` | Horizontal logo, white (same as `mira-logo-horizontal-white.png`) |
| `logo/mira-logo-icon.png` | Mark, 512 px (same as `mira-mark-512.png`) |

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
- Colour logo on light backgrounds, white logo on dark backgrounds.
- For avatars and favicons, use the mark.

## Changing the brand

Edit `brand.css` and `brand.json` together and push to `main`; every site that links here picks up the change. Keep file names stable: add new files rather than renaming.

## Trademark

The Mira Software name and logo are trademarks of **Mira Software Solutions**. See `LICENSE`.
© 2025 Mira Software Solutions. All rights reserved.

Website: https://mirasoftware.co.za
