# Web apps, serverless hosts and webhooks

Covers Next.js and other web frameworks, Vercel, Netlify, Cloudflare Workers and Pages, Render, Fly, and any webhook the product receives.

## Routes and server functions

List every server entry point: API routes (`app/api/**/route.ts`, `pages/api/**`), server actions (`"use server"`), Netlify and Vercel functions, Cloudflare Worker routes, Express or Fastify routes.

For each one, read:

- **Who may call it.** Is there a session, token or signature check inside the handler (or in shared code it calls)? A check only in the front end is no check.
- **What it trusts.** User id, role, price or owner taken from the request body instead of the signed session is a finding.
- **What it returns, changes, or spends.**

Middleware-only authorisation is fragile. If a Next.js app relies on `middleware.ts` for auth, check the Next.js version against known middleware bypass advisories (for example CVE-2025-29927, fixed in 12.3.5, 13.5.9, 14.2.25 and 15.2.3) and check that handlers also verify the caller.

## Front-end bundles

- Variables with a public prefix (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_`, `PUBLIC_`) are shipped to every browser. Any server secret among them is a finding.
- Published source maps expose source code. Note them; rate by what the code reveals.

## Hosting

- Preview deployments: are they public? Do they connect to production data?
- Environment variables: record names per environment; flag server secrets exposed to the client build.
- Cron or scheduled functions: can the route be called from outside, and does it check a secret?

## Webhooks

A webhook stays a lead until you have read whether the handler verifies the sender:

- Payment providers: the handler verifies the signature with the provider's library before trusting the event.
- Chat, form and auth providers: the handler checks the provider's signature or a shared secret.
- A webhook that trusts the body without verification lets anyone fake events (a paid order, a new admin). Rate by what a fake event can do.

## CORS and cookies

- `Access-Control-Allow-Origin: *` together with credentials, or an origin reflected from the request, on an authenticated API is a finding.
- Session cookies without `HttpOnly`, `Secure` and a `SameSite` setting are a note, raised to a finding when the app has an XSS path.

## Paid endpoints

An endpoint that calls a paid API (AI models, SMS, email, maps, data lookups) with no caller check and no rate limit is at least Medium: a stranger can spend your money in a loop.
