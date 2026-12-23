# uncharteddinners.ca

Static landing page for **Uncharted**, a no-pitch dinner series for people running Canadian clinics, hosted by Agentic Healthcare. Domain `uncharteddinners.ca` (Namecheap, order 220798190, registered Nov 28, 2026).

No build step. Plain HTML, CSS and a little vanilla JS. Fonts load from Google Fonts. Upload the folder as-is.

## Files

| File | What it is |
|---|---|
| `index.html` | The home page: markup, styles, script |
| `no-01/index.html` | The page for Uncharted No. 01, "Fixing the referral" (uncharteddinners.ca/no-01/): the question, the evening, the room, who's at the table, house rules, details. Self-contained; its images load from the site root (`../`) |
| `og-no01-red-room.jpg` | 1200×630 share card for the No. 01 page |
| `luma-cover-no01-red-room.jpg` | 1:1 cover on the Luma event (Red Room + Uncharted wordmark) |
| `room-red.jpg`, `room-red-wide.jpg`, `room-dining.jpg`, `room-paris-wall.jpg` | Biff's Bistro's own photos (private dining gallery on biffsbistro.com); credited on both pages |
| `inference-health.svg` | Sponsor logo, drawn only as a CSS mask so it takes the text colour |
| `hero.jpg` | Hero illustration: Toronto rooftop dinner, CN Tower, pen-and-ink + orange halftone (matches the Front Desk portrait style) |
| `og.jpg` | 1200×630 share card for iMessage, Slack, LinkedIn, X |
| `cover.jpg`, `back.jpg` | Front and back covers of *Force Multipliers* (Reader No. 01), used by the 3D book |
| `multiplier.png` | Halftone mark used in the "Pull up a chair" band |
| `mark.svg`, `favicon.svg`, `wordmark-on-light.svg`, `wordmark-on-dark.svg` | Agentic Healthcare brand marks |
| `CNAME` | Custom domain for GitHub Pages (`uncharteddinners.ca`) |

## Things to edit (all in `index.html`)

- **Luma link.** Search for `const LUMA_URL = '';` near the bottom and paste the event URL. Until then, the invite popup shows "RSVP on Luma · link coming soon".
- **Dinners.** Search for `const dinners = [`. Each row is `[title, question, who it's for, city, date, open]`. Set `open` to `true` on the one that takes seat requests. Rows that aren't open show "Join the waitlist", which links to the Substack subscribe page.
- **Invite popup.** Search for `<dialog class="invite"` to set the date, city and venue once they're confirmed.
- **Series name.** `const NAME = 'Uncharted';` fills every `data-name` element.

## Deploy option A: GitHub Pages (free)

1. Create a repo (e.g. `Optimal-Research-Team/uncharted-dinners`) and push these files to the root of `main`.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, `main`, `/ (root)`.
3. Custom domain: `uncharteddinners.ca` (the `CNAME` file already sets this). Tick *Enforce HTTPS* once the certificate is issued.
4. Namecheap → Domain List → uncharteddinners.ca → Advanced DNS. Remove the parking records, then add:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | optimal-research-team.github.io. |

DNS can take up to a few hours. GitHub issues the HTTPS certificate after it sees the records.

## Deploy option B: Cloudflare Pages or Netlify

Drag this folder into a new project ("Upload assets" / "Deploy manually"), add `uncharteddinners.ca` as a custom domain, and set the DNS records the dashboard shows you at Namecheap. Delete `CNAME` if you go this way (it's only for GitHub Pages).

## Open items before launch

- [x] Luma event created (https://luma.com/sutoglpm, private, approval required) and `LUMA_URL` set. `luma-cover.jpg` is its 1:1 cover
- [x] Date and city for "Fixing the referral": Thursday, February 4, 2027, 7:00–9:30 pm, Toronto (set Dec 18, 2026)
- [x] Venue: the Red Room at Biff's Bistro, 2 Front St E (named Dec 23, 2026; booking requested, not yet confirmed). Photos in `room-*.jpg` are Biff's own.
- [x] Sponsor: Inference Health, one line only (popup "Sponsor" row + the No. 01 row in the season list). Logo is `inference-health.svg`, drawn as a CSS mask in the text colour.
- [x] Seat count: 16 everywhere (stats row, popup, No. 01 page, Luma)
- [x] Dedicated No. 01 page at `/no-01/`, linked from the nav, hero, season list, room section and popup; Event schema (JSON-LD) for search
- [ ] "Co-host a dinner" button links to Peter's LinkedIn; swap for a hello@ address if one is set up
- [x] Sponsor line on Luma: last line of the description ("Sponsored by Inference Health"); "no charge to attend" stated on Luma and the No. 01 page
- [ ] If the Biff's booking falls through, change the venue on the home page, `no-01/`, the share card and Luma. The previous venue's version is in git at c12d0c6
- [ ] Optional: privacy-friendly analytics (Plausible, Fathom or Cloudflare Web Analytics)

## Design notes

Riso Ember brand: Bone `#FAF7F3`, Ember `#FF4F00`, Char `#140B07`, Ember Deep `#A83200` for text. Instrument Serif for titles, Inter for everything else. Labels are sentence-case Inter (no tracked mono caps, no kicker labels above headings, since Dec 18, 2026). The page supports light and dark mode, respects `prefers-reduced-motion`, and the 3D book can be hovered (desktop) or dragged (any device).
