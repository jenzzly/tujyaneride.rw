# Tujyane Ride — Brand sheet

One identity everywhere: website, app, admin. Derived from the original
logo (`assets/logo.jpeg`): orange TJY monogram in a broken ring with car
and road, TUJYANE wordmark, "LET'S GO TOGETHER".

## Logo files (assets/brand/)
- `logo-mark.svg` — simplified scalable mark (ring + TJY + road)
- `logo-lockup.svg` — mark + TUJYANE + tagline
- `logo-mark-mono-black.svg` / `logo-mark-mono-white.svg` — one-colour
- `favicon.svg` — scalable favicon (live)
- PNG set prepared (favicon-32, apple-touch 180, icon 192/512/1024, og-image 1200x630): binary files must be committed from a local checkout — the GitHub connector corrupts binary uploads, so they are staged with the brand pack, not yet in repo. Site references logo.jpeg until they land.
- Original detailed logo stays at `assets/logo.jpeg`

## Colours (original palette — do not invent new)
| Name | Hex | Use |
|---|---|---|
| Amber | #FF7A1A | Gradient start, accents |
| Deep orange | #E8480C | Gradient end, primary actions, theme colour |
| Ink | #1A1712 | Text, dark surfaces |
| Ink soft | #574F45 | Secondary text |
| Paper | #FDFBF7 | Page background |
| Card | #F4F0E8 | Card background |
| Line | #E7DFD1 | Borders |

Gradient: `linear-gradient(120deg, #FF7A1A, #E8480C)`.

## Fonts
- Display/headings: Archivo Expanded (600/700/800), fallback Arial Narrow
- Body: Inter (400/500/600/700), fallback Helvetica Neue/Arial

## Usage
- Clear space around the mark: at least the height of the "T" bar.
- Minimum size: mark 24px, lockup 120px wide.
- On photos/dark: use mono-white. On paper/light: gradient or mono-black.
- Never recolour outside the palette, stretch, rotate, or add shadows.
- Wordmark is always TUJYANE; tagline "LET'S GO TOGETHER".
