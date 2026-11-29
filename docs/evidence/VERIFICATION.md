# Verification evidence — La Stella

This page summarises recorded results from the implementation repository. The two smoke tests used different environments and data. The tables report the observed values.

## Hosted staging smoke test

| Field | Observed value |
| --- | --- |
| Date | 20 September 2026 |
| Build | `0.5.0-staging.1` |
| Environment | Staging Worker and D1, separate from production |
| Request | One GET to an active staging location’s redirect URL |
| Response | HTTP `302`, `Cache-Control: no-store` |
| Ordinary openings | 6 before, 7 after |
| Administrator test events | 43 before, 43 after |
| Health check | HTTP `200`, D1 connected |

The staging verification also recorded **87 passing automated tests**, targeted frontend type and lint checks, and the deployed asset sizes below.

| Output | Observed size | Budget |
| --- | ---: | ---: |
| Worker, gzipped | 333.18 KiB | < 350 KiB |
| Admin CSS | 25.72 KiB | < 27 KiB |
| Admin JavaScript | 3.61 KiB | < 10 KiB |

## Local Worker and D1 smoke test

A clean checkout was run against freshly migrated local D1 with a synthetic fixture. The demo location started with three test events and no ordinary openings.

```text
GET /r/demo-few
Status: 302
Location: https://example.com/project34-staging-review
Cache-Control: no-store
```

One request added one ordinary opening. The three test events were unchanged. The local health endpoint reported a connected database, and an unauthenticated request to the admin dashboard redirected to sign-in.

## Automated destination-edit test

The application test submits an authenticated destination edit and checks that the success response redirects back to the admin location view. It then reads the location using the original slug and checks the newly stored destination and unchanged slug. This verifies the edit contract. The smoke tests above separately verify the public redirect and its recorded opening.

## Evidence limits

These are functional checks for specific builds. The bundle measurements describe artifact sizes. The checks did not measure request latency, service availability, NFC read reliability, or published Google reviews.

[Back to the portfolio](../../README.md) · [Architecture](../ARCHITECTURE.md)
