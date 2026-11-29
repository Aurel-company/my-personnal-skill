# Forms and input

Used at steps 1 and 4: what is specific to turning a **web** form into a mobile form (keyboard types and autofill per field, keyboard handling per stack, web control → mobile control, web form → mobile form). The design rules are not repeated here: they live in the `interface-craft` skill, category **Mobile forms** (form layout, choice fields, keyboard zone, form steps, form validation, form motion), and **Bottom sheet**. Native pickers per platform: [platform-conventions.md](platform-conventions.md). Keyboard covering inputs as an anti-pattern: [mobile-anti-patterns.md](mobile-anti-patterns.md).

## Design rules: where they live

| Topic | `interface-craft` concept |
|-------|---------------------------|
| One column, visible labels, field size, help text | Form layout |
| Which control for a choice, by number of options | Choice fields |
| Field, label, error and primary button above the keyboard; return key order | Keyboard zone |
| Reduce, then split by topic; progress, drafts, review step | Form steps |
| When and where to show errors | Form validation |
| Focus, errors, submit, step transitions | Form motion |
| Form in a sheet or full screen | Bottom sheet: When to use a sheet |

## Keyboard and autofill per field type

| Field | iOS keyboard / `textContentType` | Android `inputType` / autofill hint | Web equivalent (`type`, `inputmode`, `autocomplete`) |
|-------|----------------------------------|-------------------------------------|------------------------------------------------------|
| Email | `.emailAddress` / `.emailAddress` (`.username` on login) | `textEmailAddress` / `emailAddress` | `type=email`, `autocomplete=email` |
| Password (login) | default / `.password` | `textPassword` / `password` | `autocomplete=current-password` |
| Password (sign-up) | default / `.newPassword` (strong password suggestion) | `textPassword` / `newPassword` | `autocomplete=new-password` |
| One-time code | `.numberPad` / `.oneTimeCode` | `number` / `smsOTPCode` (or SMS User Consent API) | `inputmode=numeric`, `autocomplete=one-time-code` |
| Phone | `.phonePad` / `.telephoneNumber` | `phone` / `phoneNumber` | `type=tel`, `autocomplete=tel` |
| Integer | `.numberPad` | `number` | `inputmode=numeric` |
| Decimal, amount | `.decimalPad` | `numberDecimal` | `inputmode=decimal` |
| URL | `.URL` / `.URL` | `textUri` | `type=url` |
| Name | default, capitalize words / `.name`, `.givenName`, `.familyName` | `textPersonName` / `personName`, `personGivenName` | `autocomplete=name`, `given-name` |
| Address | default / `.fullStreetAddress`, `.postalCode`, `.addressCity` | `textPostalAddress` / `postalAddress`, `postalCode` | `autocomplete=street-address`, `postal-code` |
| Card number | `.numberPad` / `.creditCardNumber` | `number` / `creditCardNumber` | `autocomplete=cc-number` |
| Search | `returnKeyType = .search` | `imeOptions=actionSearch` | `type=search`, `enterkeyhint=search` |
| Long text | default, sentence capitalization | `textMultiLine \| textCapSentences` | `<textarea>` |

Disable autocorrect and autocapitalization on emails, usernames, codes and URLs. For card payment, prefer the payment provider's native sheet or Apple Pay / Google Pay over raw card fields.

## Keyboard handling by stack

How to implement the Keyboard zone rule on each stack.

| Rule | iOS | Android | Cross-platform |
|------|-----|---------|----------------|
| Focused field stays visible | Keyboard layout guide, scroll view insets | Edge-to-edge: handle the IME inset (`WindowInsets.ime`), or `adjustResize` | RN: `KeyboardAvoidingView` or a keyboard controller library; Flutter: `resizeToAvoidBottomInset` |
| Primary button stays reachable | Pinned above the keyboard, or in the navigation bar | Pinned above the keyboard, or in the top app bar | Same |
| Dismiss | Scroll or tap outside dismisses the keyboard | Same; system back closes the keyboard first | Same |

## Web control to mobile control

Thresholds follow the Choice fields concept in `interface-craft`.

| Web input | Mobile |
|-----------|--------|
| `<select>` with 2 to 3 options | Options visible inline: segmented control, radio buttons, chips |
| `<select>` with about 4 to 7 options | Native menu (iOS pull-down, Android exposed dropdown) or bottom sheet |
| `<select>` with many options | Bottom sheet at its large detent or a selection screen, with search |
| Date, time | Native date / time picker |
| Multi-select | Sheet or screen with checkmarks and "Done", or chips |
| File input | Camera, photo picker, document scanner, Files (see `native-capabilities.md`) |
| Range | Slider with visible value, or stepper for small integers |

## Web form to mobile form

| Web form | Mobile version |
|----------|----------------|
| Sign-up | Email or social / Sign in with Apple, passkey creation, minimal fields; profile completed later |
| Checkout | Apple Pay / Google Pay first; saved address; steps: cart → delivery → payment → review |
| Advanced search | Search field plus filters in a sheet; saved searches; recent searches |
| Settings page | Grouped list; each setting is a toggle, a picker row or a pushed screen; saved instantly |
| Content creation (post, listing, ticket) | Full-screen modal; camera and photos first; steps for long content; server draft |
| Contact / support form | Prefilled user and device info, category picker, attachment from screenshot |
