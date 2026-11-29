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

Current: "tn pub - UI Kit v2" (2.0.0): https://www.figma.com/design/KFMpdnCG4ygxRM2MDX65gp
Old (1.1.0, other Figma account, superseded): https://www.figma.com/design/4enjfxOCWWu06hVvFLdBGt

File has 3 pages (Starter plan limit): `Foundations` (Cover, Read me, Colors, Typography, Spacing & Radius, Changelog), `Components`, `Screens`.
- Variables: `Primitives` (hidden raw palette), `Color` (semantic, aliases: bg, surface, accent, on-accent, text/primary, text/secondary, error, success), `Spacing` (space/4..48, size/button 56, size/screen-padding 28, radius/none 0). Each has a WEB code syntax `var(--...)`.
- Text styles: Title, Logo, Hero, Body, Label, Button, Nav, Code (sizes as in the table above).
- Components and their variant properties:
  - `Logo`, `Text link`, `Hero block` (no variants)
  - `Primary button`: State = Default / Disabled (Disabled = accent at 40% opacity, used while a form or quiz answer is incomplete)
  - `Input field`: State = Default / Focus (accent outline) / Filled / Error (red label, outline and helper text)
  - `Radio option`: Selected = false / true
  - `List row`: State = Todo / Current / Done
  - `Code block`: Result = None / Success (green) / Error (red)
  - `Feedback block`: Type = Wrong / Correct
  - `Bottom nav`: Active = Үй / Курстар / Практика / Профиль (active item accent, the rest gray)
- Screens page: 01 Welcome, 05 Login, 06 Login invalid, 18 Quiz question, 19 Wrong answer, 16 Compile error, 390 x 844, built only from component instances. Copy their structure for new screens.
- Always bind fills to `Color` variables and text to the styles; never hardcode hex.

## Component names (for Figma and code)

`Primary button`, `Text link`, `Hero block`, `Input field`, `Radio option`, `List row`, `Code block`, `Feedback block`, `Bottom nav`, `Logo`.
Use these exact names when describing or building screens.
