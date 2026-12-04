# Security Policy — Acktelmx

> **Cross-references:** [README](README.md) · [Architecture](ARCHITECTURE.md) · [API Documentation](API_DOCUMENTATION.md)

---

## 1. Security Architecture

- **Authentication:** `Flask-JWT-Extended` with 20-minute access tokens, 7-day refresh tokens, and role claims (`OPERATOR`, `DEVICE_OWNER`).
- **Password Hashing:** `passlib.hash.pbkdf2_sha256`.
- **Vault Encryption:** `Fernet` symmetric encryption with `PBKDF2HMAC` (SHA-256, 100,000 iterations) for `/vault/<module>`.
- **Rate Limiting:** `Flask-Limiter` (`1000 per day`, `200 per hour`).
- **HTTP Headers:** [`frontend/vercel.json`](frontend/vercel.json) configures `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, and `Strict-Transport-Security`.

---

## 2. Secret Management

- Never commit `backend/.env` or real credentials.
- Use `.env.example` as the template for local and production environment variables.

---

## 3. Known Security Limitations

- `Flask-Limiter` uses in-memory storage (`memory://`), which does not share state across multiple workers.
- `get_vault_cipher()` in `backend/app.py` uses a static salt (`b'acktelmx_security_salt'`).
- `JWT_SECRET_KEY` defaults to `'change-this-secret'` if not set in the environment.

---

## 4. Reporting a Vulnerability

No dedicated private security email is established in this repository. Please report security issues responsibly through the GitHub repository's security advisory or issue tracker without publicly disclosing exploit details.
