# Home Maintenance Platform — Backend

Backend for an on-demand home repair marketplace: a client orders a repair, the nearest
available technician gets a timed dispatch offer, sends a quote, does the work, and is paid
from an escrow wallet once the dispute window closes. One Laravel API serves three apps:
the **client** and **technician** Flutter apps and a **Filament** admin panel.

4th-year graduation project — Damascus University, Faculty of Informatics Engineering.
I built the whole backend: API, data model, money flows, background jobs and tests.

## Highlights

- **Escrow wallet with a double-entry ledger.** Every money movement (hold, release, refund,
  commission, withdrawal) is written as paired `wallet_transactions` entries with
  idempotency keys, so a retried request never moves money twice.
- **Race-safe state changes.** Technician assignment and fund release use row locks
  (`lockForUpdate`) and compare-and-set checks. Example: a client opening a dispute and the
  scheduler releasing funds at the same moment — exactly one wins, never both
  (see [docs/flows.md](docs/flows.md)).
- **Timed dispatch.** Offers go to the nearest technician with a configurable window (90 s by default); expired
  offers move on to the next technician automatically.
- **Full order lifecycle:** quotes and add-on quotes, parts waits, closure codes verified
  server-side, warranties, reviews, scheduled appointments, cancellations and no-shows.
- **11 scheduled jobs** (expire offers/quotes, release settled orders, retry payouts,
  appointment reminders…) run in a dedicated scheduler container.
- **Swappable integrations behind interfaces:** push (FCM), SMS, and live location
  (Firebase) each have a real driver and a log driver for local work and tests.
- **Admin panel (Filament):** orders, disputes, technician approval and flags, deposits,
  withdrawals, categories and app settings.

## Tech stack

Laravel 13 · PHP 8.3 · MySQL 8 · Redis 7 · Sanctum · Filament · Firebase (FCM, Realtime) ·
Docker Compose · Caddy (HTTPS) · PHPUnit · PHPStan · Pint

## Architecture

```
Client app ─┐                       ┌─► MySQL 8   (26 tables, ledger)
Tech app  ──┼─► Caddy ─► Laravel API ┼─► Redis     (cache, queue)
Admin     ──┘     (HTTPS)  │         └─► Firebase  (push, live location)
                           ├─ queue worker      (push notifications)
                           └─ scheduler         (11 timed jobs)
```

Business logic lives in `app/Services` (e.g. `EscrowService`, `AssignmentService`,
`DisputeService`); controllers stay thin.

## Running locally

```bash
cp .env.example .env          # set DB_* and drivers
docker compose up -d --build
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

API: `http://127.0.0.1:8081/api` · Admin panel: `/admin` · phpMyAdmin is included in the compose file.

No Firebase or SMS credentials are needed to start: `PUSH_DRIVER`, `SMS_DRIVER` and
`REALTIME_DRIVER` default to `log`, so push messages, SMS and location updates are written
to the log instead of being sent.

## Tests

```bash
php artisan test
```

55 feature test files (~390 tests) cover the money flows, dispatch, quotes, disputes,
warranties and scheduled jobs.

## Docs

- [docs/flows.md](docs/flows.md) — money and order flows as sequence diagrams
- [docs/TODO.md](docs/TODO.md) — known limitations and deliberately deferred work
- [docs/postman](docs/postman) — Postman collection for the API
