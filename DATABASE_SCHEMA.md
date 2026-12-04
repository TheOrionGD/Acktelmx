# Database Schema — Acktelmx

> **Cross-references:** [README](README.md) · [Architecture](ARCHITECTURE.md) · [API Documentation](API_DOCUMENTATION.md)

---

## 1. Database Engine & Connection

- **Engine:** MongoDB (accessed via `pymongo==4.8.0`)
- **Database Name:** `acktelmx`
- **Connection:** Connects to `MONGODB_URI` (5000ms server selection timeout) and falls back to `mongodb://localhost:27017/` (2000ms timeout) if unreachable.

---

## 2. Collections & Indexes

| Collection | Indexes | Purpose |
| :--- | :--- | :--- |
| `users` | `username` (unique) | Stores `OPERATOR` and `DEVICE_OWNER` accounts with `pbkdf2_sha256` password hashes |
| `devices` | `device_id` (unique) | Registered devices, API keys, and ownership metadata |
| `locations` | `(device_id, 1), (timestamp, -1)` | Time-series GPS coordinates (`lat`, `lng`, `timestamp`) |
| `geofences` | `device_id` (unique) | Circular geofence definitions (`lat`, `lng`, `radius`) |
| `alerts` | — | Geofence breach and telemetry alerts |
| `tracking_requests` | `token` (unique), `phone_number` | Tokenized tracking invitations and status |
| `device_registrations` | `device_id` (unique) | Device enrollment records linked to tracking requests |
| `consent_audit_logs` | `timestamp` | Immutable audit trail of consent grants and revocations |
| `vault_analytics` | — | Fernet-encrypted operator analytics records |
| `vault_threats` | — | Fernet-encrypted threat records |
| `vault_logs` | — | Fernet-encrypted operational logs |
| `vault_files` | — | Fernet-encrypted file metadata |
| `vault_operators` | — | Operator profile records |
| `vault_config` | — | Fernet-encrypted configuration records |

---

## 3. Data Lifecycle & Integrity

- **Indexes:** Created on backend startup in `backend/app.py`.
- **Consent Auditability:** Every consent grant, update, or revocation appends an immutable record to `consent_audit_logs` with a `timestamp`.
- **Encryption at Rest:** `vault_*` collections store Fernet-encrypted payloads derived via `PBKDF2HMAC` (SHA-256, 100,000 iterations).
- **Migrations & Seed Data:** On first startup, `backend/app.py` seeds the default operator account from `OPERATOR_USERNAME` and `OPERATOR_PASSWORD`.
