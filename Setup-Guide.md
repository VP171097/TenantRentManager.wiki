# Setup Guide

This app is a static React SPA (GitHub Pages) backed by Supabase. There's no server to run — you need a Supabase project and a place to host the built files.

## 1. Supabase project

1. Create a project at [supabase.com](https://supabase.com).
2. Open the **SQL Editor** and run every file in `supabase/migrations/`, **in numeric order** (001 → 037 and beyond). Each file is idempotent-ish but written to run once, in sequence — see [Migration History](Migration-History) for what each one does.
3. Grab your project's **URL** and **anon key** from Settings → API.

## 2. Edge Functions

Several server-side actions (creating tenant/manager logins with confirmed identities, password resets, sending bills) run as Supabase Edge Functions, because they need the service-role key. Each one is a **single self-contained file** (no shared imports) so it can be pasted directly into the Supabase Dashboard's Edge Function editor:

- `create-tenant-login`, `create-manager-login` — owner sets a password directly
- `accept-tenant-invite`, `accept-manager-invite` — self-service invite-link signup
- `reset-password-by-phone` — phone+name self-service password reset
- `owner-reset-login-password` — owner resets a tenant/manager's password directly
- `attach-owner-phone` — promotes an owner's signup-time phone into a real login identifier after they confirm their email
- `delete-auth-user` — cleanup when a tenant/manager is deleted
- `send-bill` — emails/WhatsApps a bill or reminder to a tenant

For each: **Supabase Dashboard → Edge Functions → New/Edit → paste `supabase/functions/<name>/index.ts` → Deploy.** No extra secrets needed beyond the auto-provided `SUPABASE_URL`/`SUPABASE_SERVICE_ROLE_KEY`/`SUPABASE_ANON_KEY`, **except** `send-bill`, which needs WhatsApp Business Platform credentials — see `supabase/functions/README.md` and `SETUP.md` in the repo for that setup.

## 3. Storage buckets

Created automatically by the migrations (003, 015, 023, 026):

| Bucket | Public | Purpose |
|---|---|---|
| `tenant-documents` | No | ID documents, uploaded per-tenant |
| `branding` | Yes | (legacy — no longer used; branding is now app-default) |
| `avatars` | Yes | Profile pictures |
| `maintenance-media` | No | Maintenance request photos |

## 4. App configuration (build-time)

Set these as **repository secrets** (Settings → Secrets and variables → Actions) for the GitHub Pages deploy workflow:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

And these two, directly in `.github/workflows/deploy.yml`'s `Build` step (not secrets — they're not sensitive, and changing domains is a two-line edit there):

- `VITE_SITE_URL` — the full deployed URL (used in page metadata and the PDF letterhead)
- `VITE_BASE_PATH` — `/TenantRentManager/` for a GitHub Pages project page, or `/` for a custom domain served from the root

## 5. Deploy

Push to `main` — `.github/workflows/deploy.yml` runs typecheck, lint, tests, build, and deploys to GitHub Pages automatically. No manual build step needed.

### Using a custom domain

1. Add DNS records at your registrar (4 `A` records to GitHub's IPs for an apex domain, or a `CNAME` to `<user>.github.io` for a subdomain).
2. **Repo Settings → Pages → Custom domain** → enter it → save (GitHub commits a `CNAME` file automatically).
3. Wait for the green check, enable **Enforce HTTPS**.
4. Update `VITE_SITE_URL`/`VITE_BASE_PATH` in the workflow as above, push.

Removing a custom domain: clear it in Settings → Pages, revert those two workflow lines back to the default `vp171097.github.io/TenantRentManager` values — the github.io URL was never disabled, it just had the custom domain redirecting to it.

## Local development

```bash
npm install
npm run dev        # dev server, http://localhost:5173
npm run typecheck
npm run lint
npm run test -- --run
npm run build       # production build to dist/