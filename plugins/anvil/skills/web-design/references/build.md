# Building, checking and publishing the site

## Files

Hand-written HTML and CSS in `site/`; a few pages don't need a generator or a framework.

```
site/
  index.html         landing page
  <search-phrase>/index.html   one help page per real search people type (optional)
  style.css  site.js           site.js only for the story and small helpers
  fonts/<face>.woff2 + OFL.txt self-hosted, with its licence
  img/*.webp                   pictures, at the sizes shown
  favicon.svg  og.png  sitemap.xml
```

- **Font:** one face chosen for this product, with its reason written in the spec (ThinkVision's Familjen Grotesk: "close
  to the lettering on office equipment"). Self-host the woff2, `<link rel="preload" as="font" crossorigin>`,
  `font-display: swap`, and a fallback stack with similar metrics. Not one of the usual faces (see the anti-slop table).
- **No third-party requests:** no font CDN, no analytics, no trackers, no embedded widgets.
- **Font loading:** subset to the glyphs used (`pyftsubset`, glyphhanger), preload only the 1–2 files the first screen
  needs, and add a metric-matched fallback `@font-face` (`size-adjust`, `ascent-override`) so the swap doesn't shift the
  page.
- **Images:** WebP (AVIF through `<picture>` where it helps), `width` and `height` on every `<img>`, `srcset` and `sizes`
  for phone widths, `loading="lazy" decoding="async"` below the first screen, and the first picture
  `fetchpriority="high"`, not lazy. Alt text says what the screenshot shows.
- **Also:** `lang` on `<html>`, a `theme-color`, a `404.html`, and `.nojekyll` when a folder starts with `_`. Pages can't set
  cache headers, so put a version in asset file names when they change.

## Install section

- **The visitor's OS first.** An inline script in `<head>` sets a class from the user agent (for example `linux` when it
  contains Linux but not Android); CSS swaps the buttons. Everyone else gets the main platform. Always link the other OS.
  Nothing is sent anywhere.
- **Download links that never need editing:** have the release workflow attach a file with a version-free name and link
  `https://github.com/<owner>/<repo>/releases/latest/download/<App>-Setup.exe`. Or ask the GitHub API for the latest asset
  and fall back to the releases page when it fails (rate limit).
- **Under the button:** the version, size and OS requirement, and links to the release notes and other platforms
  (IINA and Nova do this). Without JavaScript, every platform's download is listed.
- **Say what happens next:** an unsigned installer triggers SmartScreen, so show "More info → Run anyway", with the words to
  click marked on a screenshot.
- **The terminal line** (winget, a one-line installer, Linux) sits behind a "Prefer the terminal?" link or a collapsed
  section, with a copy button.

## Search and sharing

- **Title:** the search phrase first, then the name ("Monitor brightness control for Windows and Linux | ThinkVision
  Control"). Nobody searches for a new app's name yet.
- A title of 50–60 characters and a meta description of 140–160, both unique per page, in the first paragraph's words; `<link rel="canonical">`, `og:title`, `og:description`, `og:image`
  (`og.png`, 1200×630, made from the page's own picture with the headline on it) with `og:image:alt`, and
  `twitter:card=summary_large_image` with its own `twitter:image:alt`. Keep the preview's text in the middle, where every
  network shows it.
- **Structured data:** `SoftwareApplication` with `name`, `operatingSystem`, `applicationCategory`
  (`UtilitiesApplication`, `DeveloperApplication`, …), `softwareVersion`, `downloadUrl`, `license`, and an `offers`
  price of 0. No `aggregateRating` unless there are real ratings: Google's app rich result needs real ones, and invented
  ones can earn a manual action. Without them there is no rich result; ship the valid data anyway.
- `sitemap.xml` listing every page. A project site (`<user>.github.io/<repo>/`) can't have its own `robots.txt`; submit the
  sitemap in Search Console instead, which needs the owner's account.
- **Help pages,** when the product answers questions people search for: one page per question ("DDC/CI isn't working: what
  to check"), from the project's guide, each with its own title, description and canonical.

## GitHub Pages

Publish only `site/` with a workflow, not from `/docs` (that would publish internal specs):

```yaml
on:
  push: { branches: [main], paths: ['site/**', '.github/workflows/pages.yml'] }
  workflow_dispatch:
permissions: { contents: read, pages: write, id-token: write }
concurrency: { group: pages, cancel-in-progress: true }
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: { name: github-pages, url: '${{ steps.d.outputs.page_url }}' }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: site }
      - id: d
        uses: actions/deploy-pages@v4
```

Pages' source must be set to "GitHub Actions" (repo settings, or `gh api -X POST repos/<o>/<r>/pages -f build_type=workflow`).
After the owner says publish: push, wait for the run, open the live URL, and re-run the checks there. Then set the repo's
website field and a README badge, if the owner wants.

## Checks before asking to publish

Use whatever browser tooling the machine has (headless Chrome or Edge, Playwright, Puppeteer); ask before installing any.

- **Screenshots at 1920×1080, 1536×730, 1280×800, about 700 wide, 390×844 and 360×640,** and look at each. Mid widths and
  short laptops break layouts that pass at 390 and 1280.
- **The story,** scrolled by wheel, by touch and by keyboard, at a person's speed and in one fast flick; then going back up.
- **Reduced motion and no JavaScript:** every step is a still picture, the page reads completely, the download works.
- Keyboard: visible focus, a skip link, sliders and buttons work. No sideways scrolling at any size.
- Text contrast at least 4.5:1, measured, including text over pictures.
- No dead links, no `#` links, every command and fact matches the README.
- Scripted checks in the browser: no sideways overflow (`scrollWidth > innerWidth`), no clipped text, tap targets at
  least 24 px, no console errors, no request to any host but the site's own, layout shift under 0.1. Run axe-core when
  it is available, then read its output with the screenshots: it misses things a reader sees (five "Learn more" links).
- **Lighthouse** for performance, accessibility and SEO (target 95+). Single runs are noisy: run each candidate
  several times, alternating with the current page, with nothing else loading the CPU, and trust only a repeat.
- **Phone widths need device emulation** (a Playwright viewport, Puppeteer `setViewport`, or CDP
  `Emulation.setDeviceMetricsOverride`): a plain headless Chrome window on Windows won't go below about 500 px, so a
  `--window-size=390,…` capture comes out cropped and hides or fakes overflow.
- **Gotchas:** tabs in one headless browser don't paint while hidden, so screenshots hang; use one browser (or a fresh
  `--user-data-dir`) per page, at most 4 at a time. Touch scrolling may need real touch events (CDP
  `Input.dispatchTouchEvent`) when synthesized gestures fail.

End with what you did **not** check (a real phone, Safari, Firefox), so the owner knows.

## The audit prompt

A fresh agent, report only. Give it: the local URL or file, the product's facts, the owner's own words about what they
want, and the rules file. Ask it to use the page as someone who has never heard of the product, who skims and scrolls and
doesn't read, and to say what that person would understand after one pass, where they'd get lost, and every rule the page
breaks, with screenshots. Don't give it your opinion of the page.
