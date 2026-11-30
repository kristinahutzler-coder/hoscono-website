# HOSCONO Insights website: instructions for Claude Code

Static website for HOSCONO Insights (Kristina van den Berg-Hutzler, Amsterdam).
Plain HTML and CSS, no build step, no framework. Open `index.html` in a browser to view.

## Structure

| File | Page |
|---|---|
| `index.html` | Home (hero variant B: "Know where your margin goes. Every month.") |
| `scan.html` | The Scan |
| `decision-engine.html` | The Decision Engine |
| `ai-training.html` | AI Training |
| `about.html` | About Kristina |
| `book-a-scan.html` | Book a Scan (replaces the old Contact page; there is no Contact item in the menu) |
| `privacy.html` | Privacy statement (linked from every footer) |
| `fonts/` | Self-hosted DM Sans and EB Garamond (woff2). No Google Fonts requests. |
| `css/site.css` | Brand tokens, base styles, focus states, phone tweaks |
| `images/` | All photos, already cropped and compressed |

Menu on every page: The Decision Engine · The Scan · AI Training · About · [Book a Scan] button.
On phones (max 760px) the links fold behind a Menu button (`.nav-toggle`, small script at the end of each page, styles in `css/site.css`). Without JavaScript the links stay visible.
The header and footer are repeated in each file. If you change one, change all seven.

Most styling is inline, exported 1:1 from the design canvas. When refactoring into classes, keep the
look identical. Do not introduce a framework unless asked.

## Brand

- Heritage Green `#18412B`: primary buttons, charts, positive values
- Shadow Green `#00291B`: text, dark sections
- Ivory `#F3EEE4`: background
- Warm Fuchsia `#E8437A`: accent only (one highlight per view, alerts, active states).
  Never for negative numbers in tables. Never for small text: it fails contrast on Ivory (about 3.3:1).
- Headlines: EB Garamond 400/500. Body and ALL numbers: DM Sans with tabular figures.
- Flat: no rounded corners, no shadows, no gradients. Warm, editorial, calm. Not the standard SaaS look.

## Copy rules (must follow)

- English copy. No dashes (em or en) as punctuation in the copy.
- No first person ("I", "me", "my"). Kristina is referred to in the third person; the business as HOSCONO Insights.
- No unsupported statistics (no "80% less", no "2 to 4 weeks").
- Never claim to be an accountant or auditor. Keep the "not an audit or assurance engagement" lines.
- The sample report uses fictional data for "Hotel Amstelkade" and must stay labelled as a sample.
  Numbers are internally consistent (RevPAR = occupancy × ADR; GOP bridge 33.0 − 2.5 + 0.7 = 31.2). Keep them consistent if edited.
- Placeholders are written as `[SOMETHING TBD]` so open decisions stay visible. Do not invent values for them.

## Privacy rule (must follow)

`images/kristina-family-cropped.jpg` on the About page shows Kristina with her children.
The children may be visible as children, but **their faces must never be visible**.
Do not replace this file with an uncropped version, and do not change the crop or aspect ratio to show more of the frame.

## Open items before launch

- [x] Form on `book-a-scan.html` posts to Formspree (endpoint `maqkzloj`, same as the old site). Test one real submission after launch.
- [x] Calendar link for "Book 30 minutes" on `book-a-scan.html`: Microsoft Bookings, 30 minute introductory call.
- [x] KvK number in the footer of every page: 98432362.
- [x] Prices (excl. VAT, based on a € 1,400 day rate): Scan from € 3,950; Build typically € 7,500 to € 17,500; Decision Engine from € 1,450 per month; inspiration session € 1,100; workshop half day € 2,250, full day € 3,750. Scan lead time: 3 to 4 weeks.
- [x] Decision Engine: no systems list on purpose (works flexibly with whatever PMS, POS and accounting the client runs).
- [x] AI Training: kept general on purpose (no fixed duration, group size or session count on the site). Do not add these placeholders back.
- [x] Home: market comparison kept general on purpose (no benchmark source named). Breakfast photo added (`images/breakfast-room.webp`, AI generated, see the photo note below).
- [x] About: holiday park stays anonymous (no client permission). Do not add a name.
- [x] Client names (About, Home): client permission confirmed by Kristina (November 2026).
- [x] Email address stays kristina@hoscono.com for now (decision November 2026).
- [ ] AI Act text on `ai-training.html` follows Article 4 as amended by the Digital Omnibus (2026). Check against the Official Journal before launch.
- [x] Privacy statement: `privacy.html` (controller Hoscono B.V., KvK 98432362), linked in every footer and under the form. Update it when processors change.
- [x] Favicon: favicon.ico, favicon.svg, PNG sizes, apple-touch-icon and site.webmanifest in the root (final design: serif H with fuchsia triangle, November 2026).
- [ ] Open Graph tags and share image for LinkedIn and WhatsApp previews.
- [ ] Several atmosphere photos (lounge, kitchen, restaurant, AI training) look AI generated. Check their source and licence, and never present them as real clients.

Find all placeholders with: `grep -n "TBD" *.html`
