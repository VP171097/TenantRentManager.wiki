# RentSlate

RentSlate (formerly RentBook) is a full-stack rent-management web app for Indian landlords — properties, rooms, tenants, electricity billing, rent collection, receipts, and more, all in one place.

- **Live app:** https://vp171097.github.io/TenantRentManager/ (or your custom domain, once configured)
- **Stack:** React 19 + TypeScript + Vite + Tailwind v4, on Supabase (Postgres, Auth, Storage, Edge Functions)
- **Hosting:** GitHub Pages, deployed automatically from `main`

## Wiki contents

- **[Setup Guide](Setup-Guide)** — getting a fresh copy of this app running end to end
- **[Feature Overview](Feature-Overview)** — what the app actually does, by role
- **[Architecture](Architecture)** — how the pieces fit together
- **[Migration History](Migration-History)** — every database change, in order, with why it happened

## Quick facts

- Three account roles: **Owner** (full access), **Co-owner** (a manager with full access, no per-property setup needed), **Manager** (scoped access an owner grants), **Tenant** (sees only their own bills/payments/receipts).
- No SMS OTP is configured — phone-based login/reset uses phone+name verification or an owner-driven reset instead.
- Every database change ships as a plain `.sql` file the owner pastes into the Supabase SQL Editor — there's no automated migration runner.