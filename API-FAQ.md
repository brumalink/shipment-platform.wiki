# API FAQ

**Why is the default page size only 50?**
To protect small clients. Pass `limit` explicitly, up to 500.

**Can a shipment's product profile be changed after creation?**
No. The temperature limits are copied onto the shipment at creation (ADR 0002). Cancel and re-create instead.

**Why do I get 401 on `POST /readings`?**
Batches must be signed (`X-Tracker-Signature`, HMAC-SHA256 of the raw body) since v2.3.1. See `docs/ingestion.md`.

**What does `intact: false` on the custody endpoint mean?**
A past custody event was altered, removed or reordered. Stop and inform QA immediately – this is a GDP incident.

**How do I test excursions in staging?**
Use tracker ID `BLT3-00TEST` – the staging bridge lets you inject readings for it.
