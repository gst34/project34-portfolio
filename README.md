# Project34 / La Stella — NFC and QR Redirect Service

La Stella is a countertop prototype that lets customers tap an NFC tag or scan a QR code to open a local business’s Google review page. Both entry points use a stable Project34 link, so an administrator can change the destination without rewriting the tag or reprinting the QR code.

I designed and piloted the prototype and built the redirect service, management dashboard, and product site. During the pilot, I observed intermittent NFC reads and used on-site feedback to select a replacement tag.

**Portfolio access.** Approximately 90% of the project materials are kept private. This public portfolio presents the design, architecture, and pilot. The implementation repository requires authorised access.

[How it works](#how-it-works) · [What I built](#what-i-built) · [Architecture](docs/ARCHITECTURE.md) · [Pilot](docs/PILOT.md) · [Product site in Italian](https://la-stella-project34.imac-spa-7941.chatgpt.site/la-stella/)

<img src="media/la-stella.webp" alt="Concept render of La Stella, a hollow yellow star-shaped countertop unit against a dark background" width="680">

*La Stella concept render.*

## How it works

1. A customer taps La Stella with a phone or scans its QR code.
2. The backend looks up the configured destination, records a link opening in D1, and returns an HTTP `302` with `Cache-Control: no-store`.
3. The customer reaches the business’s Google review page and decides whether to leave a review.

Waiting for the database write ties a successful redirect to a recorded event. It also means database delays and failures affect the redirect. An administrator can replace the destination in the dashboard while the physical link stays the same.

## What I built

| Component | What it does | Stack |
| --- | --- | --- |
| Redirect service | Maintains stable links, resolves editable destinations, and records opening events | JavaScript, Express 5, Cloudflare Workers, D1 (SQLite) |
| Management dashboard | Supports authenticated location management, printable QR codes, scan history, CSV export, and 7- and 30-day analytics in staging | Server-rendered HTML, CSS, and JavaScript |
| Product site | Explains the NFC/QR flow and presents the concept and FAQs | React, TypeScript, Vinext |

## Verification

The recorded staging verification for version `0.5` includes **87 passing automated tests**, frontend checks, and a deployed smoke test. The smoke test observed a temporary redirect with `Cache-Control: no-store` and exactly one new ordinary opening while the test-event count stayed unchanged. Production and staging use separate Workers and databases. [Design decisions and verification](docs/ARCHITECTURE.md)

Dashboard counts measure link openings. Repeat requests may generate multiple events. Published reviews and unique visitors are outside this metric.

## Pilot and next step

Intermittent reads during the pilot prompted the choice of a replacement NFC tag. The observation was qualitative. A follow-up would compare the two tags on the same enclosure across phone models, cases, and placements, recording successful reads and attempts for each condition. [Pilot observation and follow-up plan](docs/PILOT.md)

## Product site preview

[![Italian Project34 product homepage](media/sito-project34.jpg)](https://la-stella-project34.imac-spa-7941.chatgpt.site/)

*Alessandro Giostra · Project34*
