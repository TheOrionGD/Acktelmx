# Product Requirements Document (PRD) — Acktelmx

> **Cross-references:** [README](README.md) · [Architecture](ARCHITECTURE.md) · [Tech Stack](TECH_STACK.md) · [User Flow](USER_FLOW.md) · [Acceptance Criteria](ACCEPTANCE_CRITERIA.md) · [Task Tracking](TASK.md)

---

## 1. Product Overview and Vision

**Acktelmx** is a consent-first GPS telemetry, real-time WebSocket monitoring, and multi-portal device tracking platform. It enables authorized operators to request location tracking, monitor live coordinates, configure circular geofences, and manage encrypted operational data, while giving device owners explicit control over device enrollment and immediate consent revocation.

**Vision:** Establish a transparent, auditable, and role-separated location telemetry platform where device-owner consent is enforced at the protocol level rather than treated as an afterthought.

---

## 2. Problem Statement and Objectives

### Problem Statement

Conventional GPS tracking systems often lack transparent device-owner consent, immutable audit trails, or strict role-separated access controls. Operators need real-time visibility into monitored devices and geofence breaches, whereas device owners require explicit opt-in workflows and immediate, verifiable consent revocation.

### Product Objectives

1. Enforce explicit, tokenized consent before device tracking begins, with immediate revocation and audit logging (`consent_audit_logs`).
2. Provide real-time GPS coordinate ingestion (`POST /device-location`, `POST /location`) and WebSocket (`/ws`) broadcasting.
3. Support circular Haversine geofencing (`POST /geofence`) with automated breach alerts (`GET /alerts`).
4. Separate `OPERATOR` and `DEVICE_OWNER` capabilities via JWT role claims and route decorators (`operator_required()`, `owner_required()`).
5. Protect sensitive operator records using Fernet symmetric encryption (`/vault/<module>`).

---

## 3. Target Users and User Personas

| Persona | Role Claim | Primary Goals | Key Portals / Endpoints |
|---|---|---|---|
| **Tracking Operator** | `OPERATOR` | Create tracking requests, monitor live maps, configure geofences, review alerts, manage encrypted vault | `frontend/operator/`, `java-dashboard/`, `/tracking-requests`, `/geofence`, `/alerts`, `/vault/<module>` |
| **Device Owner** | `DEVICE_OWNER` | Review tracking invitations, enroll device, inspect own device status, grant or revoke consent | `frontend/enrollment/`, `frontend/owner/`, `/device-registrations`, `/my-device`, `/consent/revoke` |
| **Desktop Operator** | `OPERATOR` | Monitor live device telemetry from a native desktop application | `java-dashboard/src/main/.../AcktelmxDashboard.java` |

---

## 4. Functional Requirements

### Implemented Requirements

- **FR-01 Dual-Role Authentication:** Operator registration/login (`/auth/register`, `/auth/login`), Owner login (`/auth/owner-login`), and token refresh (`/auth/refresh`).
- **FR-02 Tracking Requests & Invitations:** Create tokenized tracking requests (`POST /tracking-requests`), generate QR codes (`GET /tracking-requests/<token>/qr`), and dispatch email (`POST /tracking-requests/<token>/send-email`) or SMS invitations.
- **FR-03 Device Enrollment & Consent:** Register devices via token (`POST /device-registrations`), inspect own device (`GET /my-device`), update consent (`POST /my-device/consent`), and revoke consent (`POST /consent/revoke`) with audit logging (`consent_audit_logs`).
- **FR-04 Live Telemetry & WebSockets:** Ingest GPS coordinates (`POST /device-location`, `POST /location`), query history (`GET /devices/<device_id>/locations`), and stream updates over `/ws`.
- **FR-05 Geofencing & Alerts:** Configure circular geofences (`POST /geofence`, `GET /geofence/<device_id>`) and retrieve breach alerts (`GET /alerts`).
- **FR-06 Encrypted Operator Vault:** Store and retrieve encrypted module data (`POST /vault/<module>`, `GET /vault/<module>`).
- **FR-07 AI Assistant Proxy:** Forward authenticated AI queries to Groq (`POST /proxy/groq`).
- **FR-08 Desktop Dashboard:** Provide a JavaFX 17 desktop client (`AcktelmxDashboard.java`).

---

## 5. Non-Functional Requirements

- **Security:** `pbkdf2_sha256` password hashing, JWT access (20m) and refresh (7d) tokens, `Flask-Limiter` (`1000/day`, `200/hour`), CORS origin allowlisting, and Vercel security headers (`frontend/vercel.json`).
- **Reliability:** MongoDB Atlas connection (`MONGODB_URI`, 5000ms timeout) with automatic fallback to `mongodb://localhost:27017/` (2000ms timeout).
- **Compatibility:** Python `3.11.8` backend, static HTML5/CSS3/Vanilla JS PWA frontend, Java `11` / JavaFX `17.0.2` desktop client.

---

## 6. User Stories and Use Cases

1. **As an Operator**, I want to generate a tokenized tracking request and share it as a QR code or email so that a device owner can explicitly opt in.
2. **As a Device Owner**, I want to enroll my device using the tracking token and revoke consent at any time from my portal so that my location is never tracked without permission.
3. **As an Operator**, I want to receive real-time location updates over WebSockets and alerts when a device breaches a circular geofence.
4. **As an Operator**, I want sensitive operational logs and threat records encrypted at rest in `/vault/<module>`.

---

## 7. Product Scope, Dependencies, and Constraints

### Scope

- **In Scope (Implemented):** Dual-role auth, tokenized tracking requests, QR/email/SMS dispatch, device enrollment, consent audit logging, live GPS ingestion, `/ws` broadcasting, Haversine geofencing, Fernet vault, Groq AI proxy, Web PWA, JavaFX desktop client.
- **Out of Scope / Planned:** Automated `pytest` suite, CI/CD pipelines, Redis-backed rate limiting, Flask Blueprint modularization.

### Dependencies & Constraints

- Requires MongoDB (Atlas or local `27017`) for persistence.
- Optional integrations (`GROQ_API_KEY`, `SMTP_*`, `TWILIO_*` / `SMS_*`) require external credentials in `backend/.env`.
- Single-file backend (`backend/app.py`, 2,568 lines) constrains multi-developer modularity until refactored.

---

## 8. Success Criteria & Implementation Status

| Requirement | Status | Verification Evidence |
|---|---|---|
| FR-01 Dual-Role Auth | Implemented | `backend/app.py` (`/auth/*`), `test/api_test.js` |
| FR-02 Tracking Requests | Implemented | `backend/app.py` (`/tracking-requests*`) |
| FR-03 Enrollment & Consent | Implemented | `frontend/enrollment/`, `frontend/owner/consent-management.html` |
| FR-04 Live Telemetry & `/ws` | Implemented | `backend/app.py`, `frontend/js/live-monitor.js` |
| FR-05 Geofencing & Alerts | Implemented | `backend/app.py` (`/geofence*`, `/alerts`) |
| FR-06 Encrypted Vault | Implemented | `backend/app.py` (`/vault/<module>`) |
| FR-07 Groq AI Proxy | Implemented (Optional Key) | `backend/app.py` (`/proxy/groq`) |
| FR-08 JavaFX Desktop | Implemented | `java-dashboard/src/main/.../AcktelmxDashboard.java` |
| Automated Test Suite & CI/CD | Planned | Not yet implemented |
