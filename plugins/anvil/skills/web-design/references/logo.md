# Logo, app icon and name

A logo identifies the product; it doesn't explain or sell it. Its job is to be recognised in a second at 16 px, in one
colour, on a dark taskbar, years from now.

## The idea comes from the product

1. Write the product's one idea in a sentence, from what the owner says it is for. AutoPin: "one display changes desktops
   while the other stays". That sentence is the brief for the mark, and for the site.
2. List 8 to 12 metaphors as text, verb → object → shape: what the product does, which real object does that, what its
   silhouette is. Prefer a literal object; go abstract only when no literal one exists.
3. Draw about 6 as rough SVGs, look at them at 16 px, and show the best 3 to 5.

Each option is one object with its own silhouette. Then it can't be mistaken for another app's.

**Simple is not crude.** A mark of three plain rectangles or a bare trapezoid reads as a placeholder, not a logo. Draw
the object with care: its real proportions, one or two telling curves or cuts, a detail that makes it this object and not
a block. The test: shown at 48 px, someone can name the object. If none of your drafts passes that and the 16 px check,
draw more before showing. Never show a round you would recommend against; if time runs out, say so instead.

## Banned marks

| Tell | Why |
|---|---|
| A letter or initial in a rounded square; any filled tile behind the mark | Generic, and it only works on its tile. The owner wants a mark that works without a background |
| The stock object for the category: a pushpin for "pin", a microphone for audio, a gear for settings | The first idea everyone has. AutoPin's first round was rejected as "very generic" |
| Swirls, rings with a hole and soft gradient, swirling hexagons, four-point sparkles, glowing orbs | The AI-company look |
| Lightbulb, globe, leaf, shield, swoosh, infinity, brain, circuit traces | Stock symbols that say nothing about this product |
| The monoline icon-set look (an icon that could be Lucide or Feather) | It reads as an icon, not a mark |
| Gradients, glow, drop shadows, 3-D, text or letters inside the icon | They disappear at 16 px; the OS shows the name beside it |

Also check what nearby products use (sibling apps, competitors), and don't repeat them.

## Showing the options

One self-contained HTML file per round (`brand.html`, `brand-r2.html`, …) in the mocks folder. For each option, show:

- **Real sizes:** 16, 24, 32, 48 and 256 px, rendered as images, not scaled vectors in a big box.
- **Real places:** a Windows taskbar and tray in light and dark, the app's title bar, a browser tab with the favicon, the
  installer, and (when they exist) next to the owner's other apps' icons.
- **One colour:** the mono version on light and dark.
- **Its weak spot,** in one line, and which one you recommend and why.

A light/dark toggle on the page is fine. Look at the rendered page yourself before showing it: in AutoPin's first round, one
mark read as a joystick at tray size, and the peg in round 2 became "a blocky castle" in one colour.

After a rejection, write `FLAWS.md`: the owner's words, why the round missed, and the rules for the next round (for example:
"one object with its own silhouette; no tile; works in colour and one colour, on light and dark, at 16 px; no stock
pushpin"). The next round changes only what was rejected. When the owner narrows to two and leaves the choice to you, pick
one, say why in a line, and record it.

## One mark at every size

Ship **one** design everywhere. If the detail blurs at 16 px, simplify the one design until it holds at 16 px. Don't keep a
detailed large version and a simpler small one: the owner will see the launcher and the site disagree ("let's stick to
only one variant"). Simplify by removing detail and snapping edges to the pixel grid, then check it again at 256 px.

## Files

Keep them in `docs/<spec folder>/brand/` (or the project's brand folder):

- `logo.svg`: the colour mark. `viewBox` set, no `<text>`, no embedded raster, no fonts; strokes converted to fills for the
  final file.
- `logo-mono.svg`: one colour, `fill="currentColor"`, so it can be white on a dark header.
- `BRAND.md`: the idea in one line, why this mark won over the runners-up, the colours with hex and what each is for, the
  name, and the rule "no tile behind the logo".

Platform assets, generated from `logo.svg`:

| Where | Sizes |
|---|---|
| Windows `.ico` | 16, 24, 32, 48, 256 (with 256, Windows only ever scales down) |
| Web | `favicon.svg` (a `prefers-color-scheme: dark` style inside it when the colours need it), `favicon.ico` 32, `apple-touch-icon.png` 180 on a solid colour, `icon-192.png`, `icon-512.png` (a maskable 512 keeps the art inside the middle 80%) |
| Linux | `hicolor/scalable/apps/<name>.svg` and at least `hicolor/48x48/apps/<name>.png` |
| macOS | a 1024 master on Apple's current template (the grid changed in 2025); macOS doesn't mask, so the shape is drawn in |

Render SVG to PNG with whatever the machine has: Chrome or Playwright screenshotting an HTML contact sheet (also the best
way to make the in-place mockups), `resvg`, Inkscape (`inkscape in.svg --export-type=png --export-width=32
--export-filename=out.png`), or ImageMagick for the `.ico` (`magick in-256.png -define icon:auto-resize="256,48,32,24,16"
app.ico`). Ask before installing any of them.

## Colour

- Every colour has a reason from the product (its app's accent, the object, the owner's other apps). Not a framework
  default (Tailwind blue `#3b82f6`, plain `#ff0000`).
- At most three colours, and one of them is the app's accent. The logo's main colour becomes the accent token in the app
  and on the website, with a lighter step of the same hue for dark mode.
- At least half the mark reaches 3:1 against both a light and a dark taskbar. A colour that vanishes on dark (deep indigo)
  gets a lighter step.
- The website has to carry the logo's colours and show the logo in colour somewhere, not only in white. Choose the
  ground for the colour logo with the logo in mind: AutoPin's orange pin would vanish on an orange section.

## Name

When the owner asks for names, offer 4 to 6 with a line each on what they mean, then check each one quickly: GitHub repos,
`winget search` (or the platform's package registry), and an obvious web search for products in the same field. Say that this
isn't a trademark search. The owner picks.
