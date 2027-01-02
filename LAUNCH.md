# BillCraft Pro — Social Preview & Launch Kit

Ready-to-copy launch copy for **BillCraft Pro** (`https://lateshko143.github.io/billcraft-pro/`).  
All messaging reflects the showcase-only repository (`https://github.com/Lateshko143/billcraft-pro`) and commercial licensing options.

---

## 1. Product Hunt

- **Product Name:** `BillCraft Pro`
- **Tagline (58 chars — ≤ 60 limit):** `Offline-first GST billing, invoice & UPI QR PWA (zero API)`
- **Category / Topics:** `Fintech`, `Small Business`, `Productivity`, `SaaS`, `Web App`
- **Website Link:** `https://lateshko143.github.io/billcraft-pro/`
- **GitHub / Showcase Link:** `https://github.com/Lateshko143/billcraft-pro`

### Short Description
> Mobile-first, 100% offline GST Billing, Invoice, Quotation & Payment Receipt PWA built with React 19, TypeScript, Vite 6, Tailwind CSS v4 & IndexedDB. Zero backend, zero monthly fees—complete with automatic CGST/SGST vs IGST math, 3 A4 PDF templates, 80mm thermal receipts, scannable offline UPI QR codes, and 1-click WhatsApp share.

### Maker First Comment
> Hey Product Hunt! 👋
>
> I'm **Latesh**, and I built **BillCraft Pro** to solve a practical problem for small shops, clinics, freelancers, and web agencies in India: most GST billing apps lock simple invoicing behind monthly subscriptions, slow cloud backends, or patchy internet connections.
>
> **What makes BillCraft Pro different:**
> - **100% Offline-First & Zero Backend:** Every invoice, customer, and catalog item lives locally in **IndexedDB** (with `localStorage` fallback + JSON backup/restore). Zero server hosting, zero paid APIs.
> - **Real Indian GST Logic:** Auto-switches between **CGST + SGST** (intra-state) and **IGST** (inter-state) across `0%, 5%, 12%, 18%, 28%` slabs, with HSN/SAC codes, round-off, and grand total in Indian numbering words.
> - **Print & Share Ready:** Export A4 PDFs in 3 templates (**Modern**, **Classic**, **Minimal**), print **80mm thermal receipts** for retail counters, embed offline scannable **UPI QR codes**, and share summaries on **WhatsApp** in one click.
> - **White-Label Ready:** Rebrand name, colors, logo, and invoice prefixes (`INV-2026-001`, `QTN-2026-001`, `RCP-2026-001`) from a single `brand.ts` config file.
>
> 👉 **Try it instantly:** https://lateshko143.github.io/billcraft-pro/ *(click **"Load Sample Data"** on the Dashboard to test realistic invoices, charts, and PDF/thermal previews in 1 click!)*
>
> Available for B2B white-label licensing (`$499 / ₹42,000`, negotiable) or full exclusive buyout (`$1,200 / ₹1,00,000`, negotiable). Happy to answer any questions about the offline architecture, PWA setup, or GST calculations—or reach me directly at `lateshkohad143@gmail.com`.

---

## 2. Reddit (`r/SideProject`, `r/india`, `r/webdev`)

> *Tip:* Swap the opening line slightly per subreddit—lead with architecture on `r/webdev`, real SMB workflow pain on `r/india`, and build/launch learnings on `r/SideProject`. Avoid hard-selling in the body.

### Post Title
```text
I built a 100% offline-first GST Billing, Invoice & UPI QR PWA (React 19 + IndexedDB, zero backend)
```

### Post Body
```markdown
Hey folks,

Small shops, clinics, and freelancers in India often deal with two headaches in billing software: recurring subscriptions for basic invoicing, and apps that stall when internet drops.

I built **BillCraft Pro** — a mobile-first, installable PWA that runs **100% client-side** with zero backend and zero paid API calls.

**Live Interactive Demo (no signup):** https://lateshko143.github.io/billcraft-pro/  
*(Click **"Load Sample Data"** on the dashboard to populate realistic invoices, customers, and a 6-month chart.)*

**Showcase Repo & Screenshots:** https://github.com/Lateshko143/billcraft-pro

### Technical Highlights
- **Stack:** React 19, TypeScript, Vite 6, Tailwind CSS v4, `vite-plugin-pwa` (Workbox offline precaching).
- **Storage:** IndexedDB with automatic `localStorage` fallback + full JSON backup & restore, plus Excel-friendly CA CSV export.
- **GST Engine:** Automatic intra-state `CGST + SGST` vs inter-state `IGST` calculation (`0%, 5%, 12%, 18%, 28%`), HSN/SAC codes, round-off, GSTIN validation, and grand total in Indian numbering words.
- **Client-Side Docs & Payments:** 3 A4 PDF templates (`Modern`, `Classic`, `Minimal`) via `jsPDF`, a dedicated `80mm` thermal printer receipt layout, offline scannable **UPI QR codes** (`qrcode`), and 1-click **WhatsApp share** summaries.
- **White-Label Friendly:** Single-file branding config (`brand.ts`), company logo upload (local), auto-incrementing series (`INV-2026-001`, `QTN-2026-001`, `RCP-2026-001`), and persistent Light/Dark mode.

Note: The GitHub repo is a showcase/demo repo (commercial source is licensed separately for agencies/businesses). Would love feedback on the UX, GST edge cases, thermal print alignment, or anything else you'd want in an offline billing tool!
```

---

## 3. X (Twitter)

### Option A: Single Crisp Launch Post
```text
Just launched BillCraft Pro — a 100% offline-first GST Billing, Invoice & UPI QR PWA ⚡

✅ Zero backend / zero API costs (IndexedDB)
✅ Auto CGST/SGST vs IGST + HSN/SAC + Indian words
✅ 3 A4 PDF templates + 80mm thermal receipt
✅ Scannable UPI QR + 1-click WhatsApp share
✅ React 19 · TypeScript · Vite 6 · Tailwind v4

Try it free (click "Load Sample Data"):
https://lateshko143.github.io/billcraft-pro/

Showcase & white-label details:
https://github.com/Lateshko143/billcraft-pro
```

### Option B: 3-Post Mini-Thread

**Post 1/3 (Hook + Demo)**
```text
Most GST billing tools either charge monthly forever or break the moment shop Wi-Fi drops.

So I built BillCraft Pro — a mobile-first, 100% offline GST Billing, Invoice, Quotation & Payment Receipt PWA with ZERO backend costs.

Live demo (click "Load Sample Data"):
https://lateshko143.github.io/billcraft-pro/ 🧵👇
```

**Post 2/3 (Features + Tech)**
```text
Under the hood:
• React 19, TypeScript, Vite 6, Tailwind CSS v4
• IndexedDB (+ LocalStorage fallback & JSON backup/restore)
• Auto CGST/SGST vs IGST (0–28%), round-off & Indian words
• 3 A4 PDF templates (Modern, Classic, Minimal) + 80mm thermal print
• Offline UPI QR codes, WhatsApp share & CA-ready CSV export
• Single-file white-label branding (brand.ts) + Light/Dark mode
```

**Post 3/3 (Showcase + Licensing)**
```text
Check out the screenshots, feature breakdown & commercial licensing options:
https://github.com/Lateshko143/billcraft-pro

Built for Indian SMBs, retail shops, freelancers, clinics & web agencies.
White-label license ($499 / ₹42,000) or full exclusive buyout ($1,200 / ₹1,00,000) — negotiable.

DM or email: lateshkohad143@gmail.com
```
