# Bottom sheet

A panel that slides up from the bottom edge of a mobile screen. Apple calls it a *sheet*, Material a *bottom sheet*, web libraries (Vaul, shadcn) a *drawer*. Material's *navigation drawer* is a different component: a side panel for top-level navigation.

Values below are starting points, to adjust for the product. Motion budget by frequency of use: `app-motion`.

## When to use a sheet
- **Rule**: a sheet holds a **short task tied to the current screen**. Anything longer, or anything that needs the whole screen, is not a sheet.
- **Apply**:
  - **Modal sheet**: a choice, filters and sort, 1 to 3 fields, actions on an item, share.
  - **Persistent (non-modal) sheet**: content that stays while the screen behind is used (map results, player, route).
  - **Full-screen modal instead**: long or multi-step forms, rich text, content that needs the full height.
  - **Alert / dialog instead**: confirming a destructive action.
  - **Tab bar instead**: top-level navigation; never a sheet.
  - **Action sheet or context menu**: 2 to 6 actions on an item.
- **Failure**: a 12-field form in a sheet whose keyboard hides half the fields; the app's main navigation hidden in a sheet.

## Sheet height and detents
- **Rule**: a sheet is **as tall as its content**, capped by its highest detent, and **never covers the whole screen**: the screen behind stays visible at the top so the user keeps context.
- **Apply**:
  - Default: fit the content, capped at the top detent.
  - **Detents** (snap points): modal sheet **2 at most**, medium (~50%) and large (~90%). Persistent sheet **3 at most**: peek (~25% or the header height), medium, large.
  - A ~25% detent only makes sense for a persistent sheet: on a small phone it leaves room for a handle and two lines.
  - Large detent: leave a gap at the top (at least the top safe area + 8-16 px), the parent visible behind it.
  - Open at the most useful detent, usually medium; open at large only when the content needs it from the start (search with the keyboard up).
  - Keyboard: when a field is focused, the sheet moves to its large detent or resizes above the keyboard; the field and the primary button stay visible.
  - Inner scroll: at the large detent the content scrolls; at a lower detent, dragging up expands the sheet; dragging down while the content is scrolled to the top moves the sheet down. One gesture, one owner.
  - Landscape and tablet: cap the width (~500-640 px) and center it, or use a popover / side panel; never a sheet stretched across the full width.
- **Failure**: fixed 25 / 50 / 80% heights whatever the content (a 3-row choice in a sheet that is 80% empty); a 100% sheet that hides where the user came from; inner scroll and sheet drag fighting each other.

## Sheet anatomy
- **Rule**: a sheet shows that it can be moved and dismissed, keeps its header and primary action in place, and sits one level above the screen.
- **Apply**:
  - **Grabber**: bar ~36 × 5 px, centered, 6-8 px from the top edge, low contrast. Required when the sheet has several detents or closes by swipe. Hit area at least 44 px tall.
  - **Corners**: rounded on top only, radius 12-28 px matching the visual language, concentric with the device corner (see Concentric radius).
  - **Header**: title centered (iOS) or start-aligned (Android); Close / Cancel at the leading side, the confirm action at the trailing side or as a bottom button. The header stays fixed while the content scrolls.
  - **Scrim** (backdrop): modal sheet, black at ~30-50% opacity in light mode, slightly more in dark. Persistent sheet: no scrim below the medium detent.
  - **Parent recede** (optional, iOS style): the screen behind scales to ~0.92-0.95 with rounded corners, only at the large detent.
  - **Surface**: one elevation level above the screen; in dark mode a lighter surface rather than a shadow (see Dark mode depth).
  - **Bottom**: the sheet background runs to the screen edge; content and buttons stay above the home indicator (see Safe area).
  - **Primary button**: pinned at the bottom of the sheet, above the keyboard and the safe area, never lost in the scroll.
- **Failure**: no grabber on a sheet that only closes by swipe; the confirm button under the home indicator or scrolled out of view.

## Sheet motion and gesture
- **Rule**: a sheet opened by a tap animates; a sheet moved by the finger **follows the finger 1:1 and settles with a spring that keeps the release velocity**. A fixed duration alone is wrong for a draggable surface.
- **Apply**:
  - **Open on tap**: slides from the bottom, ease-out **250-300 ms**, or a spring with no visible bounce.
  - **Close on tap**: ~20% shorter (**200-240 ms**), ease-in or a stiffer spring.
  - **While dragging**: 1:1 tracking, no lag, no smoothing.
  - **On release**: a spring seeded with the finger's velocity, damping ratio close to 1 (no bounce at the detent).
  - **Pick the detent by projection**: current position + velocity projected forward (`position + velocity × ~0.2 s`), then snap to the closest detent to that projected point. A fast flick down closes even from the top.
  - **Dismiss threshold**: past ~half the height of the lowest detent, or a downward flick faster than ~500 px/s.
  - **Past the top detent**: rubber band (resistance that grows with distance), back to the detent on release.
  - **Scrim and parent recede** are driven by the sheet position frame by frame, not by a separate animation.
  - **Interruptible**: a tap or a drag during the animation catches the sheet where it is (see Interruptible animation).
  - **Reduced motion**: short fade (~150 ms) or direct move, no spring, no parent recede.
  - **Haptics**: a light tick when the sheet snaps to a detent during a drag; nothing on a plain open.
- **Failure**: a sheet that animates for 300 ms whatever the flick speed; a sheet that jumps on release; one that ignores input until its open animation ends.

## Navigation inside a sheet
- **Rule**: **never open a sheet on top of a sheet.** When an option needs a sub-choice, **replace the sheet's content** and show a back button.
- **Apply**:
  - Back button at the top leading side (chevron + previous title, or an arrow) in place of Close; the title changes.
  - Transition: the new content enters from the trailing side, the old one leaves to the leading side (~250 ms or a spring), reversed on back, mirrored in RTL.
  - The sheet animates to the new content's height **at the same time** as the content transition, not after it.
  - Back by gesture: edge swipe (iOS) and system back (Android) go back one level; system back at the root closes the sheet.
  - Swipe down or a tap on the scrim closes the whole sheet, at any level.
  - Going back keeps what was chosen or typed on the previous level.
  - Depth: 2 to 3 levels at most. Deeper, or a long sub-flow: a full-screen modal.
  - Exceptions: a destructive confirmation is an **alert over** the sheet, not a level; system pickers (date, photo, share) open with their own native component.
- **Failure**: a stack of three sheets, each dimming the one below; a sub-level that snaps to a new height after its content has already slid in.

## Dismissal and unsaved input
- **Rule**: a sheet is easy to close, and closing it **never loses the user's input silently**.
- **Apply**:
  - Ways to close: swipe down, tap on the scrim, Close / Cancel button, system back (Android), Esc (hardware keyboard).
  - With unsaved input: swipe or scrim tap asks "Keep editing / Discard", or the swipe dismiss is disabled (the sheet resists, then returns).
  - Simple choices (filter, sort, toggle) apply immediately or on "Apply", without a confirmation on close.
  - One sheet at a time: opening another sheet from the screen first closes the current one.
- **Failure**: a half-written comment lost to an accidental swipe; a "Are you sure?" prompt when closing a sort menu.

## Sheet accessibility
- **Rule**: everything a sheet does by gesture is also reachable without one, and a modal sheet owns the focus while it is open.
- **Apply**:
  - On open, focus moves to the sheet's title; on close, it returns to the element that opened it.
  - Modal sheet: the content behind is hidden from screen readers and cannot take focus (`aria-modal="true"` / `inert` on the background on the web, `accessibilityViewIsModal` on iOS).
  - Always a visible Close button: dragging is not available to everyone.
  - Detents exposed as accessibility actions ("Expand" / "Collapse"); the grabber announced as a button that resizes the sheet.
  - Largest text size: the content scrolls and the sheet moves to its large detent rather than truncating text.
- **Failure**: a sheet that can only be closed by swiping; VoiceOver reading the screen behind the sheet.
