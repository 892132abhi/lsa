# LSA Service Booking Module

**Candidate:** Abhiram
**Contact:** [add phone] · [add email]
**Position:** Python Backend Developer — HabotConnect Hiring Project
**Submission date:** August 2026

A backend prototype for HabotConnect's platform connecting parents with Learning Support Assistants (LSAs) for children with learning difficulties. Built with Django REST Framework and PostgreSQL, covering parent/LSA registration, an optimized availability search, a booking API with double-booking prevention, and an idempotent payment webhook.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [Database Schema](#database-schema)
- [API Endpoints](#api-endpoints)
- [Query Optimization](#query-optimization)
- [Booking Validation Rules](#booking-validation-rules)
- [Payment Webhook & Idempotency](#payment-webhook--idempotency)
- [Architecture: Why MVT](#architecture-why-mvt)
- [Running Tests](#running-tests)
- [CI/CD](#cicd)
- [Known Issues Fixed](#known-issues-fixed)

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Django 5 + Django REST Framework |
| Database | PostgreSQL |
| Testing | pytest + pytest-django |
| CI | GitHub Actions |
| Auxiliary | Python `requests` (mock payment gateway integration pattern) |

---

## Project Structure

```
LSA/
├── LSA/                    # Project settings, root urls.py
├── Parent/
│   ├── models.py           # Parent
│   ├── serializer.py       # ParentSerializer
│   ├── views.py            # ParentRegister
│   ├── urls.py
│   └── tests.py
├── lsa_profile/
│   ├── models.py           # LSAProfile, SKill
│   ├── serializer.py       # LSAProfileSerializer, LSASearchSerializer
│   ├── views.py            # LsaProfileView, LsaProfileSearchView
│   ├── urls.py
│   └── tests.py
├── Booking_Request/
│   ├── models.py           # BookingRequest
│   ├── serializer.py       # BookingRequestSerializer
│   ├── views.py            # BookingCreateView
│   ├── urls.py
│   └── tests.py
├── Payment/
│   ├── models.py           # Payment
│   ├── serializer.py       # PaymentSerializer
│   ├── views.py            # PaymentWebhookView
│   ├── urls.py
│   └── tests.py
├── requirements.txt
└── README.md
```

---

## Setup Instructions

### 1. Clone and create a virtual environment

```powershell
git clone <repo-url>
cd LSA
python -m venv env
.\env\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
pip install -r requirements.txt
```

### 3. Configure PostgreSQL

Create a database and set connection details in your environment (or `settings.py`):

```
DATABASE_NAME=lsa_db
DATABASE_USER=postgres
DATABASE_PASSWORD=<your-password>
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

### 4. Run migrations

```powershell
python manage.py migrate
```

### 5. Start the development server

```powershell
python manage.py runserver
```

The API is now available at `http://127.0.0.1:8000/`.

---

## Database Schema

Four entities, normalized and indexed:

**Parent**
| Field | Type | Notes |
|---|---|---|
| id | PK | auto |
| name | CharField | |
| email | EmailField | unique, indexed |
| phone | CharField | |
| created_at | DateTimeField | auto_now_add |

**LSAProfile**
| Field | Type | Notes |
|---|---|---|
| id | PK | auto |
| first_name / last_name | CharField | |
| email | EmailField | unique, indexed |
| hourly_rate | DecimalField | |
| skills | ManyToMany → SKill | |
| is_available | BooleanField | indexed |

**BookingRequest**
| Field | Type | Notes |
|---|---|---|
| id | PK | auto |
| parent | FK → Parent | on_delete=PROTECT |
| lsa | FK → LSAProfile | on_delete=PROTECT |
| start_time / end_time | DateTimeField | both indexed |
| status | CharField | PENDING / CONFIRMED / FAILED / CANCELLED, indexed |
| created_at | DateTimeField | auto_now_add |

Composite index on `(lsa, start_time, end_time)` to make the overlap-check query fast.

**Payment**
| Field | Type | Notes |
|---|---|---|
| id | PK | auto |
| booking | FK → BookingRequest | on_delete=CASCADE |
| amount | DecimalField | |
| status | CharField | SUCCESS / FAILED |
| transaction_id | CharField | **unique** — backs webhook idempotency |
| payment_date | DateTimeField | auto_now_add, indexed |

**Relationships:** 1 Parent → many Bookings. 1 LSA → many Bookings (`PROTECT` keeps booking history intact even if an LSA record is later deleted). 1 Booking → many Payments in the schema, though in practice one booking settles to a single successful payment.

---

## API Endpoints

| Method | Endpoint | Purpose | Status Codes |
|---|---|---|---|
| POST | `/parents/ParentRegister/` | Register a parent | 201 / 400 |
| POST | `/profile/createprofile/` | Create an LSA profile with skills | 201 / 400 |
| GET | `/profile/search/?skills=<name>` | Search available LSAs, optionally by skill | 200 |
| POST | `/booking/` | Create a booking with conflict validation | 201 / 400 |
| POST | `/payments/webhook/` | Mock payment gateway callback | 200 / 400 / 404 |

### POST `/parents/ParentRegister/`

```json
// Request
{
  "name": "Rahul Kumar",
  "email": "rahul@example.com",
  "phone": "9876543210"
}

// 201 Response
{
  "id": 1,
  "name": "Rahul Kumar",
  "email": "rahul@example.com",
  "phone": "9876543210",
  "created_at": "2026-08-12T06:45:00Z"
}
```

### POST `/profile/createprofile/`

```json
// Request
{
  "first_name": "Arjun",
  "last_name": "Nair",
  "email": "arjun@example.com",
  "hourly_rate": "800.00",
  "skills": ["Autism Support", "Speech Therapy"],
  "is_available": true
}
```

Skills are passed as a flat list of names; unknown names are created on the fly via `get_or_create` and linked through the `skills` many-to-many field.

### GET `/profile/search/?skills=Speech%20Therapy`

Returns only LSAs where `is_available=True`, optionally filtered by skill name. Response uses `LSASearchSerializer`, which renders skills as plain strings:

```json
[
  {
    "id": 3,
    "first_name": "Arjun",
    "last_name": "Nair",
    "email": "arjun@example.com",
    "hourly_rate": "800.00",
    "skills": ["Speech Therapy"],
    "is_available": true
  }
]
```

### POST `/booking/`

```json
// Request
{
  "parent": 1,
  "lsa": 3,
  "start_time": "2026-08-25T10:00:00Z",
  "end_time": "2026-08-25T11:00:00Z"
}

// 201 Response
{
  "id": 7,
  "parent": 1,
  "lsa": 3,
  "start_time": "2026-08-25T10:00:00Z",
  "end_time": "2026-08-25T11:00:00Z",
  "status": "PENDING",
  "created_at": "2026-08-12T06:45:00Z"
}
```

See [Booking Validation Rules](#booking-validation-rules) for the checks that can turn this into a 400.

### POST `/payments/webhook/`

```json
// Request
{
  "booking_id": 7,
  "payment_status": "success",
  "payment_id": "TXN-001",
  "amount": "800.00"
}

// 200 Response
{
  "message": "Payment webhook processed successfully",
  "booking_id": 7,
  "payment_id": "TXN-001",
  "payment_status": "success",
  "booking_status": "CONFIRMED"
}
```

---

## Query Optimization

`GET /profile/search/` avoids the N+1 problem when listing each LSA's skills:

```python
# Naive: 1 query for the LSA list + 1 query per row for lsa.skills.all()
# 50 available LSAs = 51 round trips to Postgres

# Implemented:
lsas = (
    LSAProfile.objects
    .filter(is_available=True)
    .prefetch_related('skills')
    .distinct()
)
```

`prefetch_related('skills')` issues exactly **two** queries total — one for the `LSAProfile` rows, one batched `IN (...)` query for all related skills — regardless of how many LSAs are returned. `.distinct()` guards against duplicate rows when filtering by skill name across the many-to-many join.

---

## Booking Validation Rules

All three checks live in `BookingRequestSerializer.validate()`, so there's a single place a reviewer has to trust rather than three call sites to remember:

1. **Time integrity** — `end_time` must be strictly after `start_time`. Rejects zero-length and inverted windows.
2. **LSA availability** — `is_available` is re-checked at write time (not assumed from a stale search result).
3. **No double-booking** — any existing `PENDING` or `CONFIRMED` booking for the same LSA with an overlapping time range is rejected:

```python
overlapping_booking = BookingRequest.objects.filter(
    lsa=lsa,
    status__in=['PENDING', 'CONFIRMED'],
    start_time__lt=end_time,
    end_time__gt=start_time
).exists()
```

This is a standard half-open interval overlap check, backed by the composite index on `(lsa, start_time, end_time)`.

---

## Payment Webhook & Idempotency

`transaction_id` on `Payment` carries a **unique** database constraint. Before inserting a new `Payment`, the webhook view first checks whether that `transaction_id` already exists:

```python
existing_payment = Payment.objects.filter(transaction_id=payment_id).first()

if existing_payment:
    return Response(
        {"message": "Payment already processed", ...},
        status=status.HTTP_200_OK
    )
```

If the gateway retries the same webhook call (a common real-world scenario), the endpoint short-circuits and returns `200` instead of attempting a duplicate insert.

**State transitions:** `PENDING → CONFIRMED` on `payment_status=success`, `PENDING → FAILED` on `payment_status=failed`. The booking's `status` is only ever updated from inside the webhook handler, keeping the transition logic in one place.

---

## Architecture: Why MVT

- **Model** — `Parent`, `LSAProfile`, `SKill`, `BookingRequest`, `Payment` own their own data integrity: unique constraints, FK `on_delete` behavior, and indexes live next to the fields they protect.
- **View** — Thin DRF `APIView` classes per resource. No business logic lives in the view; it delegates to the serializer and returns the appropriate status code.
- **Serializer (in place of Template)** — This is a JSON API, not a rendered page, so the serializer is the presentation layer: it shapes data in and out and owns cross-field validation (time checks, availability, overlap).

For four small resources with no cross-cutting workflow engine yet, MVT keeps validation, ORM access, and HTTP handling each in one obvious place without introducing a service layer before it's needed.

---

## Running Tests

Activate the virtual environment, then from the project root (`LSA/LSA`):

```powershell
.\env\Scripts\Activate.ps1
python -m pytest -v
```

Expected output:

```
collected 24 items

Parent/tests.py ....
lsa_profile/tests.py ......
Booking_Request/tests.py .......
Payment/tests.py .......

======================== 24 passed ========================
```

### Coverage breakdown

| Module | Tests | Covers |
|---|---|---|
| Parent | 4 | registration, missing fields, invalid email, duplicate email |
| LSA Profile | 6 | creation, skill M2M, duplicate email, search filters, availability exclusion |
| Booking | 7 | success, invalid time window, unavailable LSA, overlap (confirmed & pending), non-overlap |
| Payment | 7 | success, failure, invalid status, missing fields, booking not found, duplicate transaction |

Run a single module's tests with, e.g.:

```powershell
python -m pytest Booking_Request/tests.py -v
```

---

## CI/CD

`.github/workflows/tests.yml` runs the full pytest suite against an ephemeral Postgres service container on every push and pull request:

```yaml
name: Run Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: lsa_test
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: python -m pytest -v
```

No untested code reaches `main` — the 24-test suite is the merge gate.

---

## Known Issues Fixed

**`POST /payments/webhook/` → 500 Internal Server Error**

```
psycopg.errors.UniqueViolation: duplicate key value violates unique constraint
"Payments_payment_transaction_id_key"  DETAIL: Key (transaction_id)=(TXN-001) already exists.
```

- **Root cause:** a retried webhook call replayed the same `transaction_id`. The unique constraint did its job, but the view had no guard before the `INSERT`, so Postgres raised and Django surfaced a raw 500.
- **Fix:** look up `Payment.objects.filter(transaction_id=...)` before creating. If found, short-circuit with `200 "Payment already processed"` instead of attempting the insert again.
- **Verified by:** `test_payment_webhook_duplicate_transaction` — sends the same webhook payload twice, asserts exactly one `Payment` row exists and both calls return `200`.