---
name: tn-pub-design
description: Design system for "tn pub", a Kazakh-language mobile and desktop app for learning Java (lessons, code editor practice, quizzes). Use whenever creating, editing or reviewing any tn pub screen, layout, UI component, Figma frame or HTML/CSS for this app: onboarding, auth, dashboard, courses, lessons, practice, quiz, profile, empty and error states.
---

# tn pub design system

App: **tn pub** - learn Java in short lessons, practice in a code editor, take quizzes.
UI language: **Kazakh** (Cyrillic). Keep all UI copy in Kazakh unless told otherwise.
Style: minimal, flat, white background, one violet accent, lots of whitespace. No shadows, no gradients, no decoration.

Details: `references/tokens.md` (colors, type, spacing, sizes), `references/screens.md` (screen catalog and copy patterns).
Values marked `~` were read from screenshots, not from Figma variables. Confirm them in Figma and fix `tokens.md` if they differ.

## Hard rules

1. Font is **Inter** only. Code is shown in a monospace font, in the same small size as body text.
2. One accent color: violet (`accent`). Never add a second brand color.
3. Semantic colors only for state: red = error / wrong answer, green = success / correct answer. Never use them for decoration.
4. Backgrounds are white (`bg`). Hero blocks and input fields use the pale lavender (`surface`). Nothing else gets a fill.
5. Corners are square (radius 0). Do not round buttons, inputs, cards or blocks.
6. No shadows, borders-as-decoration, gradients or illustrations. The hero block is a flat `surface` rectangle with one line of accent-colored text.
7. Every screen has exactly **one primary button**, full width, `accent` fill, white label. A secondary action is a plain accent-colored text link under it, never a second filled button.
8. Titles are bold and short (1-2 lines, line break after the first phrase). Body text is small and gray.
9. Mobile screens always show the logo text `tn pub` at the top-left in accent color. App screens (not auth/onboarding) end with the bottom nav: **Үй · Курстар · Практика · Профиль**.
10. Do not invent new components. If something is missing, compose it from the pieces below and tell the user what you composed.

## Screen anatomy (mobile)

Top to bottom, all inside the same horizontal padding:
1. Logo `tn pub` (accent, regular).
2. Hero block: `surface` rectangle, one line of accent text (screen name, step "01 / 03", progress "04 / 12", or status like "Дұрыс жауап!").
3. Title: bold, dark, max 2 lines.
4. Content: small gray body text, list rows, radio options, form fields, or code block.
5. Primary button (pinned near the bottom).
6. Secondary text link or bottom nav (small, accent).

## Components

- **Primary button**: full width, accent fill, white label, radius 0, label is an action verb ("Бастау", "Жалғастыру", "Кіру", "Тестке өту").
- **Text link**: small, accent, centered under the button.
- **Hero block**: see anatomy item 2. Height about 1/9 of the screen.
- **Input field**: `surface` fill, small gray label above the value, e.g. `Email` / `hello@example.com`. Error state: label and helper text turn red, with a short red message under the field.
- **Radio option**: small circle + gray label; selected = filled circle in dark gray/accent. Used for level, daily goal, quiz answers.
- **List row**: small text row, numbered ("01 Java негіздері", "1. Java деген не?"). Current item is marked with a filled bullet, done items with a check.
- **Code block**: monospace, small, left-aligned, file name `Main.java` above in accent. Result lines below: `Console` label, output in dark; compile error text in red; success line in green with a check.
- **Feedback block** (quiz/practice result): `Таңдалған жауап: ...` plus a one-line explanation. Wrong = red, correct = green, then a primary button ("Қайта ойлан" / "Келесі сұрақ").
- **Bottom nav**: four text items, small, spaced evenly. No icons. The current item is accent, the others gray.

### States (from the Figma UI kit v2)

- Primary button: `Disabled` = accent at 40% opacity while required input is missing (e.g. quiz with no answer selected). Never a gray or second color.
- Input field: `Focus` = 1.5 px accent outline; `Error` = red label, red outline and a red helper line; `Filled` = value in dark text, `Default` = placeholder in gray.
- Code block: console result `Success` = green line with a check, `Error` = red compiler message.
- List row: `Todo` ○ gray, `Current` ● accent, `Done` ✓ green.
- Figma file and component/variant names: `references/tokens.md` section "Figma UI kit".

## Which pattern for which screen

| Need | Pattern |
|---|---|
| Intro / step flow | Hero shows "01 / 03", title is a question, radio options, button "Жалғастыру", link to skip/back |
| Login / sign up / reset | Hero shows a friendly phrase, form fields, one button, link to the other auth screen |
| Validation error | Same screen, red label + red helper text, button text changes to a retry ("Қайта кіру", "Түзетіп, тіркелу") |
| Course / lesson | Hero shows code ("Java • 01", "04 / 12"), numbered list or theory text, button "Практикаға өту" |
| Practice | Hero "Java editor", code block, console output, button "Іске қосу" / "Түзету және іске қосу" / "Тестке өту" |
| Quiz | Hero "Тест • 1 / 5", question as title, 4 radio options, button "Жауапты тексеру" |
| Result / success | Hero with praise ("Жарайсың!", "Дұрыс жауап!"), small stats, button to continue |
| System state | Hero with status ("Байланыс жоқ", "Іздеу"), explanation, one retry button |
| Desktop | 1440 x 1024, top nav row instead of bottom nav, same tokens, two-column content |

## Copy rules

- Kazakh, informal "сен" form, short sentences, no exclamation marks except in praise or success.
- Buttons: 1-3 words, verb first.
- Numbers use "/" for progress ("04 / 12", "1 / 5") and "•" as separator ("Java • 01", "Тест • 1 / 5").
- Placeholder user: Аружан. Placeholder email: hello@example.com.

## Workflow

1. Identify the screen type in the table above; reuse its pattern.
2. Pull exact values from `references/tokens.md`.
3. Build the screen following the anatomy order; do not add elements outside it.
4. Check against the hard rules (one accent, one primary button, radius 0, Inter, Kazakh).
5. If the request needs something not covered, say so and propose the closest composition.
