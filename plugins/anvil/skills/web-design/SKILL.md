---
name: web-design
description: >-
  Use when making or redesigning a product's website, landing page, help page
  or page mock, or its logo, app icon or name: "make a landing page", "a site
  on GitHub Pages", "it looks like AI slop", "design a logo", "make it look
  less generic", or a change to how a live site looks. Also when the owner
  sends a design back, or asks to publish one.
---

# Web design

A page or logo made without references and without options comes out as AI slop by default, and the owner sends it back.
So nothing new is built or published until the owner has picked a mock, and every mock starts from something only this
product has.

## Approval

- **Nothing new goes live before the owner has seen it as a mock and said it is the one to build.** This includes small
  changes to a live site (a button, a colour, a footer): "First show me in a mock. If I like it, then we push it."
- **Liking a mock's idea is not approval of its look.** "Option A is selected", "B is somewhat OK", "much better" choose a
  direction for the next round. Before you build or publish, ask: "Is this look final, or should I do another round?"
- **Publishing is its own question,** asked after the built page matches the mock and has been checked: "Should I publish
  it?" Never publish while an audit is still running.
- In a hurry ("I want it live today") the loop gets shorter, not skipped: one round of 2 to 3 mocks, built the same day.

## The loop

1. **The product's one idea.** One sentence, from what the owner says the product is for, that no other product could
   use. AutoPin's: "one display changes desktops while the other stays." The page, the pictures and the logo all come from
   it.
2. **The real copy first.** What it is, will it work for me, how do I get it, in the user's words, from the README. Then
   lay it out.
3. **Rules in the repo.** If the project has no web design rules, write them before designing, from
   [references/anti-slop.md](references/anti-slop.md), adapted to this product (its colours, its competitors' look, what
   must stay true), in a rules file scoped to the site and mock folders. Read them before every round.
4. **References, as pictures.** Look at 6 or more real product sites as screenshots, not text summaries: fetching a page as
   text loses the design. Gallery sites (Dribbble, Behance, Land-book, Lapa Ninja) often block automated browsers;
   One Page Love, Godly, Siteinspire, Curated, Awwwards and the products' own sites usually load. Note what makes each
   recognisable with its logo covered, and what the competitors look like, so you don't copy them.
5. **One reference per round.** Pick one reference that fits the idea, and write down what you take from it (its
   structure, its kind of picture, its restraint), what you don't, and why. Averaging several references gives a page like
   none of them and like every other AI page.
6. **Brief.** `BRIEF.md` in the mocks folder: the idea, the copy, the reference, the rules, what stays the same, and the one
   idea each variant tests.
7. **Variants.** 3 self-contained HTML files (2 to 4), each testing one idea, one labelled the safe choice. Build them in
   parallel, one agent per file, each given the brief and the rules file. Add `index.html` showing them side by side
   (scaled iframes), newest round first.
8. **Check before showing.** Screenshot every variant yourself at 1280 and 390 px, and look at the screenshots: against the
   rules table, and as a visitor who scrolls fast and doesn't read. Fix what fails before the owner sees it. A clipped or
   cut-off screenshot is a defect in the page until you have proved otherwise with a second method.
9. **Hand over.** The folder path, one line per variant on its idea and its weak spot, which one you recommend and why, and
   what you didn't check. Nothing is committed or published. End the turn.
10. **Next round,** when it misses: `FLAWS.md` gets the owner's words, why the round missed, and what the next round keeps
    and changes. Change only what was rejected. When the owner says "look for other inspiration", go back to step 4 and pick
    a new single reference.

A long build gets its expected length said up front and progress shown early, not 40 silent minutes.

## What the page is

- **Show, don't tell.** Each section is a picture that explains itself, under one short heading, with a line or two at
  most. If the words can go, cut them. Leave out sections with nothing real to show.
- **The story is told by scrolling:** problem first, then the product fixing it, one change per step, on a pinned picture.
  How, and the scrolling rules the owner had to ask for: [references/scroll-story.md](references/scroll-story.md).
- **The swap test:** put a competitor's name on the page. If it still works, it is too generic.
- **True things only:** the real app's screenshot, no invented users, numbers, reviews or logos; say what isn't ready (no
  code signature, no Mac version).
- **The logo and its colours are on the page,** in colour somewhere, not only as a white mark in the header.
- **Install first and biggest:** a download button for the visitor's OS, with the terminal command folded away behind a
  link, because non-technical visitors fear the terminal. The header with Download stays in reach.

## After approval

Build the page from the chosen mock, then follow [references/build.md](references/build.md): the site's files, search and
social tags, the Pages workflow, and the checks (sizes, keyboard, no JavaScript, reduced motion, contrast, Lighthouse).
Then have a **fresh agent audit it** as a first-time visitor who skims, given the page, the product facts and the owner's
own words, not your opinion of it. Check its claims against your screenshots, fix what holds, then ask to publish.

Once the design is live, delete the mocks and rejected variants from the repo (git history keeps them). The rules file and
spec stay as the record.

## Logo, app icon, name

The same loop, with its own rules for the mark, the sizes it must survive and the files it ships as:
[references/logo.md](references/logo.md).

## Red flags

| Thought | Instead |
|---|---|
| "The owner is in a hurry, I'll build one good page and publish it" | One round of 2–3 mocks, then build. The first page made without options came back as "AI slop through and through" |
| "They said they like A, so I'll build A and publish" | Ask whether the look is final |
| "I avoided every banned pattern, so it's fine" | A page can pass the ban list and still say nothing. Run the swap test and the skim test |
| "A features section with cards covers everything" | A picture of the product doing each thing, or leave it out |
| "I'll describe the screenshots instead of looking" | Look at them. Most flaws the owner found were visible in a screenshot |
| "An icon of a microphone/pin/gear on a rounded square" | That's the stock mark and a tile. One object from the product's idea, with no background |
