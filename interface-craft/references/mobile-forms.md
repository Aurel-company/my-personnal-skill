# Mobile forms

How to design a form that works with one thumb and a keyboard covering half the screen. Values are starting points. Related concepts, not repeated here: Bottom sheet, Combobox, Progressive disclosure, Touch target, Safe area. Keyboard types and autofill hints per field, and web-to-mobile form mappings: `forms-and-input.md` in the `web-to-mobile-app` skill.

## Form layout
- **Rule**: one column, a **label that is always visible**, and fields big enough to hit and read.
- **Apply**:
  - One field per row; side by side only for very short pairs (expiry month / year, dial code / number).
  - Label above the field. The placeholder is only a format example ("06 12 34 56 78"), never the label: it disappears as soon as the user types.
  - Floating labels: avoid by default (small text, low contrast, motion on every focus). If the brand insists, the floated label stays readable and never overlaps the input.
  - Field height at least 44 pt (iOS) / 48 dp (Android), the whole width tappable. On the mobile web, input text at least 16 px, or iOS zooms on focus.
  - Mark the minority: if almost everything is required, label the rest "(optional)", and the other way round.
  - Help text under the field, visible before any error; never only in a tooltip.
  - Group related fields under a group title; more space between groups than between fields.
- **Failure**: a placeholder-only field that leaves the user guessing what they were typing; two inputs squeezed side by side on a 375 pt screen.

## Choice fields
- **Rule**: **never a web-style dropdown.** The component depends on the number of options.
- **Apply**:
  - **2 to 3 options** (sometimes 4): no picker, the options are visible inline (segmented control, radio buttons, chips). Zero taps to see the choice.
  - **About 4 to 7**: native menu (iOS pull-down, Android exposed dropdown menu) or a **bottom sheet** with the list; the sheet wins when options have a description or an icon.
  - **More than about 7 to 10**: sheet at its large detent, or a full screen, with **search** at the top (see Combobox).
  - **Date and time**: the platform's native picker, never a web calendar.
  - **Multiple choice**: sheet or screen with checkmarks and a "Done" button, or chips.
  - The row that opens a choice shows label + current value + chevron; the whole row is tappable.
  - Default to the most likely value when it is safe; otherwise "Choose", never a fake value.
  - A single choice closes the sheet and returns to the form; focus moves to the next field.
  - Inside a form that is already in a sheet, the choice replaces the sheet's content with a back button (see Bottom sheet, Navigation inside a sheet).
- **Failure**: a dropdown for "Yes / No"; 200 countries in a wheel picker with no search.

## Keyboard zone
- **Rule**: while the keyboard is up, the **focused field, its label, its error and the primary action stay visible above it**.
- **Apply**:
  - Scroll the focused field into view with a margin of ~16-24 pt above the keyboard, including its label and error.
  - Primary button **pinned above the keyboard**, moving with it, and resting above the safe area when the keyboard closes. On small screens, or when a pinned bar would eat too much space, put the action in the navigation bar instead ("Next", "Save" at the trailing side).
  - Return key: "Next" on every field in visual order, "Send" / "Done" / "Go" on the last one, which submits.
  - The right keyboard and autofill hint for each field (email, phone, one-time code, amount, address, new password).
  - The keyboard closes on a tap outside or a scroll down; it never traps the user.
  - Android edge-to-edge: handle the keyboard (IME) inset explicitly; it is no longer automatic.
- **Failure**: typing blind into a field hidden behind the keyboard; a "Continue" button that only appears after closing the keyboard.

## Form steps
- **Rule**: **reduce before splitting**, then split by **topic**, not by a field count.
- **Apply**:
  - Reduce first: drop optional fields, derive what can be derived (city from postal code, country from locale), prefill from the account and the device (autofill, contacts, location), hide advanced options (see Progressive disclosure).
  - Split when more than about 6 fields remain, or the form is more than one screen with the keyboard up.
  - **One topic per step**: identity, address, payment… Fields that belong together stay together (an address is one step, 3 to 5 fields).
  - **One question per step** for important or sensitive decisions (amount, plan) and for a low-friction first step.
  - Do not split a login, a search or a form of 3 fields or fewer.
  - Progress ("Step 2 of 4" or a bar) and a clear step title.
  - Back at the top leading side keeps the data; "Continue" at the bottom.
  - Save a draft at each step; after an interruption, reopen on the same step.
  - A **review step** with an "Edit" link per block before any irreversible submit.
  - One-time code: autofill from the SMS, paste accepted, submit automatically when complete.
  - Password: a "show" toggle instead of a second "confirm password" field.
  - A modified form asks "Keep editing / Discard" before closing.
- **Failure**: an address split over three screens; a 15-field form on one scrolling page with the keyboard covering every second field; data lost when going back.

## Form validation
- **Rule**: validate **at the right moment, next to the field, in words that say how to fix it**.
- **Apply**:
  - Format errors on blur; while typing, only positive or progressive feedback (password strength, character count); everything else on submit.
  - The error sits under its field, in plain language ("The email needs an @"), never a generic alert.
  - On submit: scroll to the first error, focus it, announce it to screen readers.
  - Avoid disabled submit buttons: they explain nothing. Keep the button active and show the errors on tap.
  - Server errors mapped to their field when possible.
  - The error disappears as soon as the value becomes valid, without waiting for blur.
- **Failure**: "Invalid email" in red after the first letter; a grey "Continue" button and no clue what is missing.

## Form motion
- **Rule**: motion shows **focus, errors, step changes and success**; **nothing moves while the user types**.
- **Apply**:
  - **Focus**: border or fill change in 100-150 ms ease-out, no size jump.
  - **Floating label** (if used): translate + scale in ~150 ms, never over the typed text.
  - **Error message**: height expands and text fades in, ~150-200 ms; content below slides, it does not jump.
  - **Rejected submit**: a small horizontal shake of the field or the button (~3 oscillations of 4-6 px, ~300 ms) plus an error haptic. Never pulse an error.
  - **Submitting button**: spinner inside the button, fixed width, no double submit; then a check ~150-250 ms.
  - **Step change**: the new step enters from the trailing side, the old one leaves to the leading side (~250-300 ms or a spring), reversed on back, mirrored in RTL.
  - **Progress bar**: advances with the step, ~300 ms.
  - **Revealed fields** (an option that shows more fields): height + fade ~200 ms; focus does not jump to them on its own.
  - **Keyboard**: content and the pinned button follow the system keyboard's own curve and duration, not a separate easing.
  - **Final success**: a checkmark or a confirmation screen with a success haptic.
  - **Reduced motion**: short fades instead of slides, no shake.
- **Failure**: fields that stagger in every time the form opens; a label animation that lags behind fast typing; a shake on every keystroke error.
