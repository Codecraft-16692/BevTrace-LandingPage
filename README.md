# BevTrace – Beverage Logistics & Traceability Platform

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Deploy](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)

## Project Overview

**BevTrace** is a SaaS platform that **digitizes and automates the logistics and traceability of beverage distribution**, from the warehouse to the final delivery point.

Our solution integrates **IoT telemetry** from transport units (temperature, humidity, GPS and connectivity) with an automated **rules engine** that detects anomalies, opens incidents and keeps a complete **batch and pallet traceability history**, all in real time.

BevTrace targets three key roles in the beverage supply chain:
- **Logistics Managers**, who plan dispatches, supervise routes and review operational KPIs.
- **Warehouse Operators**, who register inventory, validate cargo and scan pallets.
- **Platform Administrators**, who approve new accounts, grant or revoke permissions and manage the subscription.

---

## Live Site

| Product | URL |
|---|---|
| Landing page | https://bev-trace-landing-page.vercel.app |
| Web application | https://bev-trace-front-end.vercel.app |

---

## Key Features

- **Inventory Management:** Product catalog, batch intake by code, shrinkage logging and reconciliation with discrepancy detection.
- **Dispatch Management:** Dispatch scheduling, vehicle assignment with capacity validation, pallet validation and controlled departure.
- **Batch & Pallet Traceability:** Route tracking with checkpoints, delivery or rejection confirmation and a full history per batch.
- **IoT Telemetry:** Connectivity dashboard with critical status after 30 minutes without signal, sensor provisioning and readings monitoring.
- **Incident & Alert Management:** Automatic anomaly detection, configurable rules, corrective actions and notifications.
- **KPI Analytics Dashboard:** OTIF, Fill Rate, ERI, inventory rotation and shrinkage, with CSV report export.
- **Role-Based Access:** Separate experiences for Administrator, Logistics Manager and Warehouse Operator.
- **Internationalization (i18n):** Full support for **English (EN)** and **Spanish (ES)** via `data-i18n` attributes and a language switcher.
- **Legal Pages:** Terms of Service and Privacy Policy in `legal/terminos.html` and `legal/privacidad.html`, linked from the footer.

---

## Subscription Plans

| Plan | Monthly price | Best for |
|---|---|---|
| **Essential** | S/ 299 | Small regional distributors looking to digitize basic tracking |
| **Professional** | S/ 699 | Growing mid-size beverage plants that need full visibility |
| **Enterprise** | Custom | Global logistics infrastructure with custom integrations and on-site support |

Annual billing has a 20% discount. Prices are references for the academic project.

---

## Technologies Used

This Landing Page was built with standard web technologies, prioritizing performance, accessibility and internationalization:

- **HTML5 & CSS3** — Page structure and styling with CSS custom properties for consistent branding.
- **Vanilla JavaScript** — Interactivity: language switching, profile slider, plan billing toggle, scroll-reveal animations and sticky header.
- **Inline SVG** — Icons and illustrations.
- **Google Fonts** — Typography.
- **Flexbox / CSS Grid** — Responsive and modular layout.
- **Vercel** — Static hosting.

---

## Running Locally

No installation is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Repository Structure

```
BevTrace-LandingPage/
├── index.html          # landing page
├── legal/
│   ├── terminos.html   # terms of service
│   └── privacidad.html # privacy policy
├── css/styles.css      # styles and design tokens
├── js/
│   ├── i18n.js         # EN / ES dictionary
│   ├── main.js         # navigation, language switcher and page behavior
│   └── legal.js        # behavior of the legal pages
└── assets/             # logos, team photos and media
```

---

## Team — Codecraft

| Name | Code | Role |
|---|---|---|
| Mauricio Sebastian Castillo Yataco | U202113229 | Software Engineer |
| Enrique Augusto Ochoa Prado | U202411222 | Software Engineer |
| Alvar Lucas Córdova | U202324461 | Software Engineer |
| Giuseppe Adrián Villanueva Rodríguez | U20221C554 | Software Engineer |
| Diego Rances Rojas Huaranga | U20241E096 | Software Engineer |


> Software Engineering students at **Universidad Peruana de Ciencias Aplicadas (UPC)**.

---

## Copyright

Copyright © 2026 BevTrace. All rights reserved.
