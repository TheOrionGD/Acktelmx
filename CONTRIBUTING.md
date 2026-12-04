# Contributing Guidelines — Acktelmx

> **Cross-references:** [README](README.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Task Tracking](TASK.md) · [Security Policy](SECURITY.md)

---

## 1. Prerequisites

- Python `3.11.8`
- MongoDB (Atlas or local `localhost:27017`)
- Java `11` and Maven `3.x` (if modifying `java-dashboard/`)

---

## 2. Development Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/TheOrionGD/Acktelmx.git
   cd Acktelmx
   ```
2. Install Python dependencies:
   ```bash
   pip install -r backend/requirements.txt
   ```
3. Copy `.env.example` to `backend/.env` and configure `MONGODB_URI`, `JWT_SECRET_KEY`, `OPERATOR_USERNAME`, and `OPERATOR_PASSWORD`.
4. Start the system using `run-system.bat start` (Windows) or manually run `python backend/app.py` and `python frontend/serve.py 8000`.

---

## 3. Workflow & Standards

- **Branching:** Create feature or fix branches from `main` (e.g., `feature/blueprint-refactor`, `fix/geofence-alert`).
- **Commits:** Use clear, descriptive commit messages summarizing the change.
- **Pull Requests:** Ensure changes do not break existing API contracts in [API Documentation](API_DOCUMENTATION.md) or [Database Schema](DATABASE_SCHEMA.md). Never commit `.env` files or real credentials.
- **Testing:** Verify API changes using `test/api_test.js` and `test/view_db.py` before opening a pull request.
