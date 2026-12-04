# User Journey Documentation — Acktelmx

> **Cross-references:** [README](README.md) · [PRD](PRD.md) · [Design](DESIGN.md) · [API Documentation](API_DOCUMENTATION.md)

---

## 1. User Roles and Permissions

- **Tracking Operator (`OPERATOR`):** Logs in via `frontend/auth/operator-login.html` or `AcktelmxDashboard.java`. Can create tracking requests, view live maps, configure geofences, read alerts, and access `/vault/<module>`.
- **Device Owner (`DEVICE_OWNER`):** Enrolls via `frontend/enrollment/device-registration.html` and logs in via `frontend/auth/owner-login.html`. Can inspect their own device, grant/update consent, and revoke consent.

---

## 2. Core Consent-First Tracking Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#414A4C', 'primaryTextColor': '#E5E4E2', 'primaryBorderColor': '#D4AF77', 'lineColor': '#C0C0C0'}}}%%
sequenceDiagram
    participant Op as Operator (OPERATOR)
    participant API as Flask Backend (app.py)
    participant Own as Device Owner (DEVICE_OWNER)

    Op->>API: POST /auth/login
    API-->>Op: JWT Access (20m) + Refresh (7d)
    Op->>API: POST /tracking-requests
    API-->>Op: Tracking Token + QR/Email/SMS
    Op->>Own: Share Enrollment Link / QR
    Own->>API: POST /device-registrations (with token)
    API-->>Own: Device Enrolled + Consent Logged
    Own->>API: POST /device-location (lat, lng, timestamp)
    API-->>Op: Broadcast via /ws + Geofence Alert if breached
    Own->>API: POST /consent/revoke
    API-->>Own: Consent Revoked (consent_audit_logs updated)
```

---

## 3. Portal Navigation & Session Handling

- **Initial Entry:** `frontend/landing-page.html` routes users to Operator Login or Owner Login.
- **Token Refresh:** `frontend/js/auth-interceptor.js` attaches `Authorization: Bearer <access_token>` and refreshes expired tokens via `/auth/refresh`.
- **Error Paths:** Expired or invalid enrollment tokens redirect to `frontend/enrollment/registration-expired.html`.
