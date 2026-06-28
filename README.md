# MedShield AI

**Predict shortages. Connect supplies. Save lives.**

MedShield AI is an AI-powered Healthcare Resilience Platform that connects patients, pharmacies, and hospitals on one network — using predictive intelligence to prevent medicine shortages before they happen, instead of just reacting once shelves are already empty.

This repo contains a fully clickable **frontend prototype**, built for a hackathon demo.

---

## The problem

During pandemics, disease outbreaks, disasters, and supply chain disruptions:

- People can't find essential medicines.
- Retailers don't know what to stock.
- Hospitals run out of critical resources.
- Panic spreads because there's no trusted, real-time information.
- Patients, pharmacies, and hospitals all operate in disconnected silos.

## The solution

A three-sided platform with AI as the connective layer, not just a search index:

| Side | Who | What they get |
|---|---|---|
| 👤 Customer App | Patients & the public | Medicine search, nearby stock, AI emergency kits, prescription upload, shortage alerts |
| 🏥 Hospital Dashboard | Hospital staff | Live bed/ICU/oxygen/ventilator tracking, AI patient-load forecasts |
| 💊 Pharmacy Dashboard | Pharmacists & retailers | Live inventory, AI restock recommendations, demand trend alerts |

---

## What's in this prototype

| File | Description |
|---|---|
| `MedShieldApp.html` | Standalone app — open directly in any browser, no install needed |
| `MedShieldApp.jsx` | Same app as a React component (for use in a React project or Claude artifact) |

### Screens included

1. **Splash screen** — animated logo and tagline reveal
2. **Login + OTP** — role selection (Customer / Hospital / Pharmacy) → phone entry → 4-digit OTP verification
3. **Customer App**
   - Home feed with live outbreak advisories
   - Medicine search with real-time stock across nearby pharmacies/hospitals
   - AI-suggested doctor-approved alternative brands
   - AI Emergency Kit recommendations (Heatwave / Monsoon / Outbreak presets)
   - Prescription upload with simulated AI verification (readability, expiry, medicine match)
   - Vaccine reminders and shortage alerts feed
4. **Hospital Dashboard**
   - Live counters for beds, ICU, blood units, oxygen cylinders, ventilators
   - AI-predicted patient load for the next 72 hours
   - 7-day admission forecast chart
5. **Pharmacy Dashboard**
   - Inventory list with low-stock flags and one-tap reorder
   - AI Insights feed ("Stock more ORS," "Inhaler demand rising," etc.)
   - Area-wide demand trend tracking

---

## AI features (simulated in this prototype)

These are presented with realistic mock data and logic to demonstrate the product experience. A production build would connect each of these to real models and data feeds.

1. **Disease Trend Prediction** — flags rising demand for fever medicine, cough syrup, masks, and sanitizers before shelves empty out.
2. **Emergency Kit Recommendation** — context-aware kits based on season/event (heatwave, monsoon, pandemic).
3. **Smart Inventory Prediction** — forecasts like "ORS demand +40% in 5 days" for pharmacies.
4. **Medicine Availability Network** — live cross-search across pharmacies and hospitals with last-updated timestamps.
5. **Prescription Verification** — checks readability, expiry, and medicine match before pharmacist approval.
6. **Fake Medicine Prevention** *(future scope)* — QR/barcode authenticity scanning, not yet implemented.

---

## Running it

**Option A — just open it:**
1. Download `MedShieldApp.html`
2. Double-click it, or open it with any browser
3. It loads React and Babel from a CDN, so an internet connection is needed on first load

**Option B — use the React component:**
1. Drop `MedShieldApp.jsx` into any React project (Vite, Next.js, Create React App, etc.)
2. Install dependency: `npm install lucide-react`
3. Import and render the default export

**Demo login:** any role → any 10-digit number → OTP code is always `1234`.

---

## Tech notes

- Pure frontend prototype — no backend, database, or real ML models are wired up.
- All stock levels, forecasts, and AI recommendations are mock data meant to demonstrate the intended user experience.
- State resets on page refresh (no persistence layer in this version).
- Built with React (UMD + Babel standalone in the HTML version) and inline SVG icons — zero external icon dependency in the HTML file.

---

## Roadmap / future expansion

Healthcare is the first vertical. The same resilience-network model — predictive demand, real-time supply visibility, and crisis coordination — extends naturally to:

- Grocery & emergency essentials
- Blood donation matching
- Disaster relief coordination
- Oxygen cylinder availability
- Ambulance dispatch
- NGO and government coordination during large-scale crises

**Near-term build priorities:**
- Real backend with live pharmacy/hospital data sync
- Actual demand-forecasting model trained on regional health + weather + search data
- QR/barcode-based fake medicine verification
- SMS/WhatsApp OTP and alert delivery for low-connectivity areas
- Multi-language support

---

## Team notes

Built as a hackathon prototype. Feedback, bug reports, and feature ideas welcome — this is a working demo, not a finished product.
