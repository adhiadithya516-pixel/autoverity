# AUTOVERITY — API Contract

Version: 1.0

## 1. Base Configuration

- Backend: Node.js + Express
- API prefix: `/api`
- Content-Type: `application/json`
- Authentication: Bearer JWT

## 2. Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Current user |

## 3. Suppliers

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/suppliers` | List suppliers |
| POST | `/api/suppliers` | Create supplier |
| GET | `/api/suppliers/:id` | Supplier details |
| PUT | `/api/suppliers/:id` | Update supplier |

## 4. Assessments

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/assessments/preview` | Calculate risk without saving |
| POST | `/api/assessments` | Create assessment |
| GET | `/api/assessments/:id` | Get assessment |
| GET | `/api/suppliers/:id/assessments` | Supplier assessment history |

## 5. Decisions

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/decisions` | Submit manager decision |
| GET | `/api/decisions` | List decisions |

## 6. Dashboard

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/dashboard/summary` | Dashboard KPIs |
| GET | `/api/dashboard/risk-distribution` | Risk distribution |

## 7. Standard Risk Response

    {
      "supplierId": "uuid",
      "rawScore": 45,
      "finalScore": 45,
      "riskLevel": "HIGH",
      "overrideTriggered": true,
      "overrideReason": "Mandatory certification missing",
      "recommendation": "REQUEST_DOCUMENTS"
    }

## 8. Risk Levels

- LOW: 0–29.9
- MEDIUM: 30–59.9
- HIGH: 60–100

Mandatory certification overrides can raise the final risk level to HIGH.

## 9. Important Rules

1. The backend is the source of truth for risk scoring.
2. The frontend must never calculate or modify risk scores.
3. AI explains the calculated result; it cannot change it.
4. Only managers can submit approval decisions.
5. Every decision must be recorded for audit purposes.
6. All protected endpoints require authentication.