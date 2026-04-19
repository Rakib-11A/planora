# Planora

Secure full-stack event platform: **Next.js** frontend, **Express + Prisma + PostgreSQL** API, **JWT** auth, **RBAC** (Admin / User), registrations with **optional fees**, **SSLCommerz** and **ShurjoPay** payment flows, and **server IPN webhooks** for production settlements.

## Repositories

| Part     | Directory        |
| -------- | ---------------- |
| Frontend | `planora-frontend` |
| Backend  | `planora-backend`  |

## Live deployment (fill after deploy)

Replace placeholders with your real URLs and credentials for assignment submission.

| Item            | URL / value   |
| --------------- | ------------- |
| Frontend        | `https://…`   |
| Backend API     | `https://…`   |
| Demo video     | Google Drive… |
| Admin email    | …             |
| Admin password | …             |

## Features

- Homepage (hero with featured event, upcoming events, categories, CTA), navbar, footer  
- Events browse (search, filters), event details, join / pay / request flows  
- Dashboard: my events, invitations, reviews, settings  
- Admin: users, events, reviews, featured event, cache / rate-limit stats  
- Payments: `mock` | `sslcommerz` | `shurjopay`; user **verify** endpoint + **gateway IPN**  
- After successful payment, participation stays **pending** until the **host approves** (paid public and paid private)

## Tech stack

- **Frontend:** Next.js, Tailwind CSS, Zustand / React Query patterns as in repo  
- **Backend:** Node.js, Express, Prisma, PostgreSQL, JWT, Zod validation  
- **Payments:** SSLCommerz (session + `val_id` IPN), ShurjoPay (order status poll from IPN)

## Backend setup

1. Copy `planora-backend/.env.example` → `.env` and set all required variables (see file comments).  
2. `cd planora-backend && npm install`  
3. `npx prisma migrate deploy` (or `migrate dev` locally)  
4. `npm run dev` — API default `http://localhost:5000`  

**Production payment notes**

- Set `PAYMENT_PROVIDER=sslcommerz` or `shurjopay` with live credentials.  
- Set `FRONTEND_URL` to your deployed Next.js origin (CORS).  
- Set `PUBLIC_API_URL` to the **public** API origin if it differs from `BETTER_AUTH_URL` (used for SSLCommerz `ipn_url`).  
- SSLCommerz IPN: `POST {PUBLIC_API_URL or BETTER_AUTH_URL}/api/payments/webhooks/sslcommerz`  
- ShurjoPay: configure notify URL to `POST …/api/payments/webhooks/shurjopay` when supported.

## Frontend setup

1. Copy `planora-frontend/.env.example` (or `.env.local`) and set `NEXT_PUBLIC_API_URL` to your backend `/api` base.  
2. `cd planora-frontend && npm install`  
3. `npm run dev` — default `http://localhost:3000`  
4. `npm run build` before production deploy (e.g. Vercel).

## Demo recording

See `DEMO_VIDEO_CHECKLIST.txt` at the repo root for the 5–10 minute walkthrough script.

## License

Private / coursework — use per your institution’s rules.
