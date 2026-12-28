# A story told by scrolling

Visitors skim and scroll; they don't stop, wait, read or press things. So the page shows the product working as the
visitor scrolls, and the visitor never has to click anything to understand it.

## The shape

- **Problem, then fix.** The first steps show the annoyance the product removes, plainly enough for a ten-year-old. Then
  the product removes it. A page that only shows the fix explains nothing.
- **One pinned picture, one change per step.** The picture stays pinned while the page scrolls; each step changes one
  thing, under one short heading. Two monitors are enough to tell AutoPin's story; use the smallest case that still tells
  it.
- **Cause before effect.** A simulated click shows a ripple where it lands, then the effect. A simulated drag shows the
  thing being dragged. The visitor's eye goes to the cause first.
- **Show the automatic behaviour.** If the product's value is that the user doesn't have to do anything, the demo shows it
  happening by itself.
- **The motion is the product.** Time passes at the desk, keys press, the signal runs along the cable. Nothing fades or
  slides in for decoration. At most one thing pulses: the first control the visitor can use, and it stops once used.
- **After the story: what it is, will it work for me, how do I get it.** Install comes last and biggest (see the build
  reference).

## Scrolling belongs to the visitor

These come from fixes the owner had to ask for:

- **Never move the page on its own,** and never hold it at fixed gates ("it feels like the site is running from me").
  The story follows the scroll; a strong flick may go further.
- **Never leave a fast scroller in an empty stretch.** Each step gets an equal share of the scroll and rests for the last
  quarter of it. If the story falls behind the scroll, it plays faster; a started move finishes. A visitor who flicks to
  the end waits on the last story screen, not on blank space.
- **No running in reverse.** Going back up, the story folds into plain still sections ("moving up… the page has only 3
  sections" was a complaint about the opposite). Scrolling up mid-story fades back to the start.
- **Don't run it too fast.** Watch it at the speed a person scrolls, not the speed a script does.
- **Links, Tab, End and a "Skip the demo" link skip the story.**

## Phones are their own layout

Rethink the picture for a tall screen; don't shrink the desktop one. AutoPin on a phone put two equal displays side by
side on top and the app window below them ("we don't need to fit the app in the display"). Check the in-between widths
too: a window about 700 px wide, and a short laptop (1536×730), broke layouts that passed at 390 and 1280.

## Small controls

Secondary controls (pause the demo, back to top) are small, see-through and out of the way: in a corner, not in the
header, never a solid white button. Show them only after the story has been seen; let them switch between light and dark
over light and dark sections. For a choice like this, draw 2 or 3 options on the real page at real size: the owner's ideas
and your own, then recommend one.

## How it's built

- **Pinned stage:** a `position: sticky` stage `100svh` tall inside a tall section (about `100svh` per step). A function
  maps the section's scroll to 0–1, and `requestAnimationFrame` draws the picture from that value. Set
  `overflow-anchor: none` on the story so folding it doesn't jump the page.
- **CSS scroll-driven animations** (`animation-timeline: view()` for an element crossing the viewport, `scroll()` for page
  progress) suit simple steps and run off the main thread. Chrome and Edge have had them since 2023, Safari since 26, and
  Firefox only since late 2026, so gate them with `@supports ((animation-timeline: scroll()) and (animation-range: 0%
  100%))` and keep a JavaScript path (scroll position or IntersectionObserver) for the rest. Write the `animation`
  shorthand before `animation-timeline`, or it resets it. Firefox needs a non-zero `animation-duration`.
- **Sticky pitfalls:** `overflow: hidden` or `auto` on any ancestor stops `position: sticky` (use `overflow: clip`); size
  with `svh`, not `vh`, which jumps on phones.
- **One inline script in `<head>`** adds `js` and, only when `prefers-reduced-motion` is not `reduce`, `move` to
  `<html>`. All motion hangs off `.move`.
- **Without motion or without JavaScript,** every step is a still picture with its heading, in order, and the page still
  reads completely and installs. Check both.
- **Swapping pictures:** stack the frames as layers of the same size and cross-fade their `opacity`; don't change `src`.
- **Performance:** animate `transform` and `opacity` only, never read layout in a scroll handler, give every image `width` and `height`, keep the stage's layers
  few, and measure a scroll on real hardware. Rounded corners and big blended layers can cost paint time; ThinkVision's
  Lighthouse score went to 97–100 after squaring them.

## Pictures

- **The real app's screenshot** explains the app. A drawn window is only for a part of the story that has to move, and it
  has real words in it.
- **Stock-style vector drawings read as slop.** Make imagery specific to this product: ThinkVision's desk was modelled and
  lit in Blender from a script (`bpy`), with the real monitors and the real app screenshots on their screens. Each light
  was rendered as its own layer and mixed on the page with `mix-blend-mode: plus-lighter`, so a brightness slider really
  lights the room. AutoPin used a public-domain painting (a museum's CC0 open-access collection) as the wallpaper, and
  credited it in the footer.
- **Text over a picture** gets its contrast measured, not guessed; darken the picture under it if needed.
- Export WebP (quality around 85–90) at the sizes shown, with `srcset` for phone sizes.
