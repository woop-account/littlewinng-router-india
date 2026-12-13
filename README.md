# WOOP Little Wins life-stage router (India): go-live pack

One router page for India, planned for `lifestage.woop.world`. Every ad sends moms to this page. She taps her
child's life stage and lands on that stage's Gleam campaign. The page is plain static HTML, CSS and JS: no
framework, no server code, no cookies, no localStorage.

This is a router, not a landing page: it asks one question and sends her on. It has to load fast and every
button has to work.

## What's in this pack

This folder is the whole site. `woop_country` sent to Gleam is `IN` (set in `CONFIG.COUNTRY` in `index.html`).

- `index.html` – the page (about 15 KB)
- `assets/WOOP_Logo_White.svg` – official logo from the WOOP Brand Vault (do not redraw, recolour or replace)
- `assets/WOOP_Mark_White_on-gradient.svg` – official compact mark, used as the favicon
- `assets/WOOP_Badge_*.png` – the four compliance badges (ISO 27001, GDPR, PDPA, DPDP Act), resized to 144px high
- `fonts/` – Montserrat 600 and Open Sans 400 (latin), self-hosted WOFF2, preloaded
- `stage-urls.csv` – the stage-to-link sheet, with the status of each link

## Go-live steps

1. **Later, when the older-age links exist** – four stages (2-3, 4-5, 6-9 and 10-15 years) have no link yet and
   show a message instead (see the table below). Confirm the links with Olivia and add them to `stage-urls.csv`.
2. **Switch a message card to a link** – in `index.html`, change that card's `href="#soon"` to its link and update
   the text in the `#soon` panel. Match by `data-stage`. Do not change `data-stage` values; the ad team uses them.
3. **Host** the folder over HTTPS on a CDN at `lifestage.woop.world`. Keep `assets/` and `fonts/` next to
   `index.html`. Cache `assets/` and `fonts/` for a long time; keep `index.html` short-cached so link fixes go
   live quickly. The page is already `noindex`.
4. **Add tracking** – Meta pixel base code with `PageView` on every page, and GTM / gtag if you use them.
   Put them in `<head>` above the `<style>` block.
5. **Check no placeholders remain** – search for `REPLACE_`. The only allowed match is `PLACEHOLDER_TOKEN` in
   the script. Any card still holding a placeholder shows a "Test mode" bar instead of leaving the page.
   (The page currently has none.)
6. **Send the live router URL** to the digital acquisition team for the ads.

## Where each card goes

The links are masked `go.woop.world` links that redirect to the Gleam campaigns.

| `data-stage` | Card shown | Goes to |
|---|---|---|
| `expecting_t1t2` | Expecting, 1st or 2nd trimester | `https://go.woop.world/pregnant-in-india` |
| `expecting_t3` | Expecting, 3rd trimester | `https://go.woop.world/expectingMom-in-India-3rd-trimester` |
| `baby_0_3m` | 0-3 months | `https://go.woop.world/newborn-in-india` |
| `baby_3_6m` | 3-6 months | `https://go.woop.world/infant-in-india` |
| `baby_6_12m` | 6-12 months | `https://go.woop.world/infant-in-india` |
| `toddler_12_24m` | 12-24 months | `https://go.woop.world/toddler-in-india` |
| `child_2_3y` | 2-3 years | stays on the page and shows "These draws are for moms who are expecting or have a baby up to 24 months old" (no link yet) |
| `child_4_5y` | 4-5 years | same message |
| `child_6_9y` | 6-9 years | same message |
| `child_10_15y` | 10-15 years | same message |
| `not_a_parent` | Not a parent | stays on the page and shows a short thank-you message; no Gleam entry |

The four message cards still record `woop_router_select` with their `stage_id`, so you can see how many moms of
older children arrive.

The test campaign (`pregnant-in-india-test`) is for testing only and is not used on the live page.

## What the page sends to Gleam

When she taps a card, the page sends her to that link with:

- every parameter the ad link carried (`utm_*`, `fbclid`, `gclid` and any others), passed through unchanged
- `woop_stage` – the card she picked
- `woop_country` – `IN`
- `woop_ad_stage` – the stage the ad was aiming at, only when the ad link had a valid `?stage=<stage id>`

`?stage=` never skips the chooser or changes the screen; it is only recorded. A missing or unknown value is ignored.

Ad link format (for the ad team):
`https://lifestage.woop.world/?stage=<stage id>&utm_source=<platform>&utm_medium=<medium>&utm_campaign=<client>_<stage id>_<reward>&utm_content=<creative id>&utm_term=<Meta ad set>`

## Tracking events

Pushed to `window.dataLayer`, and sent to `fbq('trackCustom', …)` and `gtag('event', …)` when those exist.

| Event | When | Fields |
|---|---|---|
| `woop_router_view` | page load | `country`, `ad_stage` |
| `woop_router_select` | any card tap, including Not a parent | `country`, `stage_id`, `stage_label`, `ad_stage`, `ad_match` (true/false, or null when the ad named no stage) |

The page waits 120 ms after a tap before leaving, so the events can send (`CONFIG.REDIRECT_DELAY_MS`).

## Testing

- Add `?debug=1` (or `#debug`) to the URL: taps show the full destination URL instead of leaving, and photo frames show.
- Tested on the build (automated, all passing): UTMs and `fbclid` pass through; `woop_stage`, `woop_country` and
  `woop_ad_stage` are added; `?stage=` is not passed on; a bad stage value is ignored; Not a parent opens the
  message; placeholder URLs show the test bar; real URLs leave the page; nothing is stored in the browser; every
  asset the page loads is in the folder.
- **Not tested yet:** the live `go.woop.world` links, the Instagram and Facebook in-app browsers, slow 3G, screen
  readers, and whether the `go.woop.world` redirect and Gleam keep the extra parameters on the entry. Please make
  one test entry with a full UTM link and check the entry record in Gleam.

## Please confirm before launch

1. **Older-age stages** – the message wording for 2-3, 4-5, 6-9 and 10-15 years, and when their links will exist (Olivia).
2. **Parameters kept** – does the `go.woop.world` redirect keep the query string, and do `utm_*`, `woop_stage`,
   `woop_country` and `woop_ad_stage` show on the Gleam entry?
3. **Footer links** – Privacy Policy (`https://www.woop.world/privacy-policy/`) and Terms
   (`https://www.woop.world/woop-reward-terms-conditions/`). Change them if India has its own.
4. **Compliance badges** – these are the working copies from the Brand Vault. Swap in the official high-resolution
   files when available (same file names, same order). Per the brand guide, show only badges WOOP actually holds.
5. **Small phones** – the logo sits at the top of the page. On a 360 x 640 screen all stage cards still fit
   above the fold, but check in the Instagram and Facebook in-app browsers, which have less height.

## Rules to keep (WOOP brand guide)

- Logo: use only `assets/WOOP_Logo_White.svg`, at least 140px wide, on the gradient. Never redraw, recolour or retype it.
- Colours: brand gradient `linear-gradient(90deg,#5A0A56,#DA1F72)`, dark purple `#481540`, cream `#FFF3EB`,
  yellow `#FCCC2A` for the one highlight chip only.
- Fonts: Montserrat (headings) and Open Sans (body) only. If a Hindi page is added later, these latin files do not
  cover Devanagari; add a Devanagari font for that page.
- Badges: white background only, one row, same height (48px minimum), order ISO 27001, GDPR, PDPA, DPDP Act.
- Photos (optional, off at launch): only from the Consumer Images folder in the WOOP Brand Guidelines Drive,
  WebP about 30 KB or less. Set `style="background-image:url(img/<stage id>.webp)"` on a card's `.photo` span.
