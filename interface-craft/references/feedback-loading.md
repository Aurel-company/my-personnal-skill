# Feedback and loading

How the app shows that it is working, that something happened, and how to take it back. Values are starting points. Related concepts, not repeated here: Optimistic update, Layout shift, Form motion.

## Skeleton
- **Rule**: while content loads, show a **skeleton with the shape of the content to come**, not a spinner over a blank screen.
- **Apply**:
  - Same layout as the loaded content: same rows, image boxes, line lengths (vary line widths, last line shorter), same spacing. The content replaces it without moving anything (see Layout shift).
  - Neutral fill close to the surface color; a slow, subtle shimmer (~1.5-2 s per pass) or a gentle pulse, or nothing. Disable the shimmer under reduced motion.
  - Show cached content first when it exists; the skeleton is only for content never loaded.
  - Only the part that loads gets a skeleton: navigation, titles and known data appear at once.
  - Short lists: as many skeleton rows as fit on the screen, not a fixed 3.
  - Not for actions (submit, save): those use an indicator in the button.
  - Respect the loading delay (see Loading delay and minimum duration): no skeleton for content that arrives in under ~300 ms.
- **Failure**: a full-screen spinner on every navigation; a skeleton with 3 generic grey bars that jumps when the real layout arrives.

## Loading delay and minimum duration
- **Rule**: **do not show a loading indicator for what is fast, and do not flash it for what is almost fast.**
- **Apply**:
  - Under ~100 ms: the result feels instant; show nothing.
  - Show an indicator (skeleton, spinner, button spinner) only after a **delay of ~300 ms**.
  - Once shown, keep it at least **~500 ms**, so it never flashes on and off.
  - Over ~1 s: the indicator says what is happening if it is not obvious; over ~10 s: progress or an estimate, and a way to cancel or leave.
  - Keep the previous content visible while refreshing (pull to refresh, filter change) instead of blanking the screen.
  - Pressed and selected states are immediate, even when the result is not (see Press state).
- **Failure**: a spinner that blinks for 80 ms on every tap; a 15-second wait with an indeterminate spinner and no way out.

## Toast, snackbar or banner
- **Rule**: each message goes in the place that matches its **importance and lifetime**; anything the user must act on never disappears on its own.
- **Apply**:
  - **Inline message**: errors and information tied to one element (field, card, list) sit next to it. First choice.
  - **Snackbar / toast**: short confirmation of an action ("Archived"), at most one action ("Undo"), at the bottom **above the tab bar and the keyboard**, one at a time (a new one replaces the old one).
  - Duration: ~4 s for a short message, up to ~10 s with an action; it does not auto-dismiss while touched or while a screen reader is reading it; swipe to dismiss.
  - **Banner**: a persistent state of the app or the screen (offline, sync paused, trial ending), at the top of the content, stays until the state changes or the user dismisses it.
  - **Alert / dialog**: only for a decision the user must make now.
  - Errors that need an action (payment failed, upload failed) never live only in a toast.
  - Announced to screen readers (live region / accessibility announcement).
  - iOS has no system toast: prefer inline feedback, a banner or a short in-app HUD; Android: Material snackbar.
- **Failure**: "Payment failed" in a toast that disappears after 3 s; a toast hidden behind the keyboard; three stacked toasts.

## Undo over confirmation
- **Rule**: for a **reversible** action, do it at once and offer **Undo**, instead of asking "Are you sure?" first.
- **Apply**:
  - Archive, delete to trash, remove from list, mark as read, move: apply immediately (see Optimistic update), show a snackbar with "Undo" for ~5-10 s.
  - Undo restores exactly the previous state (position in the list, selection).
  - Delay the irreversible part on the server until the undo window closes, or keep a trash with restore.
  - Keep a confirmation only for actions that cannot be undone or that are expensive to redo (delete account, send money, send to many people), and name the action in the button ("Delete 12 photos", not "OK").
  - Bulk actions: one undo for the whole batch.
  - Haptic: light impact on the action; nothing extra on undo.
- **Failure**: a confirmation dialog on every swipe-to-archive; an "Undo" that brings the item back at the bottom of the list.
