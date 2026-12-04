# API Documentation — Acktelmx

> **Cross-references:** [README](README.md) · [Architecture](ARCHITECTURE.md) · [Database Schema](DATABASE_SCHEMA.md) · [Security Policy](SECURITY.md)

---

## 1. Overview & Base URLs

- **Local Development:** `http://localhost:5000` (or configured `PORT` in `backend/.env`)
- **Production (Configured):** `https://acktelmx-backend.onrender.com`
- **WebSocket Endpoint:** `/ws` (via `Flask-Sock`)
- **OpenAPI Reference:** `frontend/swagger.yaml`

---

## 2. Authentication & Rate Limiting

- **Auth Scheme:** Bearer JWT (`Authorization: Bearer <access_token>`)
- **Token Lifetimes:** Access token `20 minutes`; Refresh token `7 days`
- **Role Guards:** `operator_required()` (`OPERATOR`) and `owner_required()` (`DEVICE_OWNER`)
- **Rate Limits:** `1000 per day` and `200 per hour` (`Flask-Limiter`, `memory://`, `OPTIONS` exempt)

---

## 3. Endpoints

### Authentication

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register a new `OPERATOR` account |
| `POST` | `/auth/login` | Public | Authenticate `OPERATOR` and issue JWT pair |
| `POST` | `/auth/owner-login` | Public | Authenticate `DEVICE_OWNER` and issue JWT pair |
| `POST` | `/auth/refresh` | Refresh JWT | Issue a new access token |

### Tracking Requests & Invitations

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/tracking-requests` | `OPERATOR` | Create a tokenized tracking request |
| `GET` | `/tracking-requests/<token>/qr` | `OPERATOR` | Generate PNG QR code for the tracking request |
| `POST` | `/tracking-requests/<token>/send-email` | `OPERATOR` | Dispatch tracking invitation via SMTP |

### Device Enrollment & Consent

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/device-registrations` | Public (Token) | Enroll a device using a tracking request token |
| `GET` | `/my-device` | `DEVICE_OWNER` | Retrieve own enrolled device details |
| `POST` | `/my-device/consent` | `DEVICE_OWNER` | Update device tracking consent |
| `POST` | `/consent/revoke` | `DEVICE_OWNER` | Revoke tracking consent and log to `consent_audit_logs` |

### Telemetry, Geofencing & Alerts

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/device-location` | Device / API Key | Ingest GPS coordinates (`lat`, `lng`, `timestamp`) |
| `POST` | `/location` | Device / API Key | Alternate GPS coordinate ingestion endpoint |
| `GET` | `/devices/<device_id>/locations` | `OPERATOR` | Query historical GPS coordinates |
| `POST` | `/geofence` | `OPERATOR` | Create or update circular Haversine geofence |
| `GET` | `/geofence/<device_id>` | `OPERATOR` | Retrieve geofence configuration for a device |
| `GET` | `/alerts` | `OPERATOR` | Retrieve geofence breach and telemetry alerts |
| `WS` | `/ws` | WebSocket | Real-time telemetry broadcast stream |

### Encrypted Vault & AI Proxy

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/vault/<module>` | `OPERATOR` | Encrypt and store payload in `vault_<module>` |
| `GET` | `/vault/<module>` | `OPERATOR` | Decrypt and retrieve records from `vault_<module>` |
| `POST` | `/proxy/groq` | Authenticated | Forward AI query to Groq API using `GROQ_API_KEY` |

---

## 4. Error Response Format

Standard JSON error responses return an `error` message with appropriate HTTP status codes (`400`, `401`, `403`, `404`, `429`, `500`):

```json
{
  "error": "Descriptive error message"
}
```
