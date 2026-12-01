# HOSCONO Insights website: instructions for Claude Code

Static website for HOSCONO Insights (Kristina Hutzler, Amsterdam).
Plain HTML and CSS, no build step, no framework. Open `index.html` in a browser to view.

Version 3 (December 2026): a site Kristina can send when people ask what she does.
Focus: interim and fractional CFO, senior finance leadership, building finance teams, and AI readiness in finance
(readiness scan, implementation, training). Hospitality services moved to Keston and are deliberately not on this site.
The hospitality version (v2) is kept on branch `website-v2`.

## Structure

| File | Page |
|---|---|
| `index.html` | Home: "Finance, data and AI, with a human core." Four ways to work together, track record |
| `fractional-cfo.html` | Fractional and interim CFO, transition lead, team building, experience |
| `ai-in-finance.html` | AI Readiness Scan, implementation and training (training formats and prices live here, `#training`) |
| `about.html` | About Kristina: the person behind the CFO (photo collage), principles, career, assignments |
| `contact.html` | Get in touch: form (Formspree), Bookings link, contact details |
| `privacy.html` | Privacy statement (linked from every footer) |
| `vercel.json` | Redirects from the v2 pages (book-a-scan, scan, ai-training, decision-engine) |
| `fonts/` | Self-hosted DM Sans and EB Garamond (woff2). No Google Fonts requests. |
| `css/site.css` | Brand tokens, base styles, focus states, phone tweaks, mobile menu |
| `images/` | Portraits, family photo (see privacy rule), AI training photo |

Menu on every page: Fractional &amp; Interim CFO · AI in Finance · About · [Get in touch] button.
On phones (max 760px) the links fold behind a Menu button (`.nav-toggle`, small script at the end of each page, styles in `css/site.css`). Without JavaScript the links stay visible.
The header and footer are repeated in each file. If you change one, change all six.

Most styling is inline. When refactoring into classes, keep the look identical. Do not introduce a framework unless asked.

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
- No unsupported statistics.
- Never claim to be an accountant or auditor. Keep the "not an accountancy or audit firm" lines.
- About opens with "The person behind the CFO": family photo behind, business portrait in front (`.about-collage`). The portrait may cover more of the family photo, never less.
- No placeholders on the live pages. Leave details general rather than writing `[TBD]`.
- No hospitality services offer on this site (they belong to Keston). Hospitality may appear as past experience only.

## Privacy rule (must follow)

`images/kristina-family-cropped.jpg` on the About page shows Kristina with her children.
The children may be visible as children, but **their faces must never be visible**.
Do not replace this file with an uncropped version, and do not change the crop or aspect ratio to show more of the frame.

## Decisions and status

- Form on `contact.html` posts to Formspree (endpoint `maqkzloj`). Test one real submission after launch.
- "Book 30 minutes" links to Microsoft Bookings (30 minute introductory call).
- KvK 98432362 (Hoscono B.V.) in every footer and in the privacy statement.
- Email stays kristina@hoscono.com.
- Prices on the site: training only (inspiration session € 1,100; workshop half day € 2,250, full day € 3,750, excl. VAT; based on a € 1,400 day rate).
  Readiness scan: "fixed scope and fixed price, agreed up front", no amount. CFO work: day rate or monthly retainer, no amount.
- Client names: permission confirmed. The holiday park stays anonymous.
- Favicon set in the root (serif H with fuchsia triangle).
- [ ] AI Act text on `ai-in-finance.html` follows Article 4 as amended by the Digital Omnibus (2026). Check against the Official Journal before launch.
- [ ] Open Graph tags and share image for LinkedIn and WhatsApp previews.
- [ ] `images/kristina-speaking.jpg` (AI in Finance hero) is an event photo. Confirm the photographer and the event allow use on this site.
