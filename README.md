# Hawky for Breltz — Promise-to-Product Fit Prototype

A high-fidelity, fully interactive front-end prototype designed for **Breltz Bags** (Bengaluru D2C backpack brand, ~₹38 Cr revenue) to address their contribution margin compression from 22% down to 9% caused by return mismatches.

Built according to the **Hawky.ai PM/FDE Product Requirements Document (PRD)** and stitch screens.

---

## 🚀 Live Demo & How to Open

The project is completely self-contained with no backend, database, or external build step required.

- **Unified Single-Page App (SPA)**: Open [`index.html`](file:///c:/Users/LENOVO/Desktop/bretzassignment/index.html) in any modern browser.
  - Features instantaneous switching across all 4 screens without page reloads.
  - Complete Light / Dark mode toggle (following PRD Table 10 design tokens).
  - Responsive layout (converts left sidebar to a horizontal tab strip below 760px).
- **Subfolder Direct Links**:
  - Screen 1: [`profit-after-returns/ProfitAfterReturns.html`](file:///c:/Users/LENOVO/Desktop/bretzassignment/profit-after-returns/ProfitAfterReturns.html)
  - Screen 2: [`promise-check/PromiseCheck.html`](file:///c:/Users/LENOVO/Desktop/bretzassignment/promise-check/PromiseCheck.html)
  - Screen 3: [`product-page/ProductPage.html`](file:///c:/Users/LENOVO/Desktop/bretzassignment/product-page/ProductPage.html)
  - Screen 4: [`return-flow/ReturnFlow.html`](file:///c:/Users/LENOVO/Desktop/bretzassignment/return-flow/ReturnFlow.html)

---

## 📱 The 4 Screens & Stakeholder Value

### Screen 1: Profit After Returns (Aditya Menon, CEO & Sneha Kulkarni, Head of Growth)
- **Problem**: Meta credits ad ROAS at checkout and never hears about the return (which happens 8-10 days later). The highest Meta-ROAS ads scale the hardest but produce 40-42% return rates.
- **Interactive Feature**: Segmented control between **Meta ROAS (today)** and **Kept-sale ROAS**.
  - Default state ranks by Meta ROAS with dashes for return metrics.
  - Clicking **Kept-sale ROAS** recalculates `Kept ROAS = Meta ROAS × (1 - Return Rate)` dynamically, flips the ranking, and marks position shifts with green ▲ and red ▼ arrows.
  - Studio Static jumps from #4 to #1 (▲ +3, 2.99x Kept ROAS, 12% returns).
  - Riya UGC and Agency Carousel drop down (▼ -1, high return penalty).
- **KPI Metrics**: 9% current margin, 3.2x Meta ROAS, 21-22% website returns, 75-80% Grade A returns.
- **Margin Bridge**: Shows pilot targets from 9% to 18% contribution margin.

### Screen 2: Promise Check (Sneha Kulkarni & Performance Creative Agency)
- **Problem**: Creative copy is approved ad-hoc over WhatsApp with no engineering or product specification validation.
- **Interactive Feature**: Live ad copy validator against Commuter 28L (V2) spec:
  - Detects laptop dimension claims (e.g. `16-inch` vs `15.6″` spec) with amber warning and suggested copy line.
  - Flags old `30L` capacity copy.
  - Approves valid copy with green chip (`aria-live="polite"`).
- **Asset Status Board**: 5 tracked channels. Clicking "Assign fix" or "Send for review" updates status to an amber `In progress` chip (never green until verified).

### Screen 3: Product Page Fit & Daylight Color (Pre-Purchase Customer Experience)
- **Problem**: The website shows dimensions as hidden text in a Specifications tab, leading to fit and color surprises.
- **Interactive Feature 1**: **"Will my laptop fit?"** widget:
  - Segmented control across 13.3″, 14″, 15.6″ (default), 16″, and 17″.
  - Dynamic scale rectangle visualizer showing laptop width vs padded sleeve compartment.
  - Real-time verdict (Green "Fits", Amber "Fits tight: zip strains", Red "Does not fit").
- **Interactive Feature 2**: **"Colour in daylight"** comparator:
  - Toggles between Sage Green and Dusty Rose.
  - Side-by-side color swatches comparing studio catalog rendering vs real outdoor daylight.

### Screen 4: Return Flow (Pooja Iyer, CX Lead & Farhan Qureshi, Head of Ops)
- **Problem**: Returns currently ask no structured questions or treat all returns uniformly, costing ₹140-180 in reverse shipping and QC.
- **Interactive Dual-Phone Flow**:
  - Customer chooses from 8 structured reasons.
  - **Laptop fit**, **Smaller than expected**, and **Color discrepancy** trigger smart save offers (showing compartment orientation, person scale, or free color swap).
  - Equal weighting: Customer can accept save offer or continue with return without friction.
  - Right card updates live: logs SKU, reason, outcome (`saved, no pickup`, `exchanged`, `returned`), ad attribution, and customer type (including bracketing flag).

---

## 🎨 Design System & Tokens

Conforms to the PRD specification:

| Token | Light Value | Dark Value | Purpose |
|---|---|---|---|
| Background | `#F6F7F8` | `#0E1419` | Page background |
| Surface Container | `#FFFFFF` | `#16202A` | Card backgrounds |
| On Surface | `#14202B` | `#E8EEF3` | Primary text |
| On Surface Variant | `#5D6B78` | `#93A3B1` | Secondary / muted text |
| Outline | `#E2E6EA` | `#263340` | Borders & dividers |
| Outline Strong | `#CBD2D9` | `#364554` | Input & active borders |
| Primary (Accent) | `#0F5C6E` | `#5FC3D6` | Brand teal |
| Primary Container | `#D9EEF2` | `#16323B` | Accent tint / chip fill |
| Success (OK) | `#1D7A4D` | `#59D19A` | Positive signals & saves |
| Error (Bad) | `#B3261E` | `#FF8B82` | Critical alerts & returns |
| Warning (Warn) | `#A06A00` | `#E8B04A` | Mismatch & in-progress |
