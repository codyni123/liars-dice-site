# Changelog

## 2026-12-23 — Search pass

- New `/odds/` page: exact odds for 5 to 25 hidden dice, with and without wild 1s, and how to use them.
- Titles say what the pages are: "Liar's Dice app…" on the home page, "Liar's Dice rules…" on the rules page (its h1 too).
- Footers link to the odds page and to the developer's site.

## 2026-12-22 — A look of its own

- New design: terracotta table, the app's own font (San Francisco, the system stack), and the app's own characters. It no longer shares a template with the other app sites.
- The hero is a playable round against Nori and Mochi. The first round is fixed (five 4s, and there really are five) so the headline is right before scripts run.
- Colors now come from the app's Daylight and Nightfall themes. The table is in the README.

## 2026-12-22 — Copy pass

- Plainer, more specific lines on the home, rules and support pages; generic section labels and most em dashes are gone.
- Rules page: the worked example called a bid with about 90% odds "a coin flip". Mochi now bids six 6s, which really is close to one (44%).
- Corrected: the guided first game takes about three minutes, and Ruthless opponents remember bids within a round only.

## 2026-12-22 — Caught up with the app

- New captures throughout, plus the reveal, a room lobby and a section for iPhone Duo.
- Added what was missing: Play Online (open tables), bots in empty seats, Siri, iPhone Duo; 31 languages, not 30.
- Removed the Dynamic Type claim from the home page, support FAQ, structured data and `llms.txt`: the app uses fixed text sizes.
- Privacy policy (effective 2026-12-22): describes open tables and this website's own Google Analytics, neither of which it mentioned.
- Fixes: cup drawings were clipped flat on the right; "How to play" is in the nav on phones; small grey and terracotta text has more contrast.

## 2026-10-09 — Tip jar retired

- The app's tip jar is gone (themes, cup skins and reaction packs are how players support the game now), so every "plus a tip jar" line is out: the home spec card, both copies of the home "Is it free?" FAQ (visible + JSON-LD), both copies of the support "Is anything paid?" FAQ, and `llms.txt`.
- Privacy policy: tips dropped from the purchases list; effective date moved to 2026-10-09 with a one-line note in "Changes to this policy" (no change to what the app handles, so not a material change).
- `sitemap.xml` `lastmod` bumped for the three changed pages.

## 2026-09-08 — Revamp

- Landing page rebuilt in the app's Dawn palette, modelled on the Red 10 site: hero with a framed bid-composer capture, official App Store badge, rising-bid ladder, mechanics tiles with CSS-drawn dice, an in-person dark band, a swipeable screens rail, a getting-started journey, FAQ, closing CTA.
- New `/how-to-play/` rules page with a worked example round and the optional wild-1s-off, calza and palifico rules.
- Support page rewritten as a grouped FAQ; the only contact is a `mailto:` button, the address never appears as text.
- Privacy policy rewritten (effective 2026-09-08) to cover optional purchases, Game Center, notifications and iCloud sync; MetricKit wording corrected.
- SEO layer: keyword `<h1>`, structured data (Organization, WebSite, VideoGame/MobileApplication, FAQPage, Article, BreadcrumbList), canonical + Open Graph, `sitemap.xml`, `robots.txt`, `llms.txt`, `404.html`, social card and touch icon.
- IndexNow key file at the site root so Bing-family engines can be pinged after each change.
- Subtle motion (reveal-on-scroll, hero drift, cup lift) with a full `prefers-reduced-motion` fallback; mobile layout verified at 375/390px.

## 2026-05-14 — Initial site

- Landing, support and privacy pages.
