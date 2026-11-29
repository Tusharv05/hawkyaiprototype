# Hawky for Breltz — Promise-to-Product Fit Prototype

A high-fidelity, fully interactive front-end prototype designed for **Breltz Bags** (Bengaluru D2C backpack brand, ~₹38 Cr revenue) to address their contribution margin compression from 22% down to 9% caused by return mismatches.

Built for Hawky.ai client demonstrations and user journey walkthroughs.

---

## 🚀 Live Demo & How to Open

The project is completely self-contained with no backend, database, or external build step required.

- **Unified Single-Page App (SPA)**: Open [`index.html`](index.html) in any modern browser.
  - Features instantaneous switching across all 5 screens without page reloads.
  - Complete Light / Dark mode toggle.
  - Responsive layout (converts left sidebar to a horizontal tab strip on mobile devices).
- **Subfolder Direct Links**:
  - Screen 1: [`profit-after-returns/ProfitAfterReturns.html`](profit-after-returns/ProfitAfterReturns.html)
  - Screen 2: [`promise-check/PromiseCheck.html`](promise-check/PromiseCheck.html)
  - Screen 3: [`product-page/ProductPage.html`](product-page/ProductPage.html)
  - Screen 4: [`return-flow/ReturnFlow.html`](return-flow/ReturnFlow.html)

---

## 📱 The 5 Screens & Stakeholder Value

### Screen 1: Profit After Returns (Aditya Menon, CEO & Sneha Kulkarni, Head of Growth)
- **Problem**: Meta credits ad ROAS at checkout and never hears about the return (which happens 8-10 days later). The highest Meta-ROAS ads scale the hardest but produce 40-42% return rates.
- **Interactive Feature**: Segmented control between **Meta ROAS (today)** and **Kept-sale ROAS**.
  - Default state ranks by Meta ROAS with dashes for return metrics.
  - Clicking **Kept-sale ROAS** recalculates `Kept ROAS = Meta ROAS × (1 - Return Rate)` dynamically and re-ranks the table by actual retained profit.
  - Studio Static moves to #1 (2.99x Kept ROAS, 12% returns).
  - Riya UGC and Agency Carousel drop down due to high return penalty.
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

### Screen 5: Data Join & Pilot (Build Plan · Meera & Sneha)
- **Problem**: Disconnected systems across Meta ads, Shopify, Excel returns sheets, and Freshdesk customer support tickets make end-to-end attribution impossible today.
- **Interactive Feature**:
  - Architecture pipeline mapping ad IDs to Shopify orders and return records.
  - Gaps & fixes implementation matrix.
  - Live pilot milestone timeline (Weeks 1 through 12-13 matured return read).
