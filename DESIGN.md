# UI/UX Design Documentation — Acktelmx

> **Cross-references:** [README](README.md) · [PRD](PRD.md) · [User Flow](USER_FLOW.md) · [Architecture](ARCHITECTURE.md)

---

## 1. Design Philosophy and Principles

Acktelmx is designed around **clarity, role separation, and consent transparency**:

- **Role-Isolated Portals:** Operators (`frontend/operator/`) and Device Owners (`frontend/owner/`) have distinct navigation, dashboards, and controls to prevent accidental cross-role confusion.
- **Consent-First UX:** Device enrollment (`frontend/enrollment/device-registration.html`) and consent management (`frontend/owner/consent-management.html`) present clear, explicit opt-in and revocation actions.
- **Zero-Build Static Delivery:** All web interfaces use standard HTML5, CSS3, and Vanilla JavaScript (`frontend/css/`, `frontend/js/`) with PWA support (`frontend/manifest.json`, `frontend/sw.js`).

---

## 2. Colour Palette and Typography

### Silver & Gold Identity

Acktelmx uses a dark-slate, silver, and gold visual identity across its documentation diagrams and branding:

| Token | Hex | Usage |
|---|---|---|
| Gold Accent | `#C9A227` / `#D4AF77` | Primary highlights, badges, borders, and active states |
| Silver Accent | `#C0C0C0` / `#E5E4E2` | Secondary text, borders, and neutral indicators |
| Slate Surface | `#414A4C` | Diagram nodes and dark UI surfaces |

### Stylesheets

- `frontend/css/landing.css` — Landing page layout and hero styling.
- `frontend/css/device-registration.css` — Tokenized device enrollment form styling.
- `frontend/css/live-monitor.css` — Real-time map and telemetry panel styling.
- `frontend/css/tracking-request.css` — Tracking request creation and QR display styling.
- `java-dashboard/style.css` — JavaFX desktop client styling.

---

## 3. Navigation and Page Layouts

### Web Portals (`frontend/`)

- **Entry & Auth:** `landing-page.html`, `auth/login.html`, `auth/operator-login.html`, `auth/owner-login.html`.
- **Enrollment:** `enrollment/device-registration.html`, `enrollment/registration-success.html`, `enrollment/registration-expired.html`.
- **Operator Portal (`frontend/operator/`):** `dashboard.html`, `live-monitor.html`, `devices.html`, `geofences.html`, `tracking-requests.html`, `owners.html`, `communications.html`, `ai-assistant.html`, `settings.html`.
- **Owner Portal (`frontend/owner/`):** `dashboard.html`, `live-tracking.html`, `devices.html`, `consent-management.html`, `chat.html`, `ai-assistant.html`, `settings.html`.

### Desktop Client (`java-dashboard/`)

- `AcktelmxDashboard.java` provides a native JavaFX 17 window styled with `java-dashboard/style.css`.

---

## 4. Responsive Design, Interaction Patterns, and Accessibility

- **PWA Support:** `frontend/manifest.json` and `frontend/sw.js` enable installable web app behavior.
- **Real-Time Updates:** `frontend/js/live-monitor.js` and `frontend/js/owner-live-monitor.js` consume `/ws` WebSocket events for live coordinate updates without full-page reloads.
- **Auth Interception:** `frontend/js/auth-interceptor.js` handles JWT attachment and token refresh flows.

---

## 5. Existing Visual Assets & Known UI/UX Limitations

- **Existing Assets:** `image.png` (project banner) and `favicon.png` / `frontend/favicon.png`. No `assets/documentation/screenshots/` directory is currently committed.
- **Known Limitations:**
  - Formal WCAG accessibility audits and automated UI/visual regression tests have not been conducted.
  - Some legacy/alternate pages exist in `frontend/pages/` alongside `frontend/operator/`, `frontend/owner/`, and `frontend/enrollment/`.
