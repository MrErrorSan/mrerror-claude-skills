# Not AI slop

A ban list alone isn't enough: a page can avoid every item and still say nothing, and swapping one stock look for another
is still slop. So decide from the product first, then use the tables as a check on the screenshots.

## Decide from the product

- Every section starts from something true about this product: its window, the hardware it drives, the thing it changes.
- Every colour has a job, and comes from the product: its logo, its app, the object it works on. The accent marks the main
  action and the key data, nothing else.
- One memorable thing per page. Everything around it stays quiet.
- Sections differ in size, colour and shape because their content does. Fewer sections beat filler.
- Square by default. Round or lift only what is so in real life, such as a window.

## Banned, and what to do instead

| Tell | Instead |
|---|---|
| Purple, violet or indigo as page colour; purple-blue gradients; gradient text; glows, blobs, glass, grid or star backdrops | Flat colour with a reason, or a picture of the real thing |
| Pale tinted page with white cards; a cream, beige or warm off-white page by default | One strong ground with a reason, or plain white with real contrast |
| Second-wave stock looks: cream with a serif and terracotta; near-black with one neon or mint accent; the "Linear look" (dark ground, blurred gradient art, glowing accents); bold serif headlines by default | The same ban |
| Framework defaults: Tailwind blue, slate greys, pure #000 on #fff, every section the same padding and max width, every split 50/50 | Neutrals tinted with the product's hue; padding by importance; unequal splits where the content is unequal |
| The competitors' own look (check them first) | Anything else |
| Inter, Roboto, Poppins, Geist, Space Grotesk, Instrument Serif, Fraunces, and the "Inter alternatives" every roundup now lists: Figtree, Manrope, DM Sans, Albert Sans, Instrument Sans, Bricolage Grotesque | A face chosen for this page, with its reason in one sentence (see Type) |
| Hero, logos, features, stats, testimonials, pricing, FAQ, in that order; headline, grey line, button, picture | The order a visitor asks: what is it, will it work for me, how do I get it |
| Three equal cards of icon, title and one line; bento grids | The product doing it, shown large; prose, a table or a worked example |
| Placeholder bars and boxes posing as an interface; fake window dots; a terminal mock-up; abstract diagrams of labelled shapes; initials in coloured circles | The real screenshot, or a drawn window with real words in it |
| Small-caps label above headings; "01 / 02 / 03" or numbered "How it works"; pills and badges ("NEW", "BETA"); status dots; a pulsing badge above the hero | Nothing. Put real information in the heading |
| "Trusted by" logo bar, stats row, three testimonials, three pricing tiers, FAQ accordion, "Built with ❤️" footer | Only what is real for this product. Questions go in native `<details>` or a help page |
| One coloured or italic word in a headline; giant statistics | Size and weight; the number inside a sentence |
| The same radius and soft shadow on everything; a border round every block; a coloured stripe on a card | Space, lines and alignment |
| Fade-in on scroll; bouncing, pulsing; hover lifts; parallax; `transition-all` 300 ms ease-in-out on everything; a blurred sticky nav | Move only what explains the product, as the visitor scrolls, and honour reduced motion. Small feedback in 100–150 ms |
| Emoji or a generic icon beside every feature; monospace for labels | No icon, or the app's own; monospace only for things people copy |
| Stock-style vector illustrations, CSS cartoons of the product; the product floating on a gradient; floating shapes; generated images (garbled text, dissolving backgrounds); ✨ sparkles | Real screenshots, real photos, or imagery made for this product |
| Made-up numbers, users, logos, reviews or quotes (also in structured data) | Leave them out |

## Type

- One family is enough; two at most. Pick it for a reason tied to the product (the lettering on the hardware it drives,
  the OS it lives on, its tone) and write that reason in the spec. If Inter would look the same in its place, the choice
  isn't doing work.
- Lesser-used open-licence faces worth a look (check each licence): Familjen Grotesk, Schibsted Grotesk, Hanken Grotesk,
  Public Sans, Overpass, Red Hat Text, Commissioner, Onest, Golos Text, Rethink Sans, Spline Sans, Atkinson Hyperlegible
  Next, Mona Sans, Recursive; serifs Source Serif 4, Literata, Besley, Young Serif, Brygada 1918; display faces from
  Velvetyne and its "Libre Friends" foundries. Don't reuse the face of the owner's other sites.
- A scale of your own, weights beyond 400 and 700, tighter tracking on big headings, `text-wrap: balance` on headings and
  `pretty` on body text. Headings short enough not to wrap past three lines.

## Colour

- Start from one colour with a reason (the logo, the app's accent, the real object) and define every colour once as a
  CSS variable. Tint the greys with 3–5% of that hue; no pure black or white.
- OKLCH makes steps easy: hold hue and chroma, step lightness (`oklch(from var(--accent) calc(l + .1) c h)`). Still
  measure contrast; equal lightness steps don't guarantee it.
- WCAG 2.2 is the measure: 4.5:1 for body text, 3:1 for large text, controls and focus rings. APCA is only a second
  opinion.
- Dark mode redefines the same variables under `prefers-color-scheme: dark` with `color-scheme: light dark`; raise
  surfaces in lightness instead of using shadows, and re-check contrast, which fails on dark more often than people expect.
- Style `::selection` and the focus ring in the product's colours.

## Words

- Say what it does, in words a user would say, as in the README. No slogan that fits any product ("Keep your flow").
- Not: elevate, unlock, seamless, effortless, powerful, supercharge, next-level, game-changer, "built for", "designed for
  the way you work".
- Not: empower, leverage, robust, cutting-edge, "in today's fast-paced world", hedges like "may help you".
- No "It's not X, it's Y" / "Not just X", no rows of three short fragments or three adjectives, no em dashes, no Title
  Case Everywhere. Numbers as digits.
- Name the exact moment the product serves, not its category: "Mute your mic from any app with one key", not
  "Audio control for modern teams".
- Buttons say what happens: "Download for Windows", not "Get started".
- Read each headline aloud. If a competitor could say it, rewrite it.

## Before showing anything

- **Cover the logo:** could it be another product's page? Then it fails.
- **The skim test:** scroll the screenshots fast without reading the paragraphs. Do you know what the product does and
  how to get it?
- Read this table against the screenshots at 1280 and 390 px and fix every match.
- When a round falls back on a stock look anyway, name it in `FLAWS.md` so the next round avoids it.

Sources: [21 signs of AI slop](https://www.paralect.com/blog/signs-of-ai-slop-in-design),
[87 patterns](https://sailop.com/blog/ai-slop-encyclopedia),
[21st.dev](https://21st.dev/blog/website-not-look-ai-generated), [Jim Nielsen on the AI
aesthetic](https://blog.jim-nielsen.com/2026/ai-aesthetic/), web.dev font and Evil Martians OKLCH guides, and the owner's sends-back on two product sites (Dec 2026).
