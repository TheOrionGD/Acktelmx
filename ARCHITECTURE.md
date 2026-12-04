# System Architecture — Acktelmx

> **Cross-references:** [README](README.md) · [Tech Stack](TECH_STACK.md) · [Database Schema](DATABASE_SCHEMA.md) · [API Documentation](API_DOCUMENTATION.md) · [Security Policy](SECURITY.md)

---

## 1. Architecture Style

Acktelmx follows a **decoupled client-server architecture** with a Python/Flask REST + WebSocket backend (`backend/app.py`), a MongoDB document store (`acktelmx`), a static HTML5/CSS3/Vanilla JS PWA frontend (`frontend/`), and a JavaFX 17 desktop client (`java-dashboard/`).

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

---

## 2. Component Responsibilities

- **`backend/app.py`**: Single-file Flask application (2,568 lines) handling routing, JWT claims, MongoDB connections, Haversine geofence math, Fernet vault encryption, and `/ws` WebSocket broadcasting.
- **`frontend/`**: Static multi-portal web application served by `frontend/serve.py` locally or Vercel in production (`frontend/vercel.json`).
- **`java-dashboard/`**: Java 11 / JavaFX 17.0.2 desktop client (`AcktelmxDashboard.java`) that reads `backend/.env` and connects to the backend APIs and `/ws` WebSocket.

---

## 3. Request-Response & Data Flow

1. Clients authenticate via `/auth/login` or `/auth/owner-login` and receive a 20-minute JWT access token + 7-day refresh token.
2. Protected endpoints validate the JWT and enforce `operator_required()` or `owner_required()`.
3. GPS coordinates posted to `/device-location` or `/location` are stored in `locations`, evaluated against `geofences` using Haversine distance, and broadcast to `/ws` subscribers.
4. Sensitive operator records sent to `/vault/<module>` are encrypted with `Fernet` (`PBKDF2HMAC`, SHA-256, 100,000 iterations) before storage.

---

## 4. Security Boundaries & Deployment

- **JWT Claims:** `add_claims_to_access_token` injects `role` (`OPERATOR` or `DEVICE_OWNER`), `operatorId`, `ownerId`, and `deviceId`.
- **Rate Limiting:** `Flask-Limiter` enforces `1000 per day` and `200 per hour` globally (`memory://`, exempting `OPTIONS`).
- **CORS:** Restricted to `FRONTEND_URL`, `DEV_FRONTEND_URL`, `http://localhost:8000`, and `http://127.0.0.1:8000`.
- **Deployment:** Backend runs via Gunicorn + Gevent (`backend/Procfile`); Frontend deploys as static assets on Vercel (`frontend/vercel.json`).

---

## 5. Known Architectural Limitations

- `backend/app.py` is a 2,568-line monolith and should be split into Flask Blueprints.
- `Flask-Limiter` uses `memory://` storage, which does not share state across multiple Gunicorn workers.
