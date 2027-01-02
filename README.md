<p align="center">
  <img src="./screenshots/app-icon.png" alt="BillCraft Pro Logo" width="84" height="84" />
</p>

<h1 align="center">BillCraft Pro</h1>

<p align="center">
  <strong>Mobile-first, 100% offline-first GST Billing, Invoice, Quotation &amp; Payment Receipt PWA</strong><br/>
  Zero backend · Zero paid API costs · Single-file white-label branding · Built for Indian SMBs, Agencies &amp; SaaS Buyers
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=0F172A" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Offline--First-PWA-10B981?style=for-the-badge&logo=pwa&logoColor=white" alt="Offline-First PWA" />
  <a href="#white-label-licensing--buyout"><img src="https://img.shields.io/badge/License-Commercial_Inquiry-6366F1?style=for-the-badge" alt="Commercial License Inquiry" /></a>
</p>

<p align="center">
  <a href="https://lateshko143.github.io/billcraft-pro/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80_Launch_Live_Interactive_Demo-4F46E5?style=for-the-badge" alt="Launch Live Interactive Demo" />
  </a>
</p>

<p align="center">
  <a href="#key-features">Key Features</a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#target-users">Target Users</a> &nbsp;·&nbsp;
  <a href="#white-label-licensing--buyout">Licensing</a> &nbsp;·&nbsp;
  <a href="./LAUNCH.md">Launch Kit</a>
</p>

<p align="center">
  <img src="./social-preview.png" alt="BillCraft Pro — Offline-First GST Billing, Invoice & UPI QR PWA Banner" width="100%" />
</p>

---

> **Showcase Notice:** This repository is a **public product showcase** containing documentation, launch assets, screenshots, and the live demo link. Commercial source code is licensed separately and is **not** exposed here (see [White-Label Licensing & Buyout](#white-label-licensing--buyout)).

## Try the Live App

**[Open BillCraft Pro Live App →](https://lateshko143.github.io/billcraft-pro/)**

Set up your business profile, GSTIN, logo, and UPI ID locally in seconds—then create GST Tax Invoices (`CGST + SGST` intra-state or `IGST` inter-state), Quotations, and Payment Receipts completely offline in your browser.

---

## Key Features

| Category | Capabilities |
| --- | --- |
| **White-Label Branding & Theme** | Single-file branding config (`brand.ts`), local company logo upload, GSTIN validation, Bank/UPI QR code (`qrcode`), persistent **Light / Dark / System** mode |
| **Invoice, Quotation & Receipt Engine** | Auto-incrementing numbering (`INV-2026-001`, `QTN-2026-001`, `RCP-2026-001`), automatic **CGST/SGST vs IGST** switch (`0%, 5%, 12%, 18%, 28%`), round-off, HSN/SAC codes, grand total in **Indian numbering words**, 1-click Quotation → Tax Invoice conversion |
| **PDF Export, Thermal & WhatsApp** | 3 selectable **A4 PDF** templates (**Modern**, **Classic**, **Minimal**) via `jsPDF`, dedicated **`80mm` thermal printer** receipt layout, 1-click **WhatsApp share** with pre-formatted summary |
| **Dashboard, CRM & Accounting** | Real-time KPIs (Total Sales, Pending, Paid, Total GST), **6-month chart**, Customers &amp; Catalog directories, `Paid` / `Pending` / `Overdue` status tracking, **CA-ready CSV export** |
| **Plans & Auto-Activation Ready** | Regional **Plans &amp; License** screen (`INR ₹` / `USD $`) with checkout &amp; webhook verification hooks for **Razorpay / Paytm / UPI** and **Stripe / LemonSqueezy / PayPal** (zero secrets in frontend) |
| **100% Offline-First Storage** | Client-side **IndexedDB** with automatic `localStorage` fallback, full **JSON backup &amp; restore**, Workbox service worker precaching — **zero backend, zero paid API costs** |

---

## Screenshots

### Dashboard (Light & Dark Modes)
| Light Mode | Dark Mode |
| --- | --- |
| ![BillCraft Pro Dashboard Light Mode](./screenshots/dashboard-light.png) | ![BillCraft Pro Dashboard Dark Mode](./screenshots/dashboard-dark.png) |

### Invoices Register & Filters
![BillCraft Pro Invoices & Quotations Register](./screenshots/invoices-register.png)

### A4 GST Tax Invoice (UPI QR) & 80mm Thermal Receipt
| A4 PDF Preview (Modern Template) | 80mm Thermal Receipt |
| --- | --- |
| ![A4 GST Invoice with UPI QR](./screenshots/a4-invoice-upi-qr.png) | ![80mm Thermal Receipt Layout](./screenshots/thermal-80mm-receipt.png) |

### Mobile-First PWA Experience
<p align="center">
  <img src="./screenshots/mobile-dark.png" alt="BillCraft Pro Mobile Dark Mode Dashboard" width="280" />
</p>

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS v4
- **Offline Persistence:** IndexedDB (`idb`) with automatic `localStorage` fallback + JSON backup &amp; restore
- **PDF, QR & Charts:** `jsPDF`, `jspdf-autotable`, `qrcode`, `recharts`, `lucide-react`
- **PWA & Hosting:** `vite-plugin-pwa` (Web App Manifest + Workbox offline precaching) — deploys free on GitHub Pages, Vercel, Netlify, or Cloudflare Pages

---

## Target Users

- **Indian SMBs &amp; Retail Shops** needing fast GST invoicing and `80mm` thermal counter receipts
- **Freelancers &amp; Consultants** managing quotations, receipts, UPI QR payments, and WhatsApp sharing
- **Clinics, Diagnostic Labs &amp; Pharmacies** wanting private, offline-first local billing
- **Web Agencies &amp; B2B Software Buyers** seeking a turnkey, rebrandable React 19 source-code package for clients

---

## White-Label Licensing & Buyout

Available as a clean, typed, ready-to-deploy **React 19 + TypeScript + Vite 6** source-code package (includes `brand.ts` white-label config, all 3 A4 PDF templates, `80mm` thermal layout, PWA setup, regional payment/license hooks with `.env.example`, and full setup docs):

- **Non-Exclusive White-Label License:** **`$499` / `₹42,000`** *(negotiable)*
- **Full Exclusive Buyout:** **`$1,200` / `₹1,00,000`** *(negotiable)*

**Contact:** **Latesh Kohad** — [lateshkohad143@gmail.com](mailto:lateshkohad143@gmail.com) | GitHub: [@Lateshko143](https://github.com/Lateshko143)

---

> *Disclaimer: Showcase screenshots display fictional illustrative business data (`Apex Tech Solutions`). Buyers should verify GST compliance and invoice formats with a qualified Chartered Accountant (CA) before production filing.*
