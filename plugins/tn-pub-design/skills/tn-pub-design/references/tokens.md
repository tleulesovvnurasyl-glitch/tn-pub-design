# tn pub tokens

Source: Figma file "tn pub - Java Learning" (values confirmed by the author) plus screenshots. Values marked `~` are scaled estimates, not read from Figma.

## Colors

| Token | Value | Use |
|---|---|---|
| bg | `#FFFFFF` | screen background |
| surface | `~#EFEAFD` | hero block, input fields |
| accent | `#7654E8` | logo, primary button fill, links, hero text (confirmed) |
| text-primary | `~#111111` | titles |
| text-secondary | `~#6B6B80` | body text, labels |
| on-accent | `#FFFFFF` | label on primary button |
| error | `~#D93B3B` | wrong answer, compile error, invalid field |
| success | `~#1F9D55` | correct answer, run success |

## Typography (Inter)

| Style | Weight | Size | Use |
|---|---|---|---|
| title | Bold | 28 (confirmed) | screen title, 2 lines max |
| logo | Regular | ~28 | `tn pub` |
| hero | Regular | ~36 | text inside hero block (accent) |
| body | Regular | ~18 | descriptions, list rows, form text |
| label | Regular | ~16 | field labels |
| button | Regular | ~20 | primary button label |
| nav / link | Regular | ~16 | bottom nav, text links |
| code | Monospace | ~16 | code block and console |

Line height: Auto. Letter spacing: 0%.
The `~` sizes are the title size (28) scaled by the ratios seen on the screens. Check them in Figma and replace.

## Spacing and layout

- Frame: mobile 390 x 844 (confirmed), desktop 1440 x 1024 (confirmed).
- Horizontal screen padding: 28.
- Corner radius: 0 everywhere. Frame fill `#FFFFFF`, clip content on.
- Primary button: full width (390 - 2 x 28 = 334), ~56 high, pinned near the bottom.
- Spacing scale (multiples of 4): 4, 8, 12, 16, 24, 32, 48.
- Vertical rhythm: logo -> hero 32, hero -> title 32, title -> content 24, content -> button flexible, button -> nav 24.

## Figma UI kit

File "tn pub - UI Kit": https://www.figma.com/design/4enjfxOCWWu06hVvFLdBGt
- Variables: `Primitives` (hidden raw palette), `Color` (semantic, aliases: bg, surface, accent, on-accent, text/primary, text/secondary, error, success), `Spacing` (space/4..48, size/button 56, radius/none 0).
- Text styles: Title, Logo, Hero, Body, Label, Button, Nav, Code (sizes as in the table above).
- Components page: Logo, Primary button, Text link, Hero block, Input field (State=Default/Error), Radio option (Selected), List row (State=Todo/Current/Done), Code block, Feedback block (Type=Wrong/Correct), Bottom nav.
- Always bind fills to `Color` variables and text to the styles; never hardcode hex.

## Component names (for Figma and code)

`Primary button`, `Text link`, `Hero block`, `Input field`, `Radio option`, `List row`, `Code block`, `Feedback block`, `Bottom nav`, `Logo`.
Use these exact names when describing or building screens.
