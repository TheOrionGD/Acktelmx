# Technology Stack — Acktelmx

> **Cross-references:** [README](README.md) · [Architecture](ARCHITECTURE.md) · [Database Schema](DATABASE_SCHEMA.md) · [API Documentation](API_DOCUMENTATION.md)

---

## 1. Backend (`backend/`)

| Technology | Version | Status | Purpose |
| :--- | :--- | :--- | :--- |
| **Python** | `3.11.8` | Active | Runtime (`runtime.txt`, `backend/runtime.txt`) |
| **Flask** | `2.3.3` | Active | HTTP REST API framework |
| **Flask-CORS** | `4.0.0` | Active | Cross-origin resource sharing |
| **Flask-JWT-Extended** | `4.4.4` | Active | JWT access (20m) & refresh (7d) tokens |
| **Flask-Sock** | `0.6.0` | Active | WebSocket endpoint (`/ws`) |
| **Flask-Limiter** | `3.3.1` | Active | Rate limiting (`1000/day`, `200/hour`, `memory://`) |
| **PyMongo** | `4.8.0` | Active | MongoDB client (`acktelmx` database) |
| **Passlib** | `1.7.4` | Active | `pbkdf2_sha256` password hashing |
| **Cryptography** | `41.0.3` | Active | `Fernet` + `PBKDF2HMAC` vault encryption |
| **python-dotenv** | `1.0.0` | Active | `.env` loading |
| **Gunicorn** | `21.2.0` | Active (Prod) | WSGI server (`backend/Procfile`) |
| **Gevent** | `23.9.1` | Active (Prod) | Async worker class for Gunicorn |
| **gevent-websocket** | `0.10.1` | Active (Prod) | WebSocket support under Gevent |
| **Requests** | `2.31.0` | Active | Groq AI proxy & SMS gateway HTTP calls |
| **qrcode** | `7.4.2` | Active | QR code generation for tracking requests |
| **Pillow** | `10.1.0` | Active | PNG image rendering for QR codes |

---

## 2. Frontend (`frontend/`)

| Technology | Version | Status | Purpose |
| :--- | :--- | :--- | :--- |
| **HTML5 / CSS3 / Vanilla JS** | — | Active | Static multi-portal web application |
| **PWA (`manifest.json`, `sw.js`)** | — | Active | Progressive Web App support |
| **OpenAPI (`swagger.yaml`)** | — | Reference | API specification file |
| **Python `ThreadingHTTPServer`** | Stdlib | Active (Dev) | Local static server (`frontend/serve.py`) |
| **Vercel** | v2 | Configured | Static hosting & security headers (`frontend/vercel.json`) |

---

## 3. Desktop Client (`java-dashboard/`)

| Technology | Version | Status | Purpose |
| :--- | :--- | :--- | :--- |
| **Java** | `11` | Active | Desktop client language (`pom.xml`) |
| **JavaFX** | `17.0.2` | Active | `javafx-controls`, `javafx-fxml`, `javafx-web` |
| **Jackson Databind** | `2.15.2` | Active | JSON serialization/deserialization |
| **Maven Shade Plugin** | `3.4.1` | Active | Executable JAR packaging |

---

## 4. Configured vs. Operationally Verified Integrations

- **MongoDB (`MONGODB_URI` / `localhost:27017`):** Verified in `backend/app.py` with automatic local fallback.
- **Groq AI Proxy (`GROQ_API_KEY`):** Configured via `POST /proxy/groq`; requires a valid API key at runtime.
- **SMTP Email (`SMTP_*`) & Twilio/SMS (`TWILIO_*`, `SMS_*`):** Configured in `backend/app.py`; require external credentials at runtime.
