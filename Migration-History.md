# Migration History

Every file in `supabase/migrations/`, run once in the Supabase SQL Editor, in this order. This log doubles as a changelog of the app's real evolution.

| # | File | What it did |
|---|---|---|
| 001 | `001_schema.sql` | Core schema — properties, rooms, tenants, bills, payments, managers, etc. |
| 002 | `002_rls_policies.sql` | Row Level Security policies for every table. |
| 003 | `003_storage.sql` | Private storage bucket for tenant documents. |
| 004 | `004_auth_triggers.sql` | Auto-creates a `profiles` row whenever a new Supabase Auth user signs up. |
| 005 | `005_seed_demo_data.sql` | Demo data — **not** run automatically, for local testing only. |
| 006 | `006_fix_applicable_rent_month.sql` | Fixed a rent-lookup date comparison bug. |
| 007 | `007_fix_bill_status_cast.sql` | Fixed an untyped SQL cast in bill status calculation. |
| 008 | `008_owner_upi_and_tenant_login.sql` | Owner UPI settings; tenant profile visibility to their owner. |
| 009 | `009_edit_bill_charges.sql` | Let owners edit a bill's other charges/late fee/notes after generation. |
| 010 | `010_tenant_paid_flag_and_self_service.sql` | Tenant "I've paid" flag; tenant self-service profile editing. |
| 011 | `011_recalc_clears_tenant_paid_flag.sql` | Recalculating a bill clears the tenant's stale "paid" flag. |
| 012 | `012_storage_tenant_self_insert.sql` | Tenants can upload their own ID documents. |
| 013 | `013_full_bill_edit.sql` | Fixed regenerating a bill after entering electricity readings. |
| 014 | `014_receipt_number_room.sql` | Receipt numbers now include the room number. |
| 015 | `015_branding_logo_and_cover.sql` | Owner logo + per-property cover photo (**later removed** — see 036+ direction: branding is app-default). |
| 016 | `016_expenses.sql` | Expense tracking, separate from tenant billing. |
| 017 | `017_maintenance_requests.sql` | Tenant-reported maintenance requests. |
| 018 | `018_overdue_reminders_cron.sql` | Automated overdue-bill reminders via `pg_cron`/`pg_net`. |
| 019 | `019_tenant_invite_links.sql` | Tenant self-registration via a shareable invite link. |
| 020 | `020_manager_creation_and_invites.sql` | Owners can create managers and invite them the same way. |
| 021 | `021_tenant_phone_optional.sql` | Made tenant phone number optional at creation. |
| 022 | `022_tenant_electricity_and_expenses.sql` | Electricity + expense field additions for tenants. |
| 023 | `023_avatars_and_upi.sql` | Profile avatars; multiple UPI IDs per owner. |
| 024 | `024_payment_approvals.sql` | Payment approval workflow. |
| 025 | `025_audit_logs.sql` | Audit log table + triggers for tenants/rooms/bills/payments/maintenance. |
| 026 | `026_maintenance_media.sql` | Photo uploads on maintenance requests. |
| 027 | `027_tenant_avatar.sql` | Tenant self-service profile edit gained avatar support. |
| 028 | `028_bills_readings.sql` | Schema link-up between bills and electricity readings. |
| 029 | `029_room_delete_cascades.sql` | Deleting a room now properly cascades to everything tied to it. |
| 030 | `030_fix_audit_trigger_payments_delete.sql` | Fixed the audit trigger crashing (and silently blocking) tenant/payment deletes. |
| 031 | `031_tenant_auth_cleanup.sql` | Deleting a tenant also deletes their login. |
| 032 | `032_electricity_single_source_of_truth.sql` | **Major rework:** `electricity_readings` becomes the single source of truth for all electricity data, fixing a class of "previous reading resets to 0" bugs. |
| 033 | `033_vacate_room_on_tenant_delete.sql` | Deleting a tenant frees their room (previously only "Move Out" did). |
| 034 | `034_fix_move_out_existing_bill.sql` | Fixed Move Out silently dropping the final electricity charge/deposit refund when a bill already existed for that month. |
| 035 | `035_move_out_options.sql` | Move-out settlement: editable final reading, choice of rent/electricity/both to bill. |
| 036 | `036_co_owners.sql` | **Major feature:** co-owners — a manager flagged `is_co_owner` gets full, automatic access to everything, no per-property permission setup. |
| 037 | `037_contact_messages.sql` | Public Contact Us form storage (insert-only, anonymous). |
| 038 | `038_fix_schema_drift.sql` | Brings two long-standing untracked changes into the numbered history: adds `rooms.electricity_rate` (previously only applied via a standalone `add_room_electricity.sql` script, now deleted), and widens the `expenses.category` check constraint to permit `'cleaning'`, which the UI already offered but the database was silently rejecting. |

## Resolved schema drift (historical note)

Before migration 038, two gaps existed between the live/expected schema (what the app code assumed) and the numbered migration history: `rooms.electricity_rate` was only ever applied via a standalone, unversioned `add_room_electricity.sql` script at the repo root, and the `'cleaning'` expense category was accepted by the UI and client-side validation but rejected by the database's `CHECK` constraint from migration 016 — a live bug, not just a documentation gap. Migration 038 fixes both, and the standalone script has been deleted now that its change is properly tracked.

**Do not run** `fix_invite_links.sql` (repository root, outside `supabase/migrations/`) to "fix" anything invite-related — it's a superseded, pre-co-owner script. Its `fn_generate_manager_invite` authorizes only `owner_id = auth.uid()`, with no co-owner check, so applying it after migration 036 would silently block co-owners from generating manager invites again.

## Notable bug fixes worth knowing about

- **Room stuck "occupied" after tenant delete** (033) — "Move Out" freed the room, but "Delete Tenant" never did, until this migration added a trigger.
- **Electricity previous-reading resetting to 0** (032) — root cause was electricity data only being written when a bill actually charged for it; "skip this month" wrote nothing at all, breaking the next real bill's previous reading. Fixed by making `electricity_readings` the single source of truth, always written.
- **Tenant delete silently failing** (030) — the audit trigger's DELETE branch on `payments` self-joined back into the table for a row that, in an AFTER DELETE trigger, no longer existed — always returning null and violating a NOT NULL constraint, which silently aborted the whole tenant delete (since it cascades into deleting payments).
- **Edit Tenant wiping the assigned room** — not a migration, a client bug: the Room `<select>` filtered to vacant-only, excluding the tenant's own (naturally "occupied") room, so saving without touching the field would submit an empty room ID and actually unassign them. Fixed in the app code, not the database.