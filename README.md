# Ticket Sales and Event Booking System

Full-stack take-home: Django/DRF API + Next.js frontend for online ticket sales, POS cash sales, QR check-in, and organizer payouts.

| Path | Project |
| --- | --- |
| `backend/` | Django API, Postgres, Redis, demo seed |
| `frontend/` | Next.js UI (attendee, organizer, POS, scanner, admin) |

## Run with Docker Compose (recommended)

```bash
cp backend/.env.example backend/.env
# Optionally set DJANGO_SECRET_KEY and DJANGO_DB_PASSWORD in backend/.env
docker compose up --build
```

- Web: http://localhost:3000  
- API: http://localhost:8000  
- API docs (staff): http://localhost:8000/docs/

On startup the API migrates and loads demo accounts/events.

## Demo accounts

Password for every role: `NotAWeakPassw0rd!`

| Role | Email |
| --- | --- |
| Administrator | admin@demo.test |
| Organizer | organizer@demo.test |
| Attendee | attendee@demo.test |
| Point of sale | pos@demo.test |
| Scanner | scanner@demo.test |

## What to try

1. **Attendee** — `/events` → buy (simulated payment) → `/tickets` QR  
2. **Organizer** — `/organizer` events, team, balance, payouts, sales  
3. **POS** — `/pos` cash sale → `/pos/sales`  
4. **Scanner** — scan ticket QR (opens `/scan/check-in/...`) or paste on `/scan`  
5. **Admin** — `/admin` organizers, fees, payouts  

## Local development (optional)

Backend only:

```bash
cd backend
cp .env.example .env
docker compose up --build   # uses backend/compose.yml
```

Frontend against a running API:

```bash
cd frontend
cp .env.example .env.local
# API_URL=http://localhost:8000
yarn install && yarn dev
```

## Known limitations

- No per-booking refunds/voids after confirmation (event cancel voids unused tickets only)
- Payment is simulated (no real gateway / email delivery)
- Password-reset UI depends on mail config; demo accounts need no first-login password change

More detail: `backend/README.md` (schema, locks, employer path map) and `frontend/README.md`.
