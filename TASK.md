# Development Task Tracking — Acktelmx

> **Cross-references:** [README](README.md) · [PRD](PRD.md) · [Acceptance Criteria](ACCEPTANCE_CRITERIA.md) · [Changelog](CHANGELOG.md)

---

## 1. Completed Tasks

- [x] Dual-role JWT authentication (`/auth/register`, `/auth/login`, `/auth/owner-login`, `/auth/refresh`) in `backend/app.py`.
- [x] Tokenized tracking requests (`/tracking-requests`), QR generation (`/qr`), and email/SMS dispatch.
- [x] Device enrollment (`/device-registrations`), consent management (`/my-device/consent`, `/consent/revoke`), and `consent_audit_logs`.
- [x] Live GPS telemetry ingestion (`/device-location`, `/location`) and `/ws` WebSocket broadcasting.
- [x] Circular Haversine geofencing (`/geofence`) and breach alerts (`/alerts`).
- [x] Fernet-encrypted operator vault (`/vault/<module>`).
- [x] Groq AI assistant proxy (`/proxy/groq`).
- [x] Multi-portal static PWA frontend (`frontend/`) and JavaFX 17 desktop client (`java-dashboard/`).
- [x] Complete documentation suite (`README.md`, `PRD.md`, `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `API_DOCUMENTATION.md`, etc.).

---

## 2. Pending Tasks & Technical Debt

| ID | Task | Priority | Category | Notes |
|---|---|---|---|---|
| T-01 | Modularize `backend/app.py` (2,568 lines) into Flask Blueprints | High | Technical Debt | Improves maintainability and testability |
| T-02 | Replace `memory://` in `Flask-Limiter` with Redis | Medium | Reliability | Required for multi-worker Gunicorn deployments |
| T-03 | Add automated `pytest` unit & integration test suite | High | Testing | Currently only manual scripts exist in `test/` |
| T-04 | Configure CI/CD pipeline (GitHub Actions) | Medium | DevOps | Automate linting, tests, and deployment checks |
| T-05 | Replace static salt in `get_vault_cipher()` | Medium | Security | Currently uses `b'acktelmx_security_salt'` |

---

## 3. Verification Evidence

- **Manual API Diagnostics:** `test/api_test.js` (browser console diagnostic script).
- **Database Inspection:** `test/view_db.py` and `test/clear_db.py`.
- **Runtime Launcher:** `run-system.bat` for local Windows multi-service startup.
