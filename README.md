# HireSignal

Static front end for HireSignal: know who's really hiring before you apply.

Live site: https://hiresignal-eight.vercel.app

- `index.html` is the whole app (no build step). Edit it and push to `main`; Vercel redeploys automatically.
- Backend: Supabase project `crgcypghdgwkqojkvvbs` (auth, Postgres, edge functions `check-listing` and `stripe-webhook`).
- Payments: Stripe payment link (test mode for now).
- The Supabase publishable key and Stripe payment link in `index.html` are public by design. Never put secret keys in this repo.
