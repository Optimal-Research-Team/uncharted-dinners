# uncharteddinners.ca

Static landing page for **Uncharted**, a no-pitch dinner series for people running Canadian clinics, hosted by Agentic Healthcare. Domain `uncharteddinners.ca` (Namecheap, order 220798190, registered Nov 28, 2026).

No build step. Plain HTML, CSS and a little vanilla JS. Fonts load from Google Fonts. Upload the folder as-is.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: markup, styles, script |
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
- [x] Venue: Black + Blue, 130 King St W, private dining room (named Dec 18, 2026; booking requested by phone, not yet confirmed). Photos in `room-*.jpg` are Black + Blue's own (event package + Glowbal gallery).
- [x] Sponsor: Inference Health, one line only (popup "Sponsor" row + the No. 01 row in the season list). Logo is `inference-health.svg`, drawn as a CSS mask in the text colour.
- [ ] Seat count: the stats row says **12–20**, the invite popup says **16**. Pick one.
- [ ] "Co-host a dinner" button links to Peter's LinkedIn; swap for a hello@ address if one is set up
- [ ] If Inference Health covers the dinner, say so on the Luma page or RSVP form ("Hosted with support from Inference Health")
- [ ] Optional: privacy-friendly analytics (Plausible, Fathom or Cloudflare Web Analytics)

## Design notes

Riso Ember brand: Bone `#FAF7F3`, Ember `#FF4F00`, Char `#140B07`, Ember Deep `#A83200` for text. Instrument Serif for titles, Inter for reading, JetBrains Mono for labels. The page supports light and dark mode, respects `prefers-reduced-motion`, and the 3D book can be hovered (desktop) or dragged (any device).
