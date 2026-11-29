# Mobile navigation

Where things sit on a phone screen and how the top-level navigation behaves. Values are starting points. Related concepts, not repeated here: Touch target, Safe area, Bottom sheet.

## Thumb zone
- **Rule**: the actions used most sit **where the thumb rests**, in the bottom part of the screen; the top corners are the hardest to reach and hold nothing that is needed often.
- **Apply**:
  - Bottom third: primary action, tab bar, frequent controls, the confirm button of a form or sheet.
  - Middle: content and secondary actions.
  - Top: titles, search, status, rare actions (settings, edit). On iOS, Back sits at the top leading corner but the edge swipe gives a reachable alternative; on Android, system back does.
  - Destructive actions away from the primary action and from where the thumb lands by default; never the closest button to the thumb.
  - Large phones: no essential control only in the top corners; prefer bottom bars and sheets for actions that are used often.
  - Left-handed and right-handed: keep primary actions centered or full width rather than in one bottom corner when possible.
- **Failure**: the only "Save" button in the top-right corner of a 6.7" phone; "Delete" placed where "Confirm" usually is.

## Tab bar
- **Rule**: the tab bar holds the **3 to 5 top-level destinations**, always labelled, always in the same place, and each tab **keeps its own state**.
- **Apply**:
  - 3 to 5 tabs; more than 5 → a "More" tab or rethink the structure, not a scrolling tab bar.
  - Icon + label on every tab; the label is never hidden. Active tab: filled icon and accent color, not color alone.
  - Tab = destination, never an action ("New post" is a button, not a tab, unless it is a full creation space).
  - Each tab keeps its own navigation stack and scroll position when the user switches tabs.
  - Tap on the active tab: pops to its root; tap again at the root: scrolls to top.
  - The tab bar stays visible on the tab roots and on most pushed screens; hide it only for full-screen tasks (camera, player, editor) and modal flows.
  - Do not hide it on scroll by default: the user loses the way to switch.
  - Badges: a count only for items that need action; a dot for "something new"; cleared when seen.
  - Above the home indicator (see Safe area); Android shows the equivalent navigation bar with the same rules.
- **Failure**: switching tabs resets the list to the top; 7 icon-only tabs; a tab that opens a modal instead of a place.
