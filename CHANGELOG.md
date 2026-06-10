# CHANGELOG

All notable changes to RingsideBid will be noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-28

- Hotfix for the USDA health cert verification flow breaking when certs came in as multi-page PDFs — was only reading page one, which obviously doesn't work for the interstate movement paperwork (#1337)
- Fixed a race condition in post-sale transport dispatch where two haulers could both get assigned to the same lot if the auctioneer confirmed really fast. Nobody caught this in testing because who double-taps that button

---

## [2.4.0] - 2026-04-11

- Overhauled the ear-tag OCR pipeline to handle muddier tags better — switched the preprocessing step and tuned the confidence threshold so we're not rejecting readable tags that just have a little dirt on them (#892)
- Brand inspection records now sync to the seller settlement summary automatically instead of having to be attached manually. This was the number one complaint I kept hearing at the Tulsa demo
- Bidder credentialing screen now shows a clearer status badge during the background check window so auctioneers stop calling me asking if the system is frozen
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched the breed-grade classification model confusing Brangus and Beefmaster crosses — added more training examples from the Hill Country sale barn data, results are noticeably better (#441)
- Minor fixes

---

## [2.2.0] - 2025-09-17

- First pass at the licensed hauler dispatch integration — haulers get a push notification with lot weight, destination county, and pickup window as soon as the hammer falls. Still rough around the edges but functional
- Seller settlement now generates a PDF itemized by lot with buyer info, grade, and net after commission. Took way longer than it should have because the commission rounding logic was a nightmare
- Added offline mode for the ring clerk tablet so spotty sale barn WiFi doesn't kill the whole session — queues sync when the connection comes back (#779)
- Bumped a bunch of dependencies, nothing exciting