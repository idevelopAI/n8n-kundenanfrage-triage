# Technical Session — Expense Review API

**Timebox:** approximately 55 minutes of implementation + 5 minutes of walkthrough.

## Business problem

An operations team receives expense claims from employees in EUR, USD and GBP. They need an API that converts every claim into EUR and determines whether it can be approved automatically or needs a human review. Exchange rates come from an external service.

Build a small **Python backend service** that meets the requirements below. Choose your own project structure, implementation approach, and tests. You may use Codex, Claude Code, or another AI coding assistant.

## Functional requirements

### 1. Create an expense — `POST /expenses`

Accept a JSON request with exactly these fields:

```json
{
  "employee_email": "alex@example.com",
  "category": "travel",
  "amount": "250.00",
  "currency": "USD",
  "description": "Train and hotel"
}
```

Validation rules:
- `employee_email`: valid email address.
- `category`: one of `travel`, `meals`, `software`.
- `amount`: a **positive decimal amount**, sent as a string, with at most two decimal places (for example, `"12"`, `"12.5"`, `"12.50"`). Zero and negative values are invalid.
- `currency`: one of `EUR`, `USD`, `GBP` (uppercase).
- `description`: non-empty string, at most 500 characters; trim leading/trailing whitespace.
- Unexpected additional fields are invalid.

Get an EUR exchange rate from the provided rate service (including for EUR itself). Compute `amount_eur = amount * eur_rate`, rounded to two decimal places using **ROUND_HALF_UP**.

Approval thresholds are defined in EUR:

| Category | Automatically approved if amount_eur is... |
|---|---|
| `travel` | <= 300.00 EUR |
| `meals` | <= 75.00 EUR |
| `software` | <= 200.00 EUR |

If the amount exceeds its category threshold, the decision is `needs_review`; otherwise it is `approved`.

Persist the submitted expense and computed result in a local database. On success, return **HTTP 201**, the saved record, and a `Location: /expenses/{id}` header.

Example of a successful response (illustrative ID/timestamp):

```json
{
  "id": 1,
  "employee_email": "alex@example.com",
  "category": "travel",
  "amount": "250.00",
  "currency": "USD",
  "description": "Train and hotel",
  "amount_eur": "225.00",
  "decision": "approved",
  "created_at": "2026-10-14T12:00:00Z"
}
```

### 2. Retrieve one expense — `GET /expenses/{id}`

Return the saved expense, including its EUR amount and decision. Return **HTTP 404** for unknown IDs.

### 3. List expenses — `GET /expenses`

Return saved expenses as a JSON array. An optional `decision` query parameter can filter for `approved` or `needs_review`. Return a JSON array (possibly empty); invalid decision filters should return HTTP 422.

### 4. External rate integration

A ready-to-run local rate service is included in `rate_provider/main.py`. **Do not modify it**. It exposes:

`GET http://127.0.0.1:8001/rates/{currency}`

Send an HTTP header: `Authorization: Bearer interview-demo-key`

Possible successful response:

```json
{"currency": "USD", "eur_rate": "0.90"}
```

The service supports `EUR`, `USD` and `GBP` with deterministic example rates. The key and URL should be read from environment variables (`RATE_API_KEY` and `RATE_API_URL`), not hardcoded in your backend. The provided key is **dummy local test data**, not a real credential.

Handle integration failures:
- If the rate service is unavailable, times out, or returns a 5xx status: return **HTTP 503**.
- If it responds with invalid or unusable rate data, or rejects your backend credentials: return **HTTP 502**.
- **Do not save an expense** if the conversion failed.
- Do not expose API keys or raw internal exception details to callers.

### 5. Tests

Add automated tests for the main business rules and important error cases. At minimum, cover:
- Successful creation, persistence and retrieval.
- Both sides of an approval threshold, including equality.
- Invalid request data.
- Listing and decision filtering.
- External rate service failures, and confirming unsuccessful conversion does not create a database row.

## Technical requirements

- Python 3.11+; use the interpreter already installed on your machine.
- Use FastAPI; other libraries are your choice. The starter includes common dependencies.
- Store expenses in a local persistent database of your choice; restarting the backend must not erase records.
- Everything runs locally. No GitHub push, cloud deployment or paid API calls.
- Keep the solution understandable and proportionate to the timebox.

## Supplied starter repository

- `app/main.py`: minimal FastAPI app with `/health`. Build the expense API here or reorganize as you see fit.
- `rate_provider/main.py`: **provided external rate service**, not part of the implementation assignment.
- `pyproject.toml`: package dependencies.
- `.env.example`: local rate-service configuration.
- `tests/`: starting point for tests.

## Setup and running

From the repository root:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -e '.[test]'
cp .env.example .env
```

Terminal A — rate provider:

```bash
.venv/bin/python -m uvicorn rate_provider.main:app --host 127.0.0.1 --port 8001
```

Terminal B — your backend:

```bash
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Existing starter health check: `http://127.0.0.1:8000/health`. Provider documentation: `http://127.0.0.1:8001/docs`.

## Final five-minute walkthrough

Explain what you implemented, the main request/data flow, your most important architecture decisions, how you tested it, and what you would improve with more time. If something isn't finished, explain what works and what's left.
