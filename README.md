# La Stella · Project34

**A field-piloted NFC and QR prototype with an editable redirect service.**

La Stella lets customers tap a countertop NFC tag or scan a QR code to open a local business’s Google review page. Both entry points use a stable Project34 URL. An administrator can change the destination after installation while the existing tag and printed QR code keep working.

I designed and piloted the prototype and built the redirect service, management dashboard, and product site. Intermittent NFC reads observed during the pilot led me to select a replacement tag.

**Verified in staging.** One request returned HTTP `302` with `Cache-Control: no-store`, added one ordinary opening, and left the test-event count unchanged. The release verification recorded **87 passing automated tests**. [Inspect the test evidence](docs/evidence/VERIFICATION.md)

[Architecture](docs/ARCHITECTURE.md) · [Verification](#verification) · [Pilot and follow-up](docs/PILOT.md)

**Portfolio access.** Approximately 90% of the project materials are kept private. This public case study covers the design, architecture, pilot, and recorded verification. The implementation repository requires authorised access.

## How the service works

```mermaid
flowchart LR
    A["NFC tag or printed QR"] --> B["GET /r/:slug"]
    B --> C["Express on Cloudflare Workers"]
    C -->|"Look up location, then record opening"| D["Cloudflare D1"]
    D --> C
    C -->|"302 with Cache-Control: no-store"| E["Configured review destination"]
    F["Authenticated dashboard"] -->|"Update destination"| C
```

The Worker resolves the location and records the opening before sending the redirect. Unknown, inactive, and archived locations return `404`. Waiting for the insert ties a successful redirect to a recorded event. Database latency and write failures therefore affect the user-facing redirect.

A location has a unique slug and an editable destination. Opening events reference the location and store a UTC timestamp, a broad device category, and, in version 0.5, a test flag. The dashboard excludes administrator-generated test events from ordinary opening totals.

## What I built

| Component | Scope | Technologies |
| --- | --- | --- |
| Redirect service | Stable URLs, editable destinations, and opening events | JavaScript, Express 5, Cloudflare Workers, D1 (SQLite) |
| Management dashboard | Authenticated location management, printable QR codes, scan history, and CSV export. The staging build adds 7- and 30-day analytics. | Server-rendered HTML, CSS, and JavaScript |
| Product site | Project overview, NFC/QR walkthrough, concept render, and FAQs | React, TypeScript, Vinext |

## Verification

The [public evidence record](docs/evidence/VERIFICATION.md) documents the staging smoke result, the local Worker and D1 check, and what the automated destination-edit test asserts.

- The staging smoke request returned HTTP `302` with `Cache-Control: no-store`.
- The ordinary opening count increased from 6 to 7, and the test-event count stayed at 43.
- An automated test confirms that changing the stored destination preserves the location slug.
- Staging and production use separate Workers and D1 databases.

Dashboard figures represent requests to Project34 links. Repeat requests can generate multiple events. Published reviews and unique visitors are outside this metric.

[Architecture decisions and expected behaviour](docs/ARCHITECTURE.md)

## Prototype and pilot

![Concept render of the yellow La Stella countertop unit](media/la-stella.webp)

*Concept render.*

During the on-site pilot, I observed intermittent NFC reads. I used the observation and on-site feedback to choose a replacement tag. The pilot did not measure a comparative read-success rate.

A controlled follow-up would compare both tags on the same enclosure across phone models, cases, and placements. The outcome would be successful reads over total attempts for each condition.

[Read the pilot notes](docs/PILOT.md) · [Visit the Italian-language product site](https://la-stella-project34.imac-spa-7941.chatgpt.site/la-stella/)

*Alessandro Giostra · Project34*
