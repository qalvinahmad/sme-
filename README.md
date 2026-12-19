# Ruang Tumbuh — CRM & Growth Workspace for Small Businesses

![Ruang Tumbuh promo](assets/promo/ruang-tumbuh-promo.gif)

Ruang Tumbuh is a web workspace that helps Indonesian small businesses (UMKM) keep their customers coming back. A shop owner and their staff can keep customer profiles, run promo campaigns and a points/stamp loyalty program, track stock and ad budgets, and use AI assistants to plan growth. Owners approve campaigns before they go out.

**Live demo:** https://qalvinahmad-sturdy-happiness.vercel.app  
**Status:** completed · v1.0.0 · source code is private (see [proof below](#source-code))

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Features

- **Customers**
  - Customer profiles with tags, source, and WhatsApp consent status.
  - CSV import and export.
  - Sentiment log for reviews and feedback.
  - Automatic RFM segments (VIP, loyal, at risk, new).
- **Loyalty**
  - Points per transaction, with rules the owner sets.
  - Digital stamp card (10 stamps = 1 reward).
  - Points ledger with full history; rewards can be redeemed.
- **Marketing**
  - Promo campaigns with coupon codes, quotas, dates and target segments.
  - Product catalog with cost price (HPP), margin and low-stock alerts.
  - Social media batch posts adapted per channel.
  - Ad budget wallet and spend overview across ad platforms.
  - Trigger → condition → action workflows that run once per customer.
- **Growth**
  - Reports with coupon redemptions and a 4-step customer funnel, exported to CSV.
  - Approval center: owners approve or reject campaigns and drafts before they run.
  - B2B lead pipeline for local businesses.
  - AI Copilot (ask about your business data), AI Autopilot (goal-driven plans) and scheduled assistant agents.
- **Teams and security**
  - Owner and staff roles; staff cannot approve or change settings.
  - Multi-tenant data separated with Postgres row-level security.
  - Signed session cookies and login rate limiting.
- **Works on desktop and phone**, with a bottom navigation bar on mobile.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Vite, vanilla JavaScript, CSS |
| Backend | Node.js HTTP server (no framework), Vercel serverless function |
| Database | Neon Postgres with row-level security, SQL migrations |
| AI | Groq API |
| Hosting | Vercel |

## Screenshots

These are real screenshots of the app running locally with the demo seed data ("Ruang Kopi Sanur", a sample coffee shop with made-up customers).

| Desktop | |
|---|---|
| ![](assets/screenshots/d-00-login.png) Sign in | ![](assets/screenshots/d-02-onboarding.png) Onboarding |
| ![](assets/screenshots/d-04-ringkasan.png) Overview | ![](assets/screenshots/d-05-pelanggan.png) Customers |
| ![](assets/screenshots/d-06-loyalitas.png) Loyalty & points | ![](assets/screenshots/d-07-tugas.png) Staff tasks |
| ![](assets/screenshots/d-08-sentimen.png) Sentiment | ![](assets/screenshots/d-09-segmen-rfm.png) RFM segments |
| ![](assets/screenshots/d-10-kampanye.png) Campaigns | ![](assets/screenshots/d-11-katalog-stok.png) Catalog & stock |
| ![](assets/screenshots/d-12-batch-sosmed.png) Social media batches | ![](assets/screenshots/d-13-iklan-saldo.png) Ads & budget |
| ![](assets/screenshots/d-14-otomasi.png) Workflows | ![](assets/screenshots/d-15-laporan.png) Reports |
| ![](assets/screenshots/d-16-persetujuan.png) Approvals | ![](assets/screenshots/d-17-prospek-umkm.png) Lead pipeline |
| ![](assets/screenshots/d-18-ai-copilot.png) AI Copilot | ![](assets/screenshots/d-19-ai-autopilot.png) AI Autopilot |
| ![](assets/screenshots/d-20-agens-mandiri.png) Assistant agents | |

| Phone | | |
|---|---|---|
| ![](assets/screenshots/m-01-ringkasan.png) | ![](assets/screenshots/m-02-pelanggan.png) | ![](assets/screenshots/m-03-loyalitas.png) |

## Source code

The source code is kept in a private repository. This screenshot of the private repository on GitHub was taken by the owner:

![Private repository](assets/source/private-repo.png)

## Credits

- Empty-state and onboarding illustrations come from the Looomies illustration pack.

---

© Alvin Ahmad
