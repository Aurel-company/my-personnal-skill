# Touch and gestures

How touch feels and how gestures coexist. Values are starting points. Related concepts, not repeated here: Touch target, Affordance, Interruptible animation, Sheet motion and gesture.

## Press state
- **Rule**: every tappable element **reacts the instant the finger lands**, and the reaction is cancelled if the touch turns out to be a scroll.
- **Apply**:
  - Visual feedback within ~50 ms of touch down: highlight, darker fill, or a slight scale (~0.97) on buttons and cards; ripple on Android if the design follows Material.
  - The action fires on touch **up** inside the element, not on touch down, so the user can slide away to cancel.
  - Inside scrolling content, wait a few milliseconds (~50-100 ms) or a few points of movement before showing the pressed state, and cancel it as soon as the finger moves: scrolling must not light up every row it crosses.
  - Release: the pressed state fades out in ~100-150 ms, not a hard cut.
  - Whole rows are pressable when the row opens something, not only the text.
  - No hover on touch: anything shown on hover needs a touch equivalent (see Affordance).
  - Disabled elements show no pressed state.
- **Failure**: a button that gives no sign it was tapped until the next screen appears 400 ms later; rows that flash while the user scrolls.

## Gesture conflicts
- **Rule**: **one gesture per direction and per zone**, and the system gestures (back, home, notification center) always win.
- **Apply**:
  - Never use the screen edges for app gestures: the left edge is back on iOS and on Android (predictive back), the bottom edge is home, the top edge is notifications / control center.
  - Horizontal carousels and swipeable rows must not block the back swipe: start them a little away from the edge, or let the edge win.
  - A vertical scroll container does not contain another vertical scroll container; a horizontal carousel inside a vertical list is fine (the axis decides).
  - Decide the gesture by the first movement's direction (axis lock after ~10 pt), then keep it until the finger lifts.
  - A draggable element inside a scroll view needs a handle or a long press to start, or it steals the scroll.
  - Swipe actions on rows and horizontal paging in the same screen do not mix.
  - Maps, canvases and drawing areas take all gestures inside them: give them a clear frame and a visible way out (button, sheet, back).
  - Every gesture has a visible alternative (see Affordance).
- **Failure**: a full-width carousel that makes back-swipe impossible; a map embedded in a scroll view that traps the user's scroll.
