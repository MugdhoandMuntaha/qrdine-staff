# QR Dine — Waiter Mode & Staff POS

Role-aware, real-time front-of-house app with Supabase Auth (login, signup, magic link & callback), SSE + sound alerts for guest calls & ready orders, "My Tables" filter, dish checklists, Staff POS, Tables & QR manager, and Cashier closing.

> Standalone build of `apps/staff` from the [qrdine_bd](https://github.com/MugdhoandMuntaha/qrdine_bd) monorepo. Includes bundled `@qrdine/ui` at `./packages/ui` so it installs and builds independently (e.g. on Vercel).

## Local Development

```bash
npm install
npm run dev
```

Runs on **http://localhost:3003** (proxies `/api/*` to `API_INTERNAL_URL`, defaulting to `http://localhost:3000`).

## Environment Variables
- `API_INTERNAL_URL` — URL of your deployed `qrdine-api` backend (default: `http://localhost:3000`)
- `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_CUSTOMER_URL`, `NEXT_PUBLIC_ADMIN_URL`, `NEXT_PUBLIC_STAFF_URL`, `NEXT_PUBLIC_KITCHEN_URL`, `NEXT_PUBLIC_SUPER_ADMIN_URL` — cross-app links in production
