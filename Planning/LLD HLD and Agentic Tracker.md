---
tags: [tracker]
created: 2026-11-17
updated: 2026-12-19
---
# LLD, HLD and Agentic Tracker

> [!abstract] 46 design problems: 15 LLD, 15 HLD and 16 Agentic. 2 were done by 19 Dec 2026, which leaves 44 to finish by the end of March 2027. Tick a box when the question is done.

## How it runs

- **Rotate** between the three lists: one Agentic, then one HLD, then one LLD, finishing each before starting the next. Within a list, go top to bottom.
- **Pace:** about 4 problems a week, counting all three lists together. 44 problems at 4 a week is 11 weeks, so steady weeks finish in early March and leave about three weeks of slack before 31 March.
- **When a problem is done** (studied, not just written), tick it. From then on it's part of what you revise. The [[Active Recall/README|Active Recall]] queue feeds the current problem in small parts.
- The full timeline is in `Planning/Prep Timeline.html`.

**Priority sources:** LLD from the ranked list in [[Problem Catalog]] (October 2026); HLD from [[Interview Question Priority]] (Tiers 1 and 2), except Seat Booking (#9) and URL Shortener (#1) are swapped. A linked name means a note already exists; plain text means the note still has to be written. Agentic problems are in note order, and all 16 notes exist.

## LLD

- [x] 1 · [[01 - Parking Lot]]
- [ ] 2 · [[02 - Rate Limiter]] (thread-safe, per-user limits)
- [ ] 3 · Elevator System
- [ ] 4 · Splitwise / Expense Sharing
- [ ] 5 · In-Memory Cache with Eviction → Multi-Level Cache
- [ ] 6 · Pub/Sub / In-Memory Message Broker
- [ ] 7 · Job / Task Scheduler (delayed jobs, producer–worker queue)
- [ ] 8 · Digital Wallet / Thread-safe Money Transfer
- [ ] 9 · Vending Machine
- [ ] 10 · Billing / Discount / Cart Pricing Engine
- [ ] 11 · Booking with Holds (BookMyShow, conference room, flight, doctor slots)
- [ ] 12 · Inventory Management (reserve, release, no oversell)
- [ ] 13 · Board Games: Snake & Ladder, Tic-Tac-Toe, Chess
- [ ] 14 · Order Management / Food Delivery state machine
- [ ] 15 · Logging Framework

## HLD

- [x] 1 · [[06 - Seat Booking]]
- [ ] 2 · Rate Limiter (distributed)
- [ ] 3 · Notification System (push, SMS, email)
- [ ] 4 · Chat / Messaging (WhatsApp, Slack)
- [ ] 5 · News Feed
- [ ] 6 · Payment System / Payment Gateway
- [ ] 7 · Ride Hailing (Uber / Ola)
- [ ] 8 · Food Delivery / Order Management + Live Tracking
- [ ] 9 · [[13 - URL Shortener]]
- [ ] 10 · E-commerce Inventory and Flash Sale
- [ ] 11 · Typeahead / Autocomplete
- [ ] 12 · Product Search and Catalog Browsing
- [ ] 13 · Video Streaming (YouTube, Netflix, JioHotstar)
- [ ] 14 · Distributed Cache (Redis-like)
- [ ] 15 · File Storage and Sync

## Agentic

- [ ] 1 · [[01 - Customer Support Agent with Refunds]]
- [ ] 2 · [[02 - Multi-Tenant Document RAG]]
- [ ] 3 · [[03 - Coding Agent]]
- [ ] 4 · [[04 - Voice Booking Agent]]
- [ ] 5 · [[05 - Deep Research Agent]]
- [ ] 6 · [[06 - Text-to-SQL Analytics Assistant]]
- [ ] 7 · [[07 - LLM Inference Platform]]
- [ ] 8 · [[08 - ChatGPT-Scale Consumer Chat]]
- [ ] 9 · [[09 - Enterprise Search over SaaS Connectors]]
- [ ] 10 · [[10 - Batch Document Extraction]]
- [ ] 11 · [[11 - LLM Content Moderation Pipeline]]
- [ ] 12 · [[12 - Multi-Tenant Agent Platform]]
- [ ] 13 · [[13 - Prompt Playground]]
- [ ] 14 · [[14 - Model Weight Distribution to a GPU Fleet]]
- [ ] 15 · [[15 - GPU Job Scheduler for Video Generation]]
- [ ] 16 · [[16 - AI Gateway]]

## Related Notes

- [[Problem Catalog]] · [[LLD/Problems/README]]
- [[Interview Question Priority]] · [[HLD/Problems/README]]
- [[Agentic/Problems/README|Agentic Practice Designs]]
