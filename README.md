# ParkPass Hyderabad - seat booking backend

Python stdlib only (no pip install). SQLite in WAL mode. Single process, threaded.

## Run
    python3 server.py              # http://localhost:8000
    python3 test_concurrency.py    # runs G1-G5 checks against a temp DB

Demo organiser login: `organiser@demo.local` / `organiser123` (override with `ORGANISER_PASSWORD`).
Anyone can sign up; tick "organiser" at signup to create events.

Env: `PORT`, `DB_PATH`, `HOLD_TTL` (default 120s), `MAX_SEATS_PER_HOLD` (default 10).

## Photo
Put your own licensed park photo at `hero.jpg` (same folder). Falls back to `hero.svg`.

## How the guarantees work
| | |
|---|---|
| G1 no oversell | One conditional `UPDATE ... WHERE remaining >= n` inside `BEGIN IMMEDIATE`; `CHECK(remaining BETWEEN 0 AND capacity)` |
| G2 expiry | Background sweeper every 2s plus lazy expiry inside every hold; UI/API also treat lapsed holds as expired |
| G3 idempotent confirm | `UNIQUE(user_id, idem_key)` on bookings, `UNIQUE(hold_id)`; replay returns the stored booking (200, `replayed: true`) |
| G4 owners only | Every hold/booking mutation checks `user_id` server-side -> 403 |
| G5 reconcile | `GET /api/events/{id}/reconcile` |

## API
POST /api/signup, /api/login, /api/logout · GET /api/me
GET /api/events, /api/events/{id} · POST /api/events (organiser)
POST /api/events/{id}/holds `{seats}` · POST /api/holds/{id}/confirm (header `Idempotency-Key`)
POST /api/holds/{id}/cancel · POST /api/bookings/{id}/cancel · GET /api/my

## Deploy
SQLite needs a persistent disk and a single instance. Use Render, Railway or Fly with the Dockerfile and mount a volume at `/data`
(`DB_PATH=/data/booking.db`). Do not run more than one replica.
