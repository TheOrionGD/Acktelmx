# Acceptance Criteria — Acktelmx

> **Cross-references:** [README](README.md) · [PRD](PRD.md) · [Task Tracking](TASK.md) · [API Documentation](API_DOCUMENTATION.md)

---

## 1. Feature Acceptance Criteria

### AC-01: Dual-Role Authentication
- **Preconditions:** Valid user record in `users` collection.
- **Expected Behaviour:** `/auth/login` issues JWT with `role: OPERATOR`; `/auth/owner-login` issues JWT with `role: DEVICE_OWNER`.
- **Negative Scenario:** `DEVICE_OWNER` token calling `OPERATOR`-only endpoint (`/vault/<module>`) returns `403 Forbidden`.
- **Verification Status:** Implemented in `backend/app.py`; manually testable via `test/api_test.js`.

### AC-02: Tokenized Tracking Request & Enrollment
- **Preconditions:** Authenticated `OPERATOR`.
- **Expected Behaviour:** `POST /tracking-requests` creates a unique token; `POST /device-registrations` enrolls the device and writes to `consent_audit_logs`.
- **Negative Scenario:** Invalid or expired token returns `400`/`404` and displays `registration-expired.html`.
- **Verification Status:** Implemented in `backend/app.py` and `frontend/enrollment/`.

### AC-03: Consent Revocation
- **Preconditions:** Authenticated `DEVICE_OWNER` with an enrolled device.
- **Expected Behaviour:** `POST /consent/revoke` disables tracking and appends an immutable record to `consent_audit_logs`.
- **Verification Status:** Implemented in `backend/app.py` and `frontend/owner/consent-management.html`.

### AC-04: Live Telemetry & Haversine Geofencing
- **Preconditions:** Enrolled device with active consent and configured geofence (`POST /geofence`).
- **Expected Behaviour:** `POST /device-location` stores coordinates in `locations`, broadcasts over `/ws`, and creates an alert in `alerts` if Haversine distance exceeds `radius`.
- **Verification Status:** Implemented in `backend/app.py` and `frontend/js/live-monitor.js`.

### AC-05: Fernet Encrypted Vault
- **Preconditions:** Authenticated `OPERATOR`.
- **Expected Behaviour:** `POST /vault/<module>` encrypts payload with `Fernet` (`PBKDF2HMAC`); `GET /vault/<module>` decrypts and returns records.
- **Verification Status:** Implemented in `backend/app.py`.
