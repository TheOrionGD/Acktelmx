<table align="center" width="100%">
<td align="center" style="border: 2px solid #C9A227; padding: 28px; background-color: #414A4C;">
<h1 align="center"><strong>Acktelmx</strong></h1>
<p align="center"><em>A consent-first GPS telemetry, real-time WebSocket monitoring, and multi-portal device tracking platform for operators and device owners.</em>></p>
</tr> 
</table>

---

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-C9A227?style=flat-square" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Status-Active%20Development-C0C0C0?style=flat-square" alt="Status: Active Development" />
  <img src="https://img.shields.io/badge/Built%20With-Python%20%7C%20Flask%20%7C%20JavaFX%20%7C%20MongoDB-D4AF77?style=flat-square" alt="Built With: Python, Flask, JavaFX, MongoDB" />
</p>

<p align="center">
  <strong>Consent-driven GPS tracking with dual-role JWT authentication, Haversine geofencing, Fernet-encrypted operator vaults, and real-time WebSocket telemetry.</strong>
</p>

---

## 1. Project Title and Tagline

### Acktelmx

**Acktelmx** is a consent-first GPS telemetry, real-time WebSocket monitoring, and multi-portal device tracking platform. It enables authorized operators to create tokenized tracking requests, monitor live device coordinates, configure circular geofences, and manage encrypted operational data, while giving device owners explicit control over device enrollment and immediate consent revocation.


| Project information | Details |
|---|---|
| Project name | Acktelmx |
| Project category | Full-Stack Web Application & Desktop Monitoring Client |
| Primary domain | Consent-First GPS Telemetry & Device Tracking |
| Development status | Active Development (Core features implemented; automated test suite & CI/CD pending) |
| Primary language | Python (`3.11.8`), JavaScript (ES6+), Java (`11`) |
| Main framework | Flask (`2.3.3`), JavaFX (`17.0.2`), HTML5/CSS3 PWA |
| Repository | [https://github.com/TheOrionGD/Acktelmx](https://github.com/TheOrionGD/Acktelmx) |
| License | MIT License |

### Project identity

Unlike conventional GPS tracking platforms that treat location collection as silent or operator-only, Acktelmx enforces an explicit, tokenized opt-in workflow before any device telemetry is accepted. Device owners receive a unique tracking request (via link or QR code), register their device, and retain an independent portal to inspect or revoke consent at any time, with every state change recorded in an immutable `consent_audit_logs` collection.

The platform is built for two primary user groupsâ€”**Tracking Operators (`OPERATOR`)** and **Device Owners (`DEVICE_OWNER`)**â€”across three interfaces: a static Progressive Web App (PWA) Operator Portal, a static PWA Owner Portal, and a JavaFX 17 Desktop Dashboard (`AcktelmxDashboard.java`).

### Project objectives

1. Enforce explicit, tokenized device-owner consent before GPS tracking begins, with immediate revocation and audit logging.
2. Provide real-time GPS coordinate ingestion and live WebSocket (`/ws`) broadcasting to web and desktop clients.
3. Support circular Haversine geofencing with automated breach detection and alert generation.
4. Separate `OPERATOR` and `DEVICE_OWNER` capabilities using JWT role claims and dedicated route guards.
5. Protect sensitive operator records using Fernet symmetric encryption (`/vault/<module>`).

---

## 2. Visual Showcase

### Primary application preview

![Primary application preview](image.png)

*Figure 1: Acktelmx project visual asset (`image.png`) included in the repository root.*

### Architecture preview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#414A4C', 'primaryTextColor': '#E5E4E2', 'primaryBorderColor': '#D4AF77', 'lineColor': '#C0C0C0'}}}%%
flowchart TB
    subgraph Clients
        WEB["Web PWA (frontend/)"]
        JAVA["JavaFX Desktop (java-dashboard/)"]
    end
    subgraph Backend["Flask Backend (backend/app.py)"]
        AUTH["JWT Auth & Role Guards"]
        TRACK["Tracking & Consent Engine"]
        GEO["Telemetry & Haversine Geofence"]
        VAULT["Fernet Encrypted Vault"]
        WS["Flask-Sock /ws"]
        PROXY["Groq AI Proxy"]
    end
    subgraph Data["Persistence & External"]
        MONGO[("MongoDB (acktelmx)")]
        GROQ["Groq API"]
        NOTIFY["SMTP / Twilio / SMS"]
    end
    WEB -->|HTTP/JWT & WS| Backend
    JAVA -->|HTTP/JWT & WS| Backend
    Backend --> MONGO
    PROXY --> GROQ
    TRACK --> NOTIFY
```

*Figure 2: Decoupled client-server architecture connecting the Web PWA and JavaFX desktop client to the Flask REST/WebSocket backend, MongoDB, and external services (from `ARCHITECTURE.md`).*

### Visual asset information

- **Main interface:** Multi-portal static web application (`frontend/landing-page.html`, `frontend/operator/`, `frontend/owner/`, `frontend/enrollment/`) plus a JavaFX 17 desktop client (`java-dashboard/`).
- **Navigation:** Role-separated portals for Operators (`/operator/dashboard.html`, `live-monitor.html`, `devices.html`, `geofences.html`, `tracking-requests.html`, `owners.html`, `communications.html`, `ai-assistant.html`, `settings.html`) and Device Owners (`/owner/dashboard.html`, `live-tracking.html`, `devices.html`, `consent-management.html`, `chat.html`, `ai-assistant.html`, `settings.html`).
- **Primary workflow:** Operator creates a tokenized tracking request -> Device Owner enrolls via token/QR -> Live GPS telemetry streams via HTTP POST and `/ws` -> Geofence evaluation & alerts.
- **Design characteristics:** Custom CSS3 styling (`frontend/css/`, `java-dashboard/style.css`) with PWA manifest (`frontend/manifest.json`) and service worker (`frontend/sw.js`).
- **Note on screenshots:** No `assets/documentation/screenshots/` directory exists in the repository; `image.png` and `favicon.png` are the only image assets currently committed.

---

## 3. About the Project

### Project overview

Acktelmx is a full-stack, consent-first GPS telemetry and device tracking platform. It combines a Python/Flask REST and WebSocket backend (`backend/app.py`), a MongoDB document store (`acktelmx` database), a multi-portal static HTML5/CSS3/Vanilla JS Progressive Web App (`frontend/`), and a Java 11 / JavaFX 17.0.2 desktop monitoring client (`java-dashboard/`).

### Problem statement

Conventional GPS tracking systems often lack transparent device-owner consent, verifiable audit trails, or strict role-separated access controls. Operators need real-time visibility into monitored devices and geofence breaches, whereas device owners require explicit opt-in workflows and immediate, verifiable consent revocation.

### Proposed solution

Acktelmx addresses this by requiring every tracked device to be enrolled through a tokenized tracking request (`POST /tracking-requests`), optionally shared via QR code, email, or SMS. Once enrolled, the device owner can inspect their device status (`GET /my-device`), toggle consent (`POST /my-device/consent`), or revoke consent (`POST /consent/revoke`), with every action logged in `consent_audit_logs`. Operators monitor live coordinates over WebSockets (`/ws`), configure circular Haversine geofences (`POST /geofence`), and store sensitive operational records in a Fernet-encrypted vault (`/vault/<module>`).

### Target audience

| Audience | Requirement | Relevant functionality |
|---|---|---|
| Tracking Operators (`OPERATOR`) | Create tracking requests, monitor live locations, manage geofences, and review alerts | Operator Portal (`frontend/operator/`), `/tracking-requests`, `/geofence`, `/alerts`, `/vault/<module>` |
| Device Owners (`DEVICE_OWNER`) | Explicit opt-in enrollment, visibility into own device, and immediate consent revocation | Enrollment Portal (`frontend/enrollment/`), Owner Portal (`frontend/owner/`), `/my-device`, `/consent/revoke` |
| Desktop Operators | Native desktop monitoring connected to the live backend | JavaFX Desktop Client (`java-dashboard/src/main/.../AcktelmxDashboard.java`) |

### Project scope

**Included in the current implementation**

- Dual-role JWT authentication (`OPERATOR` and `DEVICE_OWNER`) with 20-minute access tokens and 7-day refresh tokens.
- Tokenized tracking requests with QR code generation (`qrcode` + `Pillow`), SMTP email dispatch, and Twilio/SMS gateway integration.
- Device enrollment, consent management, and immutable `consent_audit_logs`.
- Real-time GPS coordinate ingestion (`POST /device-location`, `POST /location`) and WebSocket (`/ws`) broadcasting.
- Circular Haversine geofencing (`POST /geofence`, `GET /geofence/<device_id>`) and breach alerts (`GET /alerts`).
- Fernet-encrypted operator vault (`/vault/<module>`) and Groq AI assistant proxy (`POST /proxy/groq`).
- Multi-portal static PWA frontend and JavaFX 17 desktop client.

**Partially implemented**

- Automated testing: Manual/diagnostic scripts exist in `test/` (`api_test.js`, `clear_db.py`, `view_db.py`, `collection .py`), but an automated `pytest` unit/integration suite is not yet implemented.
- Deployment: Render (`backend/Procfile`) and Vercel (`frontend/vercel.json`) configurations are present, but CI/CD workflows are not yet configured.

**Outside the current implementation**

- Multi-worker distributed rate limiting (currently uses in-memory `memory://` storage).
- Modularized Flask Blueprints (backend logic currently resides in `backend/app.py`).

### Current implementation status

All core backend endpoints, MongoDB collections, frontend portals, and the JavaFX desktop client are implemented in the repository. Automated test coverage and CI/CD pipelines remain pending.

---

## 4. Why This Project Matters

### Practical problem

Location tracking without explicit consent and auditability creates privacy risks, regulatory exposure, and trust deficits between fleet/operations teams and device owners.

### Existing challenges

1. **Opaque tracking enrollment:** Many tracking tools lack a clear, tokenized opt-in handshake between operator and device owner.
2. **Missing consent auditability:** Without an immutable log of consent grants and revocations, compliance and accountability are difficult to verify.
3. **Single-role or flat access models:** Mixing operator administration with device-owner controls risks unauthorized data access or unintended telemetry exposure.

### Project approach

Acktelmx separates `OPERATOR` and `DEVICE_OWNER` capabilities at the JWT claim level (`add_claims_to_access_token`) and enforces them with `operator_required()` and `owner_required()` decorators. Telemetry ingestion, geofence evaluation, and WebSocket broadcasting are unified in `backend/app.py`, while sensitive operator modules are encrypted at rest using Fernet (`PBKDF2HMAC` with SHA-256).

### Expected benefits

| Area | Expected benefit | Implementation evidence |
|---|---|---|
| Consent & Compliance | Explicit opt-in and verifiable consent history | `tracking_requests`, `device_registrations`, `consent_audit_logs` in `backend/app.py` |
| Real-Time Visibility | Low-latency coordinate updates across web and desktop | `Flask-Sock` `/ws` endpoint and `frontend/js/live-monitor.js` |
| Data Security | Role-isolated APIs and encrypted operator storage | `operator_required()`, `owner_required()`, and `/vault/<module>` |

### Limitations and practical considerations

- `backend/app.py` is a single 2,568-line file, which increases maintenance overhead until refactored into Flask Blueprints.
- `Flask-Limiter` uses `memory://` storage, so rate limits are not shared across multiple Gunicorn workers.
- `get_vault_cipher()` uses a static salt (`b'acktelmx_security_salt'`), and `JWT_SECRET_KEY` falls back to `'change-this-secret'` if unset in the environment.

---

## 5. Key Features

### Feature 01 â€” Dual-Role JWT Authentication

**Purpose:** Separate operator and device-owner access across all API endpoints.

**Description:** Supports operator registration and login (`/auth/register`, `/auth/login`), device-owner login (`/auth/owner-login`), and token refresh (`/auth/refresh`) using `Flask-JWT-Extended` and `pbkdf2_sha256` password hashing.

**How it works:**

1. Client submits credentials to `/auth/login` or `/auth/owner-login`.
2. Backend verifies the `pbkdf2_sha256` hash against the `users` collection.
3. Backend issues a 20-minute JWT access token (with `role`, `operatorId`, `ownerId`, `deviceId` claims) and a 7-day refresh token.

**Technical implementation:** `Flask-JWT-Extended==4.4.4`, `passlib==1.7.4`, `operator_required()`, `owner_required()`.

**User benefit:** Prevents privilege escalation between device owners and tracking operators.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 02 â€” Tokenized Tracking Requests & Invitations

**Purpose:** Initiate consent-first device tracking via unique tokens.

**Description:** Operators create tracking requests (`POST /tracking-requests`) and share them as links, QR codes (`GET /tracking-requests/<token>/qr`), emails (`POST /tracking-requests/<token>/send-email`), or SMS messages.

**How it works:**

1. Operator submits a tracking request with target details.
2. Backend generates a unique token stored in `tracking_requests`.
3. Operator dispatches the invitation via QR code, SMTP email, or Twilio/SMS gateway.

**Technical implementation:** `qrcode==7.4.2`, `Pillow==10.1.0`, `smtplib`, `requests==2.31.0`.

**User benefit:** Ensures every tracking session begins with an explicit, traceable invitation.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 03 â€” Device Enrollment & Consent Management

**Purpose:** Allow device owners to enroll devices and control tracking consent.

**Description:** Device owners register via token (`POST /device-registrations`), view their device (`GET /my-device`), update consent (`POST /my-device/consent`), or revoke consent (`POST /consent/revoke`).

**How it works:**

1. Device owner opens the enrollment link (`frontend/enrollment/device-registration.html`).
2. Submitting the form creates a record in `device_registrations` and `devices`.
3. Every consent grant or revocation writes an entry to `consent_audit_logs`.

**Technical implementation:** `frontend/enrollment/`, `frontend/owner/consent-management.html`, MongoDB `consent_audit_logs`.

**User benefit:** Gives device owners full transparency and immediate control over their location data.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 04 â€” Live Telemetry & WebSocket Broadcasting

**Purpose:** Stream real-time GPS coordinates to monitoring dashboards.

**Description:** Devices post coordinates to `POST /device-location` or `POST /location`, which are persisted in `locations` and broadcast over `/ws` to connected web and JavaFX clients.

**How it works:**

1. Device sends `lat`, `lng`, and `timestamp` to the ingestion endpoint.
2. Backend validates the device and stores the coordinate in `locations`.
3. Backend broadcasts the update to all active `/ws` WebSocket clients.

**Technical implementation:** `Flask-Sock==0.6.0`, `gevent==23.9.1`, `gevent-websocket==0.10.1`, `frontend/js/live-monitor.js`.

**User benefit:** Provides real-time location visibility without polling overhead.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 05 â€” Circular Haversine Geofencing & Alerts

**Purpose:** Detect when a tracked device exits or breaches a configured geographic boundary.

**Description:** Operators configure circular geofences (`POST /geofence`, `GET /geofence/<device_id>`) defined by center coordinates and radius, and retrieve breach alerts (`GET /alerts`).

**How it works:**

1. Operator defines a geofence (`lat`, `lng`, `radius`) for a device.
2. On each location update, the backend computes Haversine distance from the geofence center.
3. If the distance exceeds `radius`, an alert is recorded in `alerts`.

**Technical implementation:** Haversine distance calculation in `backend/app.py`, MongoDB `geofences` and `alerts` collections.

**User benefit:** Automates boundary monitoring and incident alerting.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 06 â€” Fernet-Encrypted Operator Vault

**Purpose:** Protect sensitive operator operational data at rest.

**Description:** Stores and retrieves encrypted module payloads (`POST /vault/<module>`, `GET /vault/<module>`) across `vault_analytics`, `vault_threats`, `vault_logs`, `vault_files`, `vault_operators`, and `vault_config`.

**How it works:**

1. Operator submits module data to `/vault/<module>`.
2. `get_vault_cipher()` derives a Fernet key using `PBKDF2HMAC` (SHA-256, 100,000 iterations).
3. Encrypted payloads are stored in the corresponding `vault_*` MongoDB collection.

**Technical implementation:** `cryptography==41.0.3` (`Fernet`, `PBKDF2HMAC`).

**User benefit:** Protects sensitive operational records even if raw database documents are inspected.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature 07 â€” Groq AI Assistant Proxy & JavaFX Desktop Client

**Purpose:** Provide AI-assisted operational queries and a native desktop monitoring interface.

**Description:** Authenticated users can send AI queries through `POST /proxy/groq` (forwarded to Groq API), and operators can run the JavaFX 17 desktop client (`AcktelmxDashboard.java`) which reads `backend/.env` and connects to the backend APIs and `/ws`.

**Technical implementation:** `requests==2.31.0` (Groq proxy), Java 11 + JavaFX `17.0.2` + Jackson `2.15.2` (`java-dashboard/`).

**User benefit:** Adds AI query support without exposing `GROQ_API_KEY` to clients, plus a standalone desktop monitoring option.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED`

---

### Feature inventory

| Feature | Module | Status | Verification evidence |
|---|---|---|---|
| Dual-Role JWT Auth | `backend/app.py` | Implemented | `/auth/register`, `/auth/login`, `/auth/owner-login`, `/auth/refresh` |
| Tracking Requests & QR/Email/SMS | `backend/app.py`, `frontend/operator/` | Implemented | `/tracking-requests`, `/tracking-requests/<token>/qr`, `/send-email` |
| Device Enrollment & Consent | `backend/app.py`, `frontend/enrollment/`, `frontend/owner/` | Implemented | `/device-registrations`, `/my-device/consent`, `/consent/revoke` |
| Live Telemetry & WebSockets | `backend/app.py`, `frontend/js/live-monitor.js` | Implemented | `/device-location`, `/location`, `/ws` |
| Haversine Geofencing & Alerts | `backend/app.py`, `frontend/operator/geofences.html` | Implemented | `/geofence`, `/geofence/<device_id>`, `/alerts` |
| Fernet Encrypted Vault | `backend/app.py` | Implemented | `/vault/<module>` |
| Groq AI Assistant Proxy | `backend/app.py`, `frontend/*/ai-assistant.html` | Implemented | `/proxy/groq` |
| JavaFX Desktop Dashboard | `java-dashboard/` | Implemented | `AcktelmxDashboard.java`, `pom.xml` |

---

## 6. How It Works

### System execution overview

When started via `run-system.bat` (or manually), the Flask backend loads environment variables from `backend/.env`, connects to MongoDB (`MONGODB_URI` with automatic fallback to `mongodb://localhost:27017/`), initializes indexes, and starts the HTTP + WebSocket server. The static frontend is served via `frontend/serve.py` (or Vercel in production), and the optional JavaFX desktop client launches via Maven/JAR.

### Primary execution lifecycle

```mermaid
flowchart TD
    A["Application Startup (backend/app.py)"] --> B["Load .env & Connect MongoDB (acktelmx)"]
    B --> C["Create Indexes & Default Operator"]
    C --> D["Client Authenticates (/auth/login or /auth/owner-login)"]
    D --> E["JWT Issued with Role Claims (OPERATOR / DEVICE_OWNER)"]
    E --> F["Operator Creates Tracking Request (/tracking-requests)"]
    F --> G["Owner Enrolls Device (/device-registrations)"]
    G --> H["Device Sends GPS Telemetry (/device-location)"]
    H --> I["Store in locations & Evaluate Haversine Geofence"]
    I --> J["Broadcast via /ws & Trigger Alerts if Breached"]
```

### Request processing

1. **Input:** JSON payloads over HTTP/HTTPS or WebSocket frames on `/ws`, accompanied by `Authorization: Bearer <token>` for protected routes.
2. **Validation:** `Flask-JWT-Extended` validates token signatures and role claims (`operator_required()`, `owner_required()`); `Flask-Limiter` enforces `1000/day` and `200/hour` limits.
3. **Processing:** `backend/app.py` executes business logic (token generation, Haversine distance math, Fernet encryption, or Groq proxy forwarding).
4. **Persistence:** `PyMongo` reads/writes to the `acktelmx` MongoDB database.
5. **Response:** JSON responses with HTTP status codes, PNG binary streams for QR codes, or WebSocket broadcast messages.
6. **Error handling:** Returns structured JSON error responses (`400`, `401`, `403`, `404`, `429`, `500`) and falls back to local MongoDB if `MONGODB_URI` is unreachable.

---

## 7. Technology Stack

### Technology overview

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Language | Python / JS / Java | `3.11.8` / ES6+ / `11` | Backend, Web PWA, and Desktop Client |
| Frontend | HTML5 / CSS3 / Vanilla JS | â€” | Multi-portal PWA (`manifest.json`, `sw.js`) |
| Backend | Flask | `2.3.3` | HTTP REST API framework |
| WebSockets | Flask-Sock + Gevent | `0.6.0` / `23.9.1` | Real-time `/ws` telemetry broadcasting |
| Database | MongoDB (`PyMongo`) | `4.8.0` | Document store (`acktelmx` database) |
| Authentication | Flask-JWT-Extended + Passlib | `4.4.4` / `1.7.4` | Dual-role JWT & `pbkdf2_sha256` hashing |
| Encryption | Cryptography (`Fernet`) | `41.0.3` | Symmetric vault encryption (`/vault/<module>`) |
| Desktop Client | JavaFX + Jackson | `17.0.2` / `2.15.2` | Native desktop monitoring (`java-dashboard/`) |
| Deployment | Gunicorn / Vercel | `21.2.0` / v2 | Production WSGI & static hosting |

### External integrations

| Integration | Purpose | Connection method | Status |
|---|---|---|---|
| MongoDB Atlas / Local | Primary document persistence | `PyMongo` (`MONGODB_URI` / `localhost:27017`) | Active |
| Groq API | AI assistant query proxy | HTTPS REST (`POST /proxy/groq`) | Optional (`GROQ_API_KEY`) |
| SMTP Server | Tracking request email invitations | `smtplib` (TLS port `587`) | Optional (`SMTP_*`) |
| Twilio / SMS Gateway | Tracking request SMS invitations | HTTPS REST (`requests`) | Optional (`TWILIO_*` / `SMS_*`) |

---

## 8. Application Preview

### Interface overview

The web frontend (`frontend/`) is organized into role-specific portals:

- **Landing & Auth:** `frontend/landing-page.html`, `frontend/auth/login.html`, `frontend/auth/operator-login.html`, `frontend/auth/owner-login.html`.
- **Enrollment Portal (`frontend/enrollment/`):** `device-registration.html`, `registration-success.html`, `registration-expired.html`.
- **Operator Portal (`frontend/operator/`):** `dashboard.html`, `live-monitor.html`, `devices.html`, `geofences.html`, `tracking-requests.html`, `owners.html`, `communications.html`, `ai-assistant.html`, `settings.html`.
- **Owner Portal (`frontend/owner/`):** `dashboard.html`, `live-tracking.html`, `devices.html`, `consent-management.html`, `chat.html`, `ai-assistant.html`, `settings.html`.

### Non-visual project preview

Example diagnostic flow from `test/api_test.js`:

```javascript
// 1. Register & login operator
POST /auth/register
POST /auth/login -> returns { access_token, refresh_token }

// 2. Register device & stream telemetry
POST /devices/register (Bearer <token>)
POST /device-location  (lat, lng, timestamp)
```

---

## 9. Getting Started

### Prerequisites

| Requirement | Minimum version | Purpose |
|---|---|---|
| Python | `3.11.8` | Backend Flask server & local frontend server |
| MongoDB | Local or Atlas | `acktelmx` database persistence |
| Java (JDK) | `11` | Optional JavaFX desktop dashboard |
| Maven | `3.x` | Optional building/running `java-dashboard/` |

### Clone the repository

```bash
git clone https://github.com/TheOrionGD/Acktelmx.git
cd Acktelmx
```

### Install dependencies

```bash
pip install -r backend/requirements.txt
```

### Environment configuration

Create `backend/.env` from `.env.example` (or `backend/.env.example`):

```bash
cp .env.example backend/.env
```

Configure the required variables:

```env
MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER_URL/acktelmx?retryWrites=true&w=majority
JWT_SECRET_KEY=replace-with-a-strong-random-secret
OPERATOR_USERNAME=operator@example.com
OPERATOR_PASSWORD=replace-with-strong-password
PORT=8000
SYSTEM_IPV4=localhost
```

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB Atlas or local connection string |
| `JWT_SECRET_KEY` | Yes | Secret key for signing JWT tokens |
| `OPERATOR_USERNAME` | Yes | Default operator username created on first startup |
| `OPERATOR_PASSWORD` | Yes | Default operator password created on first startup |
| `GROQ_API_KEY` | No | Enables `POST /proxy/groq` AI assistant |
| `SMTP_SERVER` / `SMTP_USERNAME` / `SMTP_PASSWORD` | No | Enables email tracking invitations |
| `TWILIO_ACCOUNT_SID` / `SMS_GATEWAY_URL` | No | Enables SMS tracking invitations |

Never commit real credentials or secrets.

### Start the development environment

**Option A â€” Windows Batch Launcher (`run-system.bat`):**

```bat
run-system.bat start
```

This starts the Flask backend (`backend/app.py`), the static frontend server (`frontend/serve.py`), opens `landing-page.html` in the browser, and launches the JavaFX dashboard.

**Option B â€” Manual Startup:**

```bash
# Terminal 1: Backend
cd backend
python app.py

# Terminal 2: Frontend
cd frontend
python serve.py 8000
```

### Run tests

Run the diagnostic script `test/api_test.js` in the browser console while on the dashboard, or inspect MongoDB collections using `test/view_db.py`.

---

## 10. How to Use

### Initial access

1. Open `http://localhost:8000/landing-page.html` in your browser.
2. Choose **Operator Login** (`frontend/auth/operator-login.html`) or **Owner Login** (`frontend/auth/owner-login.html`).

### Main application workflow

1. **Operator** logs in and opens `tracking-requests.html` to create a tokenized tracking request.
2. **Operator** shares the generated link, QR code, email, or SMS with the device owner.
3. **Device Owner** opens the enrollment link (`device-registration.html`), reviews the request, and submits device registration.
4. **Device** streams GPS coordinates to `/device-location`; **Operator** views live updates on `live-monitor.html` or the JavaFX dashboard.
5. **Device Owner** can inspect their device or revoke consent at any time via `consent-management.html`.

### Role-based operations

| Role | Available actions | Restrictions |
|---|---|---|
| `OPERATOR` | Create tracking requests, view live map, configure geofences, read alerts, access `/vault/<module>` | Cannot forge device-owner consent actions |
| `DEVICE_OWNER` | Enroll own device, view own device status, grant/revoke consent | Cannot access operator vault, other owners' devices, or geofence admin |

---

## 11. Project Highlights

### Engineering highlights

- **Consent-First Architecture:** Tracking is gated behind tokenized requests and logged in `consent_audit_logs`.
- **Multi-Client Real-Time Sync:** Both the static Web PWA and the JavaFX 17 desktop client consume the same Flask REST + `/ws` WebSocket backend.
- **Zero-Build Static Frontend:** `frontend/` runs with pure HTML5/CSS3/Vanilla JS and Python's `ThreadingHTTPServer` locally, or Vercel in production.

### Important implementation decisions

| Decision | Reason | Technical impact |
|---|---|---|
| Single-file Flask backend (`backend/app.py`) | Rapid prototyping of all endpoints and WebSocket handlers | 2,568-line file; candidate for Blueprint modularization |
| MongoDB with local fallback | Resilient startup in both cloud (Atlas) and offline dev | Automatic fallback to `localhost:27017` if Atlas is unreachable |
| Fernet + PBKDF2HMAC for `/vault/<module>` | Encrypt sensitive operator data at rest | Requires `JWT_SECRET_KEY` consistency across restarts |

---

## 12. Technical Overview

### Project structure

```text
Acktelmx/
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ app.py                  # Flask REST API, WebSocket (/ws), Geofence & Vault
â”‚   â”œâ”€â”€ requirements.txt        # Python dependencies
â”‚   â”œâ”€â”€ Procfile                # Gunicorn + Gevent production entrypoint
â”‚   â””â”€â”€ runtime.txt             # Python 3.11.8
â”œâ”€â”€ frontend/
â”‚   â”œâ”€â”€ auth/                   # Login pages (operator, owner)
â”‚   â”œâ”€â”€ enrollment/             # Tokenized device registration & status pages
â”‚   â”œâ”€â”€ operator/               # Operator portal pages
â”‚   â”œâ”€â”€ owner/                  # Device owner portal pages
â”‚   â”œâ”€â”€ css/ & js/              # Stylesheets, config, auth interceptor, live monitor
â”‚   â”œâ”€â”€ serve.py                # Local ThreadingHTTPServer
â”‚   â”œâ”€â”€ manifest.json & sw.js   # PWA configuration
â”‚   â””â”€â”€ vercel.json             # Vercel hosting & security headers
â”œâ”€â”€ java-dashboard/
â”‚   â”œâ”€â”€ pom.xml                 # Maven build (Java 11, JavaFX 17.0.2, Jackson)
â”‚   â”œâ”€â”€ style.css               # Desktop UI styling
â”‚   â””â”€â”€ src/main/...            # AcktelmxDashboard.java
â”œâ”€â”€ test/
â”‚   â”œâ”€â”€ api_test.js             # Browser console API diagnostic script
â”‚   â”œâ”€â”€ view_db.py              # MongoDB inspection helper
â”‚   â””â”€â”€ clear_db.py             # MongoDB cleanup helper
â”œâ”€â”€ .env.example                # Environment variable template
â”œâ”€â”€ run-system.bat              # Windows multi-service launcher
â””â”€â”€ README.md
```

### Module responsibilities

| Module | Responsibility | Main implementation |
|---|---|---|
| Backend API & WebSocket | Routing, JWT auth, MongoDB, Haversine geofencing, Fernet vault, `/ws` | `backend/app.py` |
| Web PWA Frontend | Operator, Owner, and Enrollment UIs | `frontend/` |
| Desktop Client | Native JavaFX monitoring dashboard | `java-dashboard/src/main/` |
| Diagnostics & DB Helpers | Manual API diagnostics and DB inspection | `test/` |

---

## 13. Security and Reliability

### Authentication & Authorization

- `Flask-JWT-Extended` issues 20-minute access tokens and 7-day refresh tokens with `role`, `operatorId`, `ownerId`, and `deviceId` claims.
- Passwords are hashed with `passlib.hash.pbkdf2_sha256`.
- `operator_required()` and `owner_required()` decorators enforce role separation.

### Data Protection & Headers

- `/vault/<module>` encrypts payloads using `Fernet` with `PBKDF2HMAC` (SHA-256, 100,000 iterations).
- `frontend/vercel.json` sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, and `Strict-Transport-Security`.

### Known limitations

- `Flask-Limiter` uses `memory://` storage, which does not share rate-limit state across multiple workers.
- `get_vault_cipher()` uses a static salt (`b'acktelmx_security_salt'`).
- `JWT_SECRET_KEY` defaults to `'change-this-secret'` if not set in the environment.

---

## 14. Testing and Deployment

### Testing strategy

Currently, verification relies on manual diagnostic scripts in `test/` (`api_test.js` for end-to-end API checks in the browser console, `view_db.py` for inspecting MongoDB collections). Automated `pytest` suites are not yet implemented.

### Deployment architecture

- **Backend:** Configured for Render/Heroku via `backend/Procfile`:
  ```text
  web: gunicorn --worker-class gevent --workers 1 --bind 0.0.0.0:$PORT app:app
  ```
- **Frontend:** Configured for Vercel static hosting via `frontend/vercel.json`.

---

## 15. Future Improvements

### Planned technical improvements

1. **Modularize `backend/app.py`:** Split the 2,568-line file into domain-specific Flask Blueprints (`auth`, `tracking`, `telemetry`, `geofence`, `vault`).
2. **Distributed Rate Limiting:** Replace `memory://` in `Flask-Limiter` with Redis for multi-worker deployments.
3. **Automated Test Suite & CI/CD:** Add `pytest` unit/integration tests and GitHub Actions workflows.
4. **Vault Key Management:** Replace the static salt in `get_vault_cipher()` with per-record or environment-managed salts.

---

## 16. Skills Demonstrated

### Technical skills

| Skill | Application in this project | Evidence |
|---|---|---|
| Full-Stack Python & JS | Flask REST/WebSocket API + Vanilla JS PWA | `backend/app.py`, `frontend/` |
| Desktop UI Engineering | Java 11 / JavaFX 17.0.2 monitoring client | `java-dashboard/` |
| Security Engineering | Dual-role JWT, `pbkdf2_sha256`, Fernet vault, CORS, rate limiting | `backend/app.py`, `SECURITY.md` |
| Geospatial & Real-Time | Haversine geofencing and `/ws` WebSocket broadcasting | `backend/app.py`, `frontend/js/live-monitor.js` |

---

## 17. Author Profile

### Project author

**TheOrionGD (Godfrey T R)**

Creator and primary maintainer of Acktelmx, responsible for the backend architecture, frontend portals, JavaFX desktop integration, and documentation.

### Profiles

- GitHub: [https://github.com/TheOrionGD](https://github.com/TheOrionGD)
- LinkedIn: [https://www.linkedin.com/in/theoriongd/](https://www.linkedin.com/in/theoriongd/)

### Repository contributors

Repository: Acktelmx
  - TheOrionGD (Admin, Accepted): https://github.com/TheOrionGD
  - prithiviraajj-r (Write, Accepted): https://github.com/prithiviraajj-r
  - aravindank94 (Write, Pending): https://github.com/aravindank94

---

## 18. License and Acknowledgements

### License

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for complete licensing terms.

### Third-party acknowledgements

| Resource | Purpose | Attribution or license |
|---|---|---|
| Flask & Extensions | REST API, JWT, CORS, Sock, Limiter | BSD-3-Clause / MIT |
| PyMongo | MongoDB driver | Apache-2.0 |
| Cryptography | Fernet symmetric encryption | Apache-2.0 / BSD |
| JavaFX & Jackson | Desktop client UI and JSON | GPLv2+CE / Apache-2.0 |

### Final note

Acktelmx is an actively developed, consent-first GPS telemetry platform with working backend, web PWA, and JavaFX desktop implementations, ready for local deployment and further modularization.

---

<p align="center">
  <sub>Powered by Python, Flask, MongoDB, JavaFX & Vanilla JS Â· Developed and maintained by <a href="https://github.com/TheOrionGD">TheOrionGD</a></sub>
</p>

<p align="center">
  <sub>Part of TheOrionGD Product Line Â· Acktelmx</sub>
