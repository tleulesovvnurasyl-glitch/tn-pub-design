# tn pub tokens

Source: screenshots of the Figma file "tn pub - Java Learning". Values with `~` are estimated by eye and must be confirmed in Figma (Design panel / Variables). Update this file when confirmed.

## Colors

| Token | Value | Use |
|---|---|---|
| bg | `#FFFFFF` | screen background |
| surface | `~#EFEAFD` | hero block, input fields |
| accent | `~#7752E5` | logo, primary button fill, links, hero text |
| text-primary | `~#111111` | titles |
| text-secondary | `~#6B6B80` | body text, labels |
| on-accent | `#FFFFFF` | label on primary button |
| error | `~#D93B3B` | wrong answer, compile error, invalid field |
| success | `~#1F9D55` | correct answer, run success |

## Typography (Inter)

| Style | Weight | Size | Use |
|---|---|---|---|
| logo | Regular | ~16 | `tn pub` |
| hero | Regular | ~20 | text inside hero block (accent) |
| title | Bold | ~16-18 | screen title, 2 lines max |
| body | Regular | ~10-12 | descriptions, list rows, form text |
| label | Regular | ~10 | field labels |
| button | Regular | ~12 | primary button label |
| nav / link | Regular | ~9-10 | bottom nav, text links |
| code | Monospace | ~10 | code block and console |

Line height: Auto. Letter spacing: 0%. Confirmed in Figma: font Inter, Regular 16 on the selected text, line height Auto, spacing 0%.

## Spacing and layout

- Horizontal screen padding: ~28 (code block selected at X = 28).
- Vertical rhythm: logo -> hero ~ 24 -> title ~ 24 -> content ~ 16 -> button pinned near the bottom -> link/nav.
- Primary button height: ~28-32 at 26% zoom, i.e. standard 48-ish touch height. Confirm.
- Corner radius: 0 everywhere (confirmed: frames show radius 0).
- Fill of frames: `#FFFFFF`, opacity 100%, Clip content on.
- Prefer a 4-based scale for any new spacing: 4, 8, 12, 16, 24, 32.

## Frame sizes

- Desktop: 1440 x 1024 (confirmed, frame "25 - Desktop - Dashboard").
- Mobile: ~360 wide, tall phone aspect (~0.46). Confirm exact width/height in Figma.
