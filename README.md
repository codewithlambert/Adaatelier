# Ada Atelier: online store

Storefront for **Ada Atelier**, a fashion and bag brand. Customers can browse bags, design their own in a customizer with a 3D viewer, check out, and track their orders.

**Live:** [adaatelier.vercel.app](https://adaatelier.vercel.app)

> The staff back office (orders, stock, customers, point of sale) is a separate private app. Read the case study at [lambert-s-portfolio.vercel.app/work/ada-atelier](https://lambert-s-portfolio.vercel.app/work/ada-atelier).

## Features

- Shop with product pages, colour swatches and reviews
- **Customizer:** pick a bag type and colour, then add a monogram, with a rotating 3D bag preview
- Cart and saved items
- Checkout through Supabase Edge Functions: **Bachs** for naira (card, transfer, USSD) and **Stripe** for everywhere else
- Order tracking (`/track`) and receipt emails, plus an hourly reminder for unpaid orders
- Journal (blog), plus shipping, returns, privacy and terms pages
- Currency switching, and a mobile dock for navigation on phones

## Stack

- **TanStack Start** (React 19, TanStack Router, TanStack Query), Vite
- **Tailwind CSS v4**, Radix UI / shadcn components, GSAP
- **Supabase:** Postgres, plus Edge Functions for checkout, payment webhooks and order emails
- Stripe and Bachs for payments, and Brevo or Resend for email
- Vitest for tests

## Project layout

```
src/routes/          pages (shop, product.$slug, customize, checkout, track, journal, …)
src/components/site/ storefront components (Customizer, BagViewer3D, ProductCard, …)
src/lib/             cart, catalog, currency, Supabase client
supabase/schema.sql  database schema
supabase/functions/  checkout, payment-webhook, order-email
```

## Running locally

```bash
npm install
cp .env.example .env.local   # Supabase URL + publishable key
npm run dev
```

| Variable | Used for |
|----------|----------|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase connection (public keys only) |
| `VITE_SITE_URL` | Public address of the shop, used for share images |
| `VITE_ADMIN_URL` | Optional "See the admin" link in the footer |

The payment and email secrets live in `supabase/functions/.env`, never in the frontend. See `supabase/functions/.env.example` for what's needed.

## Deploying

See [DEPLOY.md](./DEPLOY.md). It runs on Vercel or on any Node host.

---

Built by [Lambert](https://lambert-s-portfolio.vercel.app).
