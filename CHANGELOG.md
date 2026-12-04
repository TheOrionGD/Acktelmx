# Changelog — Acktelmx

> **Cross-references:** [README](README.md) · [Task Tracking](TASK.md)

All notable changes to this project are documented in this file based on the repository's Git history.

---

## [1.0.0] — Current Repository State

### Added
- **Backend (`backend/app.py`):** Flask REST API, `Flask-Sock` (`/ws`) WebSocket broadcasting, dual-role JWT authentication (`OPERATOR`, `DEVICE_OWNER`), tokenized tracking requests with QR/SMTP/SMS dispatch, Haversine geofencing & alerts, Fernet-encrypted `/vault/<module>`, and Groq AI proxy (`/proxy/groq`).
- **Frontend (`frontend/`):** Multi-portal static PWA (`operator/`, `owner/`, `enrollment/`, `auth/`) with `manifest.json`, `sw.js`, and `vercel.json` security headers.
- **Desktop Client (`java-dashboard/`):** Java 11 / JavaFX 17.0.2 desktop monitoring client (`AcktelmxDashboard.java`).
- **Documentation & Tooling:** Full documentation suite (`README.md`, `PRD.md`, `DESIGN.md`, `TECH_STACK.md`, `TASK.md`, `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `API_DOCUMENTATION.md`, `USER_FLOW.md`, `ACCEPTANCE_CRITERIA.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`) and `run-system.bat`.

### Changed
- Renamed project and codebase from AegisTrack-PLATFORM to **Acktelmx** (commit `aa36c8b`).
