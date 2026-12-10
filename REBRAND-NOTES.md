# Footnote Rebrand Notes (Sidenote template)

Source: Sidenote Webflow personal blog template (https://sidenote-template.webflow.io/),
built from the free live demo, same as Savor, Haven and Kindred.
New brand: Footnote. Template number 10.
Date: 9 Dec 2026.
Status: rebranded, verified locally. Not yet on GitHub or Vercel. No repo yet.

## Structure

- `archive/`: the Sidenote download as captured, untouched. Do not edit.
- `working-copy/`: the rebranded Footnote static site. This is what ships.
- `deploy/`: `download.py`, `repair-download.py`, `build-working-copy.py`,
  `rebrand.py`, `build-logo.py`, `prune.py`, `verify-local.py`.
- `verification/`: screenshots from the rebrand checks.
- `footnote-home-1440x960.png`: home page screenshot at 1440x960, for the portfolio card.

## Pages and routes (31)

- `/` (home), `/about`, `/blog`, `/contact`, `/portfolio`, 4 portfolio
  detail pages (branded-wallpaper-design, illustrations-and-graphics,
  product-photography-templates, 3d-shape-modeling-assets), 10 blog posts
  (iterative-design-process, design-for-accessibility,
  the-impact-of-technology, branding-and-product-design,
  collaboration-in-design, the-future-of-product-design,
  user-testing-techniques, design-thinking-methodology,
  the-role-of-prototyping, understanding-product-design), 3 blog category
  pages (personal, product, tech), 4 photography pages (architecture,
  landscapes, street, travels), `/admin/changelog`, `/admin/instructions`,
  `/admin/licenses`, `/admin/styleguide`, `/404`.

## Brand changes

- Text: "Sidenote" replaced with "Footnote" 67 times plus 32 lowercase
  "sidenote" (email and asset names) across all 31 HTML files. Titles, meta
  titles and descriptions, nav wordmark, footer, headings, hero
  "Hey! I'm Footnote."
- The template also carried a second brand name, "Sidekick", 62 times
  (sidebar logo alt text and the admin instructions and styleguide docs
  about the underlying component kit). Replaced with "Footnote" as well, so
  no other brand name is visible anywhere.
- Title suffix " - Webflow HTML website template" stripped from the home
  page title. The `<meta name="generator" content="Webflow">` tag removed
  from all 31 pages. Meta description "personal blog Webflow template"
  reworded to "personal blog template".
- Sidebar credits on 30 of 31 pages ("Built by FlowGo" and "Powered by
  Webflow") replaced with "© Footnote. All rights reserved." The
  styleguide page has no sidebar, so it has no credit block.
- Instructions page: "Sidekick uses Webflow Variables" reworded to
  "Footnote uses design variables", and the whole Support section removed,
  it linked to Webflow help docs. Styleguide page: two sample text links
  that pointed to Webflow University lessons now point to "#".
- Logo rebuilt by `deploy/build-logo.py`: the original mark is a mustard
  yellow circle (#FFC833) with a dark brown letter (#483607). The letter
  was "S", re-rendered as "F" in Instrument Sans Bold (the site font),
  sized to the original letter ink height and centred on the same centre.
  Rebuilt files: Webclip.png (256x256), Favicon.png (32x32), and the
  sidebar avatar "Profile Picture.avif" (270x270, AVIF encoded with
  ffmpeg libaom-av1). The avatar is the same letter mark, not a photo,
  which the home screenshot caught and the rebuild fixed.
- Contact details: hello@sidenote.net to hello@footnote.net. Phone
  +1 234 567 890 and address "Footnote St. 45, New York" left as clearly
  placeholder details, no real details invented. Alexander said 9 Dec 2026
  to use demo and fake details and keep the placeholders.
- Shared CSS file renamed from
  sidenote-template.webflow.shared.cfc7061ba.min.css to
  footnote.shared.cfc7061ba.min.css, references updated in all 31 pages.
- No visible Webflow or Framer text, badge or link anywhere. The webflow.js
  script files are a code dependency, left as-is, not visible branding.

## Pruning

- 1 unreferenced file removed (13 KB): the Google WebFont loader
  (webfont.js), downloaded but no longer referenced since fonts are
  self-hosted. After the removal, prune reports 0 unreferenced files.
- One asset the CDN refused with 403, the Webflow plugin placeholder SVG
  referenced only by the styleguide page, was replaced with a plain grey
  square stub created locally, so the page has no failed request.

## Verification (local, Playwright route interception, sandboxed Chromium)

- All 31 routes load, titles read Footnote (or the page name), hero
  "Hey! I'm Footnote." renders, no horizontal overflow at 1440 wide
  (scrollWidth 1440 equals clientWidth 1440).
- Home page: 0 console errors, 0 failed requests. The hero video plays
  (readyState 4). Webflow IX present.
- Rendered text checked on the home page: zero "Sidenote", "Sidekick" or
  "Webflow" text visible. Zero "sidenote" or "sidekick" strings in any
  text file in the working copy. Zero "webflow.com" references anywhere.
- Two images report naturalWidth 0 in the check and were verified as
  false positives: the Close.svg inside the hidden subscribe modal (never
  requested at desktop width) and the sidebar avatar AVIF, which was
  confirmed rendering at 270x270 in a direct load test (the first check
  raced its lazy load).
- Home screenshot at 1440x960: sidebar shows the F mark avatar and the
  Footnote wordmark, hero photo and "Hey! I'm Footnote." heading,
  newsletter form, Latest Blog card and quote card, footer shows
  "© Footnote. All rights reserved."

## Caveats (not changed)

- Sample data is template content, not his results: all 10 blog posts,
  the 4 portfolio pieces, the photography pages, the quote attributed to
  Ralf Speth, the "Currently Reading: Slow Productivity" and "Working on:
  Animated shorts" lines, and the My Links list (OurSpaceee, Travel
  Journal, Blickr, Bestreads). Never quote them as real results or work.
- The hero intro, the about page body and the contact FAQ answers are
  lorem ipsum placeholder text. The persona has no name anywhere in the
  template.
- Contact details are placeholders: hello@footnote.net is a rebranded
  placeholder, phone +1 234 567 890, address "Footnote St. 45, New York",
  "available for work from August 2025". None of it is real.
- Forms are front end only: newsletter subscribe on most pages and the
  contact form. None has an action attribute, submissions go nowhere in
  the static copy.
- Blog and portfolio were CMS-powered on Webflow. In the static copy every
  CMS item is baked in as a plain HTML page. No new post, project or photo
  can be added without editing HTML. All CMS content is fixed at download
  time.
- No privacy policy or terms pages exist. Footer legal links do not exist
  on this template.
- The 404 page is a real route. The admin changelog, instructions,
  licenses and styleguide pages are included as downloaded.
- The shared CSS file is the only CSS file besides the self-hosted
  fonts.css. The site is 13 MB total, mostly avif photos and one hero
  video (mp4 and webm).

## Files for the GitHub push

- Text manifest (snapshot push, text files only):
  `~/workspace/sidenote-template/footnote-paths.txt`, NUL delimited.
- Binary batches (browser upload, at most 18 files per batch):
  `~/workspace/sidenote-template/footnote-binary-batches.txt`.
- Text files: 31 HTML, 6 JS, 2 CSS, 30 SVG, 1 XML, 1 TXT, 1 JSON,
  REBRAND-NOTES.md.
- Binary files: 75 avif, 2 png, 1 woff2, 1 webm, 1 mp4, 1 jpg.
