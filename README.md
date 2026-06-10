# RingsideBid
> Built for the ring, not the boardroom — real-time livestock auctions that don't suck

RingsideBid digitizes the cattle auction ring end-to-end: bidder credentialing, breed-grade OCR from ear-tag scans, USDA health cert verification, and instant post-sale transport dispatch, all in one flow. It replaces the clipboard stack that every auctioneer in this country is still running and does it without asking them to learn new software. This is the tool I always needed and nobody bothered to build.

## Features
- Real-time bidder credentialing with brand inspection record lookup and USDA health cert verification baked directly into the lot flow
- Ear-tag OCR pipeline resolves breed, grade, and weight class against USDA AMS grading tables with sub-300ms median latency across 40,000+ tag scans in production
- Instant post-sale transport dispatch integrated with licensed hauler networks and DOT compliance routing
- Seller settlement runs automatically at gavel-drop — no end-of-day batch, no manual entry
- Auctioneer console built for a person standing in a ring, not sitting at a desk

## Supported Integrations
Salesforce Ag Cloud, Stripe Connect, USDA AMS Data API, BrandTrack Pro, HaulerNet, EarTagVault, QuickBooks Online, NeuroSync Compliance, VaultBase Records, Twilio, DocuSign, AgriVerify

## Architecture
RingsideBid runs as a set of domain-scoped microservices — credentialing, OCR, dispatch, and settlement each own their slice and communicate over an internal event bus. The core transaction ledger sits on MongoDB because the document model maps cleanly to how lot records actually accumulate data through a sale lifecycle. Session state and live bid queues are stored in Redis for the long haul, giving the auctioneer console sub-second consistency across reconnects. The OCR pipeline runs on dedicated inference workers that scale horizontally during sale windows and go quiet the rest of the time.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.