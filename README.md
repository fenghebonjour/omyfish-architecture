# OMyFish

An iPhone app for anglers in Québec: **what's allowed today** where you are, **where** to fish from the bank or by boat, and **when**. French first. Launching at the fishing opener, May 2027. → <https://omyfish.app>

The app's source is private until launch. This repository shows the decisions behind it; the code in [`samples/`](samples/) is selected files copied unmodified from the Java services (as of 2026-11-19). Full source access on request: contact@omyfish.app

**Start here:**
1. [Case study 1](cases/rules-not-llm.md): where *not* to use an LLM.
2. [`ARCHITECTURE.md`](ARCHITECTURE.md): the Java backend in C4 diagrams.
3. [`openapi/`](openapi/): the API contract.

## Live links

- **Product page:** <https://omyfish.app> (pre-launch, launch planned May 2027)
- **Live AI demo:** <https://huggingface.co/spaces/fenghebonjour/omyfish> (may take a minute to wake up if idle)
- **Author:** <https://github.com/fenghebonjour>

## Three problems, and how they were solved

| | Problem | Decision | Result |
|---|---|---|---|
| 1 | [The chatbot said "6 walleye" on a day walleye was closed](cases/rules-not-llm.md) | Rules are answered by code, because even with correct facts the LLM dropped the closure in about 2 of 8 live runs; the LLM keeps tackle and technique questions | Questions on limits, seasons and legality get a code-written card: open, closed (with the day it reopens), or "unknown", never a guess. Each of the 5 causes has its own regression test |
| 2 | ["No GPS signal" next to the blue dot](cases/stale-location-race.md) | Logs first: an older load landed last. Number the loads; only the latest may show its answer | With the race forced on every run, the card was right in 3 of 3 runs; about 25 lines plus a unit test |
| 3 | [Not losing an event, in Java and in .NET](cases/outbox-java-dotnet.md) | The same transactional outbox, hand-written in Java and MassTransit in .NET | Java: about 100 lines of ours, single instance only. .NET: about 10 lines, safe with several instances. An end-to-end test against real Postgres and RabbitMQ proves the .NET outbox drains |

## How it's built

One developer, [Feng He](https://github.com/fenghebonjour), with an AI pair (Claude Code) writing much of the code. Code is cheap now; my work is deciding what to build, what not to build, and whether the result is right:

- **A bug's cause is confirmed before it's fixed**, with logs or a failing test, never a guess.
- **One change per pull request**, tests run before each one, reviewed and merged by me.
- **The checks don't come from the AI:** official sources for rules, real devices for behaviour, real databases and brokers in tests.

## The pieces

- **iOS app:** Swift, SwiftUI, MapKit. The product.
- **AI service:** Python, FastAPI. The rules engine, the 14-day forecast, fish ID, public fishing spots.
- **Backend:** Java 21, Spring Boot, RabbitMQ, PostGIS. Accounts, catch log, gateway. The same API contract is also implemented in .NET 10 and Django, for comparison.

## Reference

[`ARCHITECTURE.md`](ARCHITECTURE.md) (the Java backend in C4 diagrams) · [`openapi/`](openapi/) (the API contract) · [`deploy/`](deploy/) · [`samples/`](samples/) (Java code) · [`UPDATES.md`](UPDATES.md) (what changed recently)

---

© OMyFish. All rights reserved. Published for review only; no license is granted to use, copy or redistribute its contents. Full source access on request: contact@omyfish.app
