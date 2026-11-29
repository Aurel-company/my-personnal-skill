# Interface craft: concept index

Each concept has: **what it is**, **the rule**, **how to apply it**, **the common failure**. The detail lives in the category file; this index only routes and ranks.

**To add a concept**: add a `## <Concept>` block (Rule / Apply / Failure) to the matching category file, then add one row here. `SKILL.md` does not change.

Severity is the review order used by the workflow. The condition after the letter says when a concept rises to that level. `—` means the concept had no severity assigned: treat it as P2.

- **P0** breaks use
- **P1** felt by everyone
- **P2** felt by designers

## Typography: [typography.md](typography.md)

| Concept | Use when | Severity |
|---|---|---|
| Line length (measure) | any block of body text | P1 when > 80ch |
| Leading (line height) | any text, per size | — |
| Tracking (letter-spacing) | display type, small text, ALL CAPS | — |
| Kerning | display type, wordmarks | P2 |
| x-height | pairing fonts, fallback stacks | P2 |
| Widows and orphans | headings, captions, paragraphs | P1 |
| Tabular numbers | tables, prices, timers, counters | P1 when digits jitter |

## Geometry, icons and touch: [geometry-icons-touch.md](geometry-icons-touch.md)

| Concept | Use when | Severity |
|---|---|---|
| Optical centre | play icons, icons in buttons, text in buttons, hero content | P2 |
| Concentric radius | rounded element inside a rounded element | P2 |
| Matched icon weight | icons beside text | P2 |
| Touch target | any tappable element | P0 when < 24px |
| Safe area | fixed bars, sheets, sticky CTAs | P0 when content sits under the notch or home indicator |
| Dynamic viewport | full-height layouts on mobile | P0 when the primary action is hidden by `100vh` under the toolbar |

## Color, surfaces and depth: [color-surfaces.md](color-surfaces.md)

| Concept | Use when | Severity |
|---|---|---|
| OKLCH palettes | defining a color scale or semantic palette | P2 |
| OKLCH gradients | any gradient between distant colors | P1 when the middle turns gray |
| Alpha borders | borders and dividers on varied backgrounds | P2 |
| Masked edges | scroll lists, carousels, clamped text | P1 when a colored overlay is used over variable backgrounds |
| Dark mode depth | dark surfaces and elevation | P1 when all surfaces are flat and identical |

## Motion: [motion.md](motion.md)

| Concept | Use when | Severity |
|---|---|---|
| Origin-aware animation | popovers, menus, modals, toasts | P1 when the transform-origin is wrong |
| Interruptible animation | any state that can toggle or be dragged | P0 when it blocks input; P1 when it is not interruptible |
| Stagger | several items entering together | P2 |
| Shared element transition | same object in two views | — |
| Blurred icon swap | an icon that changes in place | P2 |

## Interaction and state: [interaction-state.md](interaction-state.md)

| Concept | Use when | Severity |
|---|---|---|
| Affordance | any interactive element | P1 when states or affordance are missing |
| Combobox | more than ~7-10 options | P0 when unusable by keyboard |
| Optimistic update | actions that almost always succeed | P0 when used on a destructive action |
| Progressive disclosure | dense settings, advanced options | — |
| Layout shift | images, async content, banners, fonts | P0 when it hits a primary action |

## Bottom sheet: [bottom-sheet.md](bottom-sheet.md)

| Concept | Use when | Severity |
|---|---|---|
| When to use a sheet | choosing between sheet, full-screen modal, alert or tab bar | P1 when a long form or the main navigation lives in a sheet |
| Sheet height and detents | any bottom sheet, its snap points, keyboard and inner scroll | P1 when inner scroll and sheet drag fight; P2 for fixed heights or a 100% sheet |
| Sheet anatomy | grabber, header, scrim, surface, primary button | P0 when the primary action sits under the keyboard or the home indicator |
| Sheet motion and gesture | opening, closing, dragging between detents | P1 when the release ignores velocity or the sheet is not interruptible |
| Navigation inside a sheet | an option in a sheet needs a sub-choice | P1 when a sheet opens over a sheet |
| Dismissal and unsaved input | closing a sheet that holds input | P0 when input is lost on dismiss |
| Sheet accessibility | any modal sheet | P0 when the sheet can only be closed by a gesture |

## Mobile forms: [mobile-forms.md](mobile-forms.md)

| Concept | Use when | Severity |
|---|---|---|
| Form layout | any form on a phone | P1 when the placeholder is the only label |
| Choice fields | a field where the user picks from options | P1 when a web-style dropdown or calendar is used |
| Keyboard zone | any form with text input | P0 when the focused field or the primary action is hidden by the keyboard |
| Form steps | forms with more than ~6 fields or more than one screen of input | P0 when input is lost going back or on interruption; P2 when split too much |
| Form validation | any form that can reject input | P1 when errors show while typing, only in an alert, or behind a disabled button |
| Form motion | focus, errors, submit, step changes | P2; P1 when something animates while the user types |

## Mobile navigation: [mobile-navigation.md](mobile-navigation.md)

| Concept | Use when | Severity |
|---|---|---|
| Thumb zone | placing actions on a phone screen | P1 when the primary action is only reachable at the top |
| Tab bar | an app with top-level destinations | P1 when tabs lose their state or labels are hidden |

## Feedback and loading: [feedback-loading.md](feedback-loading.md)

| Concept | Use when | Severity |
|---|---|---|
| Skeleton | content that loads from the network | P2; P1 when a full-screen spinner replaces it |
| Loading delay and minimum duration | any loading indicator | P2; P1 when indicators flash on every tap |
| Toast, snackbar or banner | confirming an action, showing an app state, reporting an error | P1 when an error that needs action disappears on its own |
| Undo over confirmation | reversible actions (archive, delete to trash, move) | P2; P1 on frequent actions |

## Touch and gestures: [touch-gestures.md](touch-gestures.md)

| Concept | Use when | Severity |
|---|---|---|
| Press state | any tappable element on touch screens | P1 when a tap gives no immediate feedback |
| Gesture conflicts | swipes, carousels, drags, maps, nested scroll | P0 when back or scroll becomes impossible |
