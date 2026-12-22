# Event Management Platform

A full-stack platform for discovering events, booking tickets and managing events, built with Django REST Framework and React.

## Features

- **Roles:** attendee, organizer and admin accounts, with JWT authentication.
- **Discovery:** browse events and find nearby ones on a Leaflet map.
- **Organizer dashboard:** manage events and ticket types, and view analytics.
- **Booking:** book tickets, get a QR code pass, cancel bookings and rate events.
- **Email:** booking, cancellation and refund confirmations.
- **Admin:** admin dashboard, Django admin and an analytics page.
- **Payments:** mock flow for development. No real money is charged.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router, Leaflet, Framer Motion |
| Backend | Python, Django 5, Django REST Framework, Simple JWT |
| Database | SQLite (local), PostgreSQL (via `DATABASE_URL`) |
| API docs | drf-spectacular (Swagger UI) |
| Deployment | Gunicorn, WhiteNoise, Render, Docker Compose |

## Project Structure

```
.
├── event-platform/
│   ├── backend/
│   │   ├── config/      # Settings and root URLs
│   │   ├── users/       # Registration, login, profiles, roles
│   │   ├── events/      # Events, categories, ticket types, ratings, analytics
│   │   ├── bookings/    # Bookings, QR codes, emails
│   │   └── payments/    # Payment endpoints
│   ├── frontend/        # React app
│   ├── docker-compose.yml
│   └── RUN_GUIDE.md
└── render.yaml
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js 20.19+ or 22.12+

### 1. Backend

```bash
cd event-platform/backend
python -m venv venv
source venv/bin/activate        # Windows: .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API runs at `http://localhost:8000`. 

To use the admin dashboard, also give your superuser the admin role (replace `yourname`):

```bash
python manage.py shell -c "from users.models import User; User.objects.filter(username='yourname').update(role='admin')"
```

Run this from the backend folder, in another terminal with the virtual environment active.

### 2. Frontend

In a second terminal:

```bash
cd event-platform/frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

### 3. Sample data (optional)

```bash
cd event-platform/backend
python seed_v5_variations.py
```

## Environment Variables

Create `event-platform/backend/.env`. Never commit this file.

```ini
SECRET_KEY=replace-with-a-long-random-string
DEBUG=True

# Optional: real email. Without these, emails print to the console.
# EMAIL_HOST_USER=you@example.com
# EMAIL_HOST_PASSWORD=your-app-password
# DEFAULT_FROM_EMAIL=you@example.com
```

For production, also set `DEBUG=False`, `DATABASE_URL` and `CORS_ALLOWED_ORIGINS`.

## API Overview

Interactive documentation is at `http://localhost:8000/api/docs/`.

| Endpoint | Purpose |
|---|---|
| `/api/users/register/`, `/api/users/login/` | Sign up and get tokens |
| `/api/users/profile/` | Current user |
| `/api/events/`, `/api/categories/`, `/api/ticket-types/` | Event data |
| `/api/ratings/` | Ratings and reviews |
| `/api/bookings/`, `/api/bookings/{id}/cancel/` | Book and cancel |
| `/api/payments/` | Payment endpoints |
| `/api/analytics/` | Analytics |

## Deployment

`render.yaml` defines a PostgreSQL database, the Django backend and the static frontend for Render.

## Known Limitations

- Payments are mocked. The real Razorpay client is commented out.
- Some frontend requests are hardcoded to `http://localhost:8000`, so a deployed frontend needs these changed to use `VITE_API_URL`.
- Celery and Redis are configured, but no background tasks are defined yet.
