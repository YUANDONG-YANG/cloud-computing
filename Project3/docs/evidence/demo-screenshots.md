# Project 3 Demo Screenshots

Screenshots captured from the deployed Azure environment on 2026-11-24:

These images verify deployment, cache, encryption, authenticated dashboard, filtering,
search, and pagination. The team confirms the Google sign-in flow was completed earlier;
the archived 2026-11-24 smoke test predates that run and did not exercise OAuth.

## Added 2026-11-30

- `google-oauth-client-2026-11-30.png` — Google Cloud OAuth client settings showing the
  Project3 web client, enabled status, and the deployed Function callback URI. Google
  masks the client secret on this page. The team confirms the sign-in flow was completed
  separately; this screenshot captures the provider-side client configuration.
- `google-oauth-dashboard-2026-11-30.jpg` — dashboard immediately after a completed
  Google OAuth sign-in on the redeployed environment (header shows the Google display
  name; Authentication card shows the Google account email).
- Demo video: recorded 2026-11-30 (13:24, 1080p), linked from the Presentation row of
  `docs/reports/Project3-Master-Overview.html`.

**Privacy before sharing:** several screenshots display account email addresses; the
Azure resource screenshot also shows account/subscription identifiers, and
`bcrypt-hash.png` exposes a password hash. These originals need redaction before this
evidence folder is distributed outside the team. The temporary Cosmos evidence user
was removed after the screenshot, but the captured hash remains visible in the image.

- `azure-resources-overview.png` — Azure resource group inventory.
- `function-app-functions.png` — deployed Function App, including the enabled `blob_trigger_clean` trigger.
- `dashboard-authenticated.png` — authenticated dashboard and security cards.
- `health-status.png` — public health endpoint showing Cosmos DB connectivity, 7,806 cached recipes, bcrypt, and service-managed AES-256 encryption.
- `cosmos-cache-documents.png` — Cosmos DB cache document IDs and cache totals.
- `cosmos-encryption.png` — Cosmos DB Data Encryption blade showing service-managed keys.
- `bcrypt-hash.png` — Cosmos DB user document showing a bcrypt hash; the temporary evidence user was removed after capture.

The Function App list confirms the Blob trigger is enabled.

## Added later on 2026-11-24

- `dashboard-diet-filter.png` — Keto filter applied: every row is Keto, footer reads 1512 total over 76 pages.
- `dashboard-keyword-search.png` — search for "chicken": 732 total over 37 pages.
- `dashboard-pagination.png` — page 2 of the chicken search: rows 21–40, page 2 highlighted, Previous enabled.

Each of these three is a composite of two crops from the same browser view (top
controls and table footer), joined at a dashed line.

The Blob trigger log that was unavailable earlier is now recorded: a live
v1 → v2 upload and its reversal each produced exactly one `blob_trigger_clean`
execution. See `trigger-once-2026-11-24.md`.
