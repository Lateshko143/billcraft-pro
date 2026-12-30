<p align="center">
  <img src="./screenshots/app-icon.png" alt="BillCraft Pro Logo" width="88" height="88" />
</p>

<h1 align="center">BillCraft Pro</h1>

<p align="center">
  <strong>White-Label, Offline-First GST Billing, Invoice, Quotation &amp; 80mm Thermal Receipt PWA</strong><br/>
  Zero backend · Zero monthly API fees · 100% client-side privacy · Built for Indian SMBs, Agencies &amp; SaaS Resellers
</p>

<p align="center">
  <a href="https://lateshko143.github.io/billcraft-pro/" target="_blank" rel="noopener noreferrer"><strong>🚀 Launch Live Interactive Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a>
  &nbsp;·&nbsp;
  <a href="#commercial-licensing">Commercial License</a>
</p>

---

> **Note:** This repository is a **public product showcase** containing overview documentation, screenshots, and the live demo link. The full TypeScript source code package is licensed separately under a commercial white-label license (see [Commercial Licensing](#commercial-licensing)).

## Try the Live Demo

**[Open BillCraft Pro Live Demo →](https://lateshko143.github.io/billcraft-pro/)**

Click **"Load Sample Data"** on the Dashboard to instantly populate realistic Indian GST invoices (intra-state `CGST + SGST` &amp; inter-state `IGST`), quotations, payment receipts, saved customers, catalog items, and a 6-month revenue chart.

---

## Why Agencies & Businesses Buy BillCraft Pro

- **Zero Infrastructure Cost:** Runs 100% in the browser using IndexedDB (+ `localStorage` fallback). Host free forever on Vercel, Netlify, Cloudflare Pages, or GitHub Pages.
- **Instant White-Label Rebranding:** Swap app name, prefixes, default terms, colors, icons, and demo assets from a single centralized config file.
- **Complete Data Privacy:** Customer lists, GSTINs, bank details, and invoice history stay strictly on the user's device with one-click JSON backup &amp; restore.
- **Installable Offline-First PWA:** Works on Android, iOS, Windows, and macOS as a standalone app—even without internet connectivity.
- **Built for Real Indian GST Workflows:** Accurate slab-wise tax math, HSN/SAC codes, Indian numbering system words, scannable offline UPI QR codes, 80mm thermal receipts, and CA-ready CSV exports.

---

## Features

| Category | Capabilities |
| --- | --- |
| **Document Builder** | Tax Invoices, Quotations/Estimates, Payment Receipts · Auto-incrementing series (`INV`, `QTN`, `RCP`) · 1-click **Convert Quotation → Tax Invoice** |
| **GST Engine** | Dynamic line items with HSN/SAC, Qty, Unit, Rate, Discount % · Automatic **CGST + SGST** (intra-state) vs **IGST** (inter-state) for `0%, 5%, 12%, 18%, 28%` · Slab-wise summary · Round-off · **Amount in Indian Words** |
| **PDF & Thermal Print** | Downloadable **A4 PDFs** in 3 templates (**Modern**, **Classic**, **Minimal**) · Dedicated **80mm Thermal Printer** receipt layout |
| **UPI QR & Sharing** | Offline-generated scannable **UPI QR codes** embedded on A4 PDFs &amp; thermal slips · 1-click **WhatsApp Share** pre-formatted summary (`+91` auto-prefix) |
| **Dashboard & CRM** | KPI summary (Total Sales, Pending, Paid, Total GST) · 6-month Billed vs Collected chart · Customers directory with GSTIN validation · Products &amp; Services catalog |
| **Accounting & Safety** | Mark `Paid`, `Pending`, or `Overdue` · Excel-friendly **CA CSV export** (UTF-8 BOM) · Full **JSON Backup &amp; Restore** |
| **UI / UX** | Mobile-first responsive design · Persistent **Light / Dark / System** theme toggle · Accessible native dialogs &amp; live form validation |

---

## Screenshots

### Dashboard (Light & Dark Modes)
| Light Mode | Dark Mode |
| --- | --- |
| ![Dashboard Light Mode](./screenshots/dashboard-light.png) | ![Dashboard Dark Mode](./screenshots/dashboard-dark.png) |

### Invoices Register & Filters
![Invoices & Quotations Register](./screenshots/invoices-register.png)

### A4 GST Tax Invoice (UPI QR & Slab Summary) & 80mm Thermal Receipt
| A4 PDF Preview (Modern Template) | 80mm Thermal Receipt |
| --- | --- |
| ![A4 GST Invoice with UPI QR](./screenshots/a4-invoice-upi-qr.png) | ![80mm Thermal Receipt Layout](./screenshots/thermal-80mm-receipt.png) |

### Mobile-First PWA Experience
<p align="center">
  <img src="./screenshots/mobile-dark.png" alt="Mobile Dark Mode Dashboard" width="280" />
</p>

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS v4
- **Offline Storage:** IndexedDB (`idb`) with automatic `localStorage` fallback
- **PDF & QR Generation:** `jsPDF`, `jspdf-autotable`, `qrcode` (100% client-side, zero external APIs)
- **Charts & UI Icons:** `recharts`, `lucide-react`
- **PWA:** `vite-plugin-pwa` (Web App Manifest + Workbox offline precaching)

---

## Ideal For

- Retail shops, hardware stores, electronics dealers &amp; supermarkets (80mm thermal receipts)
- Clinics, diagnostic labs &amp; pharmacies
- Freelancers, consultants &amp; digital creators
- Web agencies delivering turnkey branded billing apps to SMB clients

---

## What's Included in the Full Source Code Package

- Complete, clean, well-typed **React 19 + TypeScript + Vite 6** source code
- Single-file white-label branding configuration &amp; customizable Tailwind v4 theme tokens
- All 3 A4 PDF templates (`Modern`, `Classic`, `Minimal`) + 80mm thermal print stylesheet
- Offline-first PWA setup (manifest, service worker, Workbox precaching, app icons)
- 1-click realistic demo dataset for buyer onboarding
- Full setup, customization &amp; static hosting deployment documentation (`README.md`)

---

## Commercial Licensing

BillCraft Pro is available for **Single-Business** and **Agency / Multi-Client White-Label** licensing.

Interested in purchasing the full source code package or requesting custom branding/features? Reach out via **GitHub Profile ([@Lateshko143](https://github.com/Lateshko143))** or open an inquiry issue in this repository.

> *Disclaimer: Demo screens display sample fictional business data (`Apex Tech Solutions`). Buyers are responsible for verifying GST compliance and invoice formats with a qualified Chartered Accountant (CA) prior to production filing.*
