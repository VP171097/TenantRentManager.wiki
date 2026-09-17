# Architecture

## Stack

| Layer | Choice |
|---|---|
| Frontend | React 19 + TypeScript, Vite 8 (rolldown), Tailwind v4 |
| Routing | `react-router-dom` (`BrowserRouter`) |
| Data fetching | TanStack Query |
| Forms | React Hook Form + Zod |
| Backend | Supabase (Postgres, Auth, Storage, Edge Functions) |
| Hosting | GitHub Pages (static build), deployed via GitHub Actions |
| PDFs | jsPDF, generated client-side |

## Why this shape

- **No custom backend server.** All business logic that needs elevated privileges (creating a tenant's login, resetting a password, sending a WhatsApp message) lives in Supabase Edge Functions — small, single-file Deno functions, each independently pasteable into the Supabase Dashboard.
- **Row Level Security is the real authorization layer.** Every table has RLS policies keyed off `auth.uid()`, `owner_id`, and (for managers) a `manager_permissions` table checked via SQL helper functions (`fn_manager_has_perm`, `fn_can_access_property`, `fn_is_owner_or_co_owner`). The client never has to "remember" who can see what — the database enforces it.
- **Migrations are plain SQL files**, run manually in order via the Supabase SQL Editor. There's no migration runner/CLI in the deploy pipeline — this was a deliberate choice given the maintainer works from a phone and doesn't have direct Postgres access from this environment.

## Account model

Four roles, one `profiles` table:

- **`owner`** — `profiles.owner_id` is null; owns properties, tenants, managers directly.
- **`manager`** — `profiles.owner_id` points to the owning owner; access is either scoped via `manager_permissions` per property, or, if `managers.is_co_owner = true`, full access equivalent to the owner (see migration 036).
- **`tenant`** — `profiles.owner_id` points to the owning owner; can only see their own `tenants` row and anything joined off it (bills, payments, receipts, documents).

A single Supabase Auth user can have **both an email and a phone number** as real, confirmed identifiers, letting them sign in with either — see `create-tenant-login`, `create-manager-login`, `accept-tenant-invite`, and `attach-owner-phone`.

## Electricity billing model (since migration 032)

`electricity_readings` is the single source of truth: one row per tenant per billing month, with `previous_reading`/`current_reading` and generated columns for `units_consumed`/`amount`. A row is written **every month**, including months where the owner chooses "skip / carry forward" (flagged `is_billed = false`), so the next real bill always has an accurate previous reading to work from — this is what several early-session bugs (previous reading resetting to 0) were actually about.

## Key directories
src/
  pages/            one file per route
  pages/tenant/      tenant-portal-specific pages
  components/        shared UI (forms, cards, modals, etc.)
  components/forms/  React Hook Form + Zod forms
  services/           thin wrappers around supabase-js calls, one per domain
  hooks/              useAuth, useTheme, etc.
  utils/              PDF generation, money formatting, route metadata, etc.
supabase/
  migrations/         numbered .sql files, run in order
  functions/          Edge Functions, one self-contained file each