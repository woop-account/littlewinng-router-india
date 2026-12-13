# WOOP Little Wins life-stage router: go-live pack

One landing page per country. Every ad sends moms to their country's router page. She taps her child's
life stage and lands on that stage's Gleam campaign. The page is plain static HTML, CSS and JS: no
framework, no server code, no cookies, no localStorage.

## What's in this pack

| Folder | Country | `woop_country` sent to Gleam |
|---|---|---|
| `india/` | India | `IN` |
| `indonesia/` | Indonesia | `ID` |
| `malaysia/` | Malaysia | `MY` |
| `philippines/` | Philippines | `PH` |

Each folder is self-contained and identical apart from `CONFIG.COUNTRY` in `index.html`:

- `index.html` – the page (about 15 KB)
- `assets/WOOP_Logo_White.svg` – official logo from the WOOP Brand Vault (do not redraw, recolour or replace)
- `assets/WOOP_Mark_White_on-gradient.svg` – official compact mark, used as the favicon
- `assets/WOOP_Badge_*.png` – the four compliance badges (ISO 27001, GDPR, PDPA, DPDP Act), resized to 144px high
- `fonts/` – Montserrat 600 and Open Sans 400 (latin), self-hosted WOFF2, preloaded

`stage-urls.csv` is the sheet to fill in: one Gleam URL per stage per country (40 in total).

## Go-live steps

1. **Create the Gleam campaigns** – ten per country, 40 in total. Copy each campaign's stand-alone URL
   (`https://gleam.io/<key>/<permalink>`) into `stage-urls.csv`.
2. **Paste the URLs** – in each country's `index.html`, replace `https://gleam.io/REPLACE_KEY/REPLACE_PERMALINK`
   on each card with that country's URL for that stage. Match by `data-stage`. Do not change `data-stage` values;
   the ad team uses them.
3. **Host** each folder over HTTPS on a CDN at a short URL (for example `join.<domain>/in/` or one subdomain
   per country – your call). Keep `assets/` and `fonts/` next to `index.html`. Cache `assets/` and `fonts/`
   for a long time; keep `index.html` short-cached so URL fixes go live quickly. The page is already `noindex`.
4. **Add tracking** – Meta pixel base code with `PageView` on every page, and GTM / gtag if you use them.
   Put them in `<head>` above the `<style>` block.
5. **Check no placeholders remain** – search for `REPLACE_`. Any card still holding a placeholder shows a
   "Test mode" bar instead of leaving the page.
6. **Send the four live router URLs** to the digital acquisition team for the ads.

## Where each card goes

| `data-stage` | Card shown | Goes to |
|---|---|---|
| `expecting_t1t2` | Expecting, 1st or 2nd trimester | that country's Gleam campaign for this stage |
| `expecting_t3` | Expecting, 3rd trimester | " |
| `baby_0_3m` | 0-3 months | " |
| `baby_3_6m` | 3-6 months | " |
| `baby_6_12m` | 6-12 months | " |
| `toddler_12_24m` | 12-24 months | " |
| `child_2_3y` | 2-3 years | " |
| `child_4_5y` | 4-5 years | " |
| `child_6_9y` | 6-9 years | " |
| `child_10_15y` | 10-15 years | " |
| `not_a_parent` | Not a parent | stays on the page and shows a short thank-you message; no Gleam entry |

**None of the 40 Gleam URLs exist yet. Every card is a placeholder until step 2 is done.**

## What the page sends to Gleam

When she taps a card, the page sends her to the Gleam URL with:

- every parameter the ad link carried (`utm_*`, `fbclid`, `gclid` and any others), passed through unchanged
- `woop_stage` – the card she picked
- `woop_country` – `IN`, `ID`, `MY` or `PH`
- `woop_ad_stage` – the stage the ad was aiming at, only when the ad link had a valid `?stage=<stage id>`

`?stage=` never skips the chooser or changes the screen; it is only recorded. A missing or unknown value is ignored.

Ad link format (for the ad team):
`https://<router URL>/?stage=<stage id>&utm_source=<platform>&utm_medium=<medium>&utm_campaign=<client>_<stage id>_<reward>&utm_content=<creative id>&utm_term=<Meta ad set>`

## Tracking events

Pushed to `window.dataLayer`, and sent to `fbq('trackCustom', …)` and `gtag('event', …)` when those exist.

| Event | When | Fields |
|---|---|---|
| `woop_router_view` | page load | `country`, `ad_stage` |
| `woop_router_select` | any card tap, including Not a parent | `country`, `stage_id`, `stage_label`, `ad_stage`, `ad_match` (true/false, or null when the ad named no stage) |

The page waits 120 ms after a tap before leaving, so the events can send (`CONFIG.REDIRECT_DELAY_MS`).

## Testing

- Add `?debug=1` (or `#debug`) to the URL: taps show the full destination URL instead of leaving, and photo frames show.
- Tested on the build in this pack (automated, all passing for each country): UTMs and `fbclid` pass through;
  `woop_stage`, `woop_country` and `woop_ad_stage` are added; `?stage=` is not passed on; a bad stage value is
  ignored; Not a parent opens the message; placeholder URLs show the test bar; real URLs leave the page;
  nothing is stored in the browser; every asset the page loads is in the folder.
- **Not tested yet:** real Gleam URLs, the Instagram and Facebook in-app browsers, slow 3G, screen readers, and
  whether Gleam keeps the extra parameters on the entry. Please make one test entry per country with a full
  UTM link and check the entry record in Gleam.

## Please confirm before launch

1. **Router URLs and domain** – who owns them, and the four final URLs.
2. **Gleam keeps the parameters** – do `utm_*`, `woop_stage`, `woop_country` and `woop_ad_stage` show on the entry?
3. **Footer links** – all four countries currently point to the same Privacy Policy
   (`https://www.woop.world/privacy-policy/`) and Terms (`https://www.woop.world/woop-reward-terms-conditions/`).
   Change them per country if each country has its own.
4. **Compliance badges** – these are the working copies from the Brand Vault. Swap in the official high-resolution
   files when available (same file names, same order). Per the brand guide, show only badges WOOP actually holds.
5. **Small phones** – the logo sits at the top of the page now. On a 360 x 640 screen all stage cards still fit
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
