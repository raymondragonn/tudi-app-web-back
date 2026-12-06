# Tudi Backend

REST API behind Tudi, an e-learning platform with a paid, phase-based course. It handles accounts, Stripe payments, course progress and support requests. The front end lives in a separate private repository.

**Category:** Work · Back end of the Tudi e-learning platform
**Status:** Live at https://www.holatudi.com
**Stack:** Python · FastAPI · SQLAlchemy · MySQL · Stripe · JWT

## Features

- Authentication: register, login with JWT, token verification and password reset by email (`/api/auth`)
- Stripe payments: card payment intents, bank transfer intents (`customer_balance`), payment history, a "has paid" check, product management and a webhook endpoint (`/api/payments`)
- Course progress across sequential phases: start, complete, access check and status per phase (`/api/course`)
- Public help-request form that emails the support team and sends a confirmation to the user (`/api/support/request-help`)
- SQL scripts for the database, course tables and payment tables (`create*.sql`)

## Getting started

Prerequisites: Python 3, a MySQL database named `tudi` and a Stripe account.

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Copy `.env.example` to `.env` and fill in `DATABASE_URL` (e.g. `mysql+pymysql://user:password@localhost:3306/tudi`), `JWT_SECRET`, `SMTP_USER`, `SMTP_PASSWORD`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` and, optionally, `STRIPE_SUCCESS_URL` and `STRIPE_CANCEL_URL`. Tables are created on startup.
3. Run the API:

```bash
uvicorn main:app --reload
```

Interactive docs are available at `/docs`. For production, `gunicorn` with uvicorn workers is included in the requirements.

## Project structure

```
main.py        FastAPI app, CORS and routers
database.py    SQLAlchemy engine and session
models.py      users, payments, products, course phases, progress
routers/       auth, payments, course, support
services/      business logic (auth, Stripe, course, support email)
schemas/       Pydantic models
config/        Stripe configuration from environment variables
```

## Credits

Team project. Original repository: [Scurvybelt/TudiBackend](https://github.com/Scurvybelt/TudiBackend).
