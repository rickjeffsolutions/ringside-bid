# Changelog

All notable changes to RingsideBid will be documented here.
Format loosely based on Keep a Changelog. "Loosely" because I always forget something.

---

## [1.4.3] - 2026-07-04

### Fixed
- Bid submission was silently dropping when WebSocket reconnect happened mid-auction — users thought they'd placed a bid, they hadn't. Bad. Very bad. (#1109)
- Reserve price visibility toggle was inverted on lot detail page. Showed "reserve met" when it wasn't. Yikes. Thanks Marcus for catching this in staging BEFORE it hit prod this time
- PDF invoice generation crashing on lots with unicode characters in seller name (specifically the "ñ" issue, CR-2291 — this has been open since March and I kept kicking it)
- Mobile layout on bid history panel was broken on anything narrower than 390px. Looked fine on my phone, not on Priya's. Added a media query, should be fine now
- Flash of unstyled content on auction countdown timer during hydration. wasn't breaking anything but looked terrible

### Changed
- Bumped max lot description length from 800 to 1200 chars. Sellers kept complaining. Fine.
- Outbid email notifications now batch within a 45-second window instead of firing immediately on every increment — was generating way too much noise during fast auctions. sollte besser sein
- Lot image carousel now lazy-loads after the 3rd image. Page load on large auctions was embarrassing

### Added
- Basic rate limiting on bid submission endpoint. Should have been there from day one honestly
- `X-RingsideBid-Request-ID` header on all API responses for easier support debugging (see #1098, been meaning to do this forever)
- Auction admin panel now shows bidder count live. Requested like 6 times, finally got around to it

### Notes
- Did NOT fix the timezone display bug on scheduled auction cards (#1087). That one is genuinely cursed and I'm not touching it tonight
- The PDF thing above (CR-2291) technically also affected Arabic seller names — tested with a few and seems ok now but не уверен на 100%

---

## [1.4.2] - 2026-06-18

### Fixed
- Auction end time was off by 1 hour during DST transitions. Classic.
- Seller dashboard pagination broken when lot count was exactly divisible by 25
- Stripe webhook handler was returning 200 on validation failure instead of 400. payments were fine but the logs were useless

### Changed
- Login session timeout extended from 2h to 8h. Users kept getting logged out mid-auction which is obviously catastrophic

---

## [1.4.1] - 2026-05-30

### Fixed
- Hot fix for the lot image upload size check — was rejecting valid files over 4MB due to off-by-one in the byte comparison. Deployed at like 1am, sorry Tomáš for the ping
- Admin user search returning wrong results when query had trailing whitespace

---

## [1.4.0] - 2026-05-14

### Added
- Proxy bidding (autobid) feature — took way longer than expected, JIRA-8827
- Bulk lot import via CSV for sellers
- New auction type: "buy it now" alongside timed bidding

### Changed
- Complete rework of the notification preferences page
- Migrated email sending from our janky homegrown thing to a proper queue

### Removed
- Legacy v1 API endpoints (`/api/v1/*`). Warned about this in 1.3.x. They're gone now.

---

## [1.3.5] - 2026-04-02

### Fixed
- Various small things I don't remember. See git log.

---

## [1.3.0] - 2026-02-19

Initial stable release of the rewritten frontend. RIP the old PHP version. No I will not be taking questions.