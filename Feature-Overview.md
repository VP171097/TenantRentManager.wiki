# Feature Overview

## For Property Owners

- **Properties & Rooms** — organise multiple properties, each with rooms, floor, base rent, electricity rate, and an optional cover photo.
- **Tenants** — full profiles, move-in/move-out tracking with settlement (final electricity + deposit refund), rent revision history, document uploads.
- **Electricity billing** — `electricity_readings` is the single source of truth: log a meter reading each month, and the app carries the previous reading forward automatically (even across "skip this month" gaps).
- **Billing & Payments** — generate monthly bills combining rent + electricity, record payments (full/partial), track outstanding balances, edit a bill's charges/notes after generation.
- **Ledger** — a running account statement per tenant.
- **Receipts** — branded PDF receipts (and bills) with a fixed RentSlate letterhead, QR code for UPI payment.
- **Expenses** — track maintenance/repair/other costs per property, separate from tenant billing.
- **Maintenance requests** — tenants report issues; owners/managers triage and resolve them.
- **Managers & Co-owners** — invite a manager with fine-grained per-property permissions (view tenants, record payments, generate receipts, etc.), or flag someone a **co-owner** for full, automatic access to everything — no per-property setup.
- **Audit log** — a record of who changed what, for accountability when managers have write access.
- **Reports** — collection trends, occupancy, monthly summaries.
- **Dual-identifier login** — an owner, tenant or manager can be given both an email and a phone number, and sign in with either.

## For Tenants

- Self-service dashboard — see their own bills, ledger, and payment history.
- Mark a bill "I've paid" (owner/manager still confirms).
- Download PDF receipts.
- Report a maintenance issue with photos.
- Set up their own login via an owner-shared invite link (mobile number required, email optional), or have the owner set a password for them directly.

## Public site

- Landing page, About Us, Services, Blogs (placeholder), Contact Us (with a working contact form — emails the owner directly via Web3Forms, backed up in a `contact_messages` table), Terms and Conditions, Privacy Policy, Sitemap.

## Account & Login

- Email/password login, with **phone as an equally valid identifier** once set.
- Owner signup keeps a real email-confirmation step (a phone entered at signup gets attached as a login identifier automatically the first time they confirm and sign in).
- Password reset: email link (owners), phone + full-name self-service (tenants/managers), or an owner-driven direct reset for anyone they manage.
- Native "Share" (Web Share API) for invite links and referring the app, on devices that support it.
- PWA-installable — has a manifest, custom app icon, and a splash screen using the app's own default mark (no per-owner branding — see below).

## Branding

Branding is intentionally **app-default everywhere** — no owner can upload a custom logo. The header, splash screen, favicon, and PWA install icon all use the same coded RentSlate mark (a teal rounded-square building icon), generated once and reused, not a per-account customization.