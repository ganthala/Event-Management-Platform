# Event Management Platform

A full-stack event discovery, ticketing, and management platform built with a **Django / Django REST Framework** backend, **React / Vite** frontend, **Celery + Redis** background processing, QR code ticket generation, email notifications, and role-based dashboards for attendees, organizers, and admins.

## Key Features
- **Role-Based Authentication:** Sign up and sign in as an **Attendee** or **Organizer**, plus **Admin** oversight.
- **Event Discovery & Map Search:** Browse and filter events by category, date, or city/location, including radius-based discovery (*Happening Near You* with Leaflet/OpenStreetMap).
- **Organizer Control Center:** Create, update, and manage events (including map venue selection), track seat capacity, and view per-event revenue, attendance, and review analytics.
- **Booking, Cancellation & Refunds:** Book tickets with QR code pass generation, view booking history, submit ratings/reviews, and receive automated confirmation, cancellation, and refund emails.
- **Admin Terminal:** Monitor users, live events, bookings, revenue/GMV, and user/organizer audit trails.

## Tech Stack
- **Frontend:** React, Vite, HTML, CSS, JavaScript
- **Backend:** Python, Django, Django REST Framework
- **Async / Queue:** Celery, Redis
- **Database:** SQLite (local development), PostgreSQL (production)
- **Payments & Deployment:** Stripe package (mock payment/refund flow documented in report), Gunicorn, Docker, Render (`render.yaml`)

## Repository Structure
- `event-platform/backend/` — Django project (`config/`, `events/`, `bookings/`, management and audit scripts)
- `event-platform/RUN_GUIDE.md` — Local setup and execution guide
- `requirements.txt` — Python dependencies
- `render.yaml` — Render Blueprint deployment configuration

## Getting Started
1. Clone the repository and review `event-platform/RUN_GUIDE.md` for backend and frontend setup, migrations, and server commands.
2. Run Redis (if using Celery workers locally) and configure environment variables (`SECRET_KEY`, email settings, broker URL, and any payment keys) outside version control—never commit `.env` files.

## Notes
- Keep generated test ticket images under `media/qrcodes/` and stray root artifacts (such as an unused `package-lock.json`) out of future commits where possible.
