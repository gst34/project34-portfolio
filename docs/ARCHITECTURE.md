# Architecture — La Stella

## Stable links and editable destinations

The NFC tag and QR code store the same Project34 URL. Each location has a stable slug. An administrator can edit the destination in the dashboard after the tag has been installed or the QR code printed.

```mermaid
flowchart LR
  A["NFC tap or QR scan"] --> B["Express on Cloudflare Workers"]
  B -->|"Resolve location and record opening"| C["Cloudflare D1"]
  C --> B
  B -->|"HTTP 302 with Cache-Control: no-store"| D["Google review page"]
  E["Authenticated dashboard"] -->|"Update destination"| B
```

| Decision | Benefit and trade-off |
| --- | --- |
| Use a stable Project34 URL | A destination change requires one dashboard edit. The physical product depends on Project34 keeping the hostname and route available. |
| Await the D1 write before redirecting | A successful redirect follows a recorded opening. Database latency and write failures affect the normal redirect. |
| Keep production and staging separate | Changes can be exercised on separate Workers and databases using synthetic staging data. |

## Verification

| Scenario | Expected behaviour |
| --- | --- |
| Update a location’s destination | The original NFC and QR URL returns a temporary redirect to the new destination with `Cache-Control: no-store`. |
| Open an active location’s link | The service records an opening before returning the redirect. |
| Generate an administrator test event | The ordinary opening total stays unchanged in version 0.5. |
| Open an unknown, inactive, or archived location | The service returns `404` without recording an opening. |

The recorded 0.5 staging verification includes 87 passing automated tests and a deployed smoke test that added one ordinary opening while leaving the test-event count unchanged.

The application records the location, timestamp, broad device category, and test flag in the 0.5 schema. Scan records exclude visitor identifiers. Repeat requests can contribute multiple times to the total.

[Verification evidence](evidence/VERIFICATION.md) · [Back to the portfolio](../README.md)
