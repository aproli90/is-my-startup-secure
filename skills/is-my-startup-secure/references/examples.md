# Calibration examples

Made-up cases in the shape of real ones, on popular platforms, with the exact signal that starts each one. Use them to see what "a lead", "a finding" and "a rating" look like, and to recognise the common paths quickly.

They are **not** the scope of the review. Coverage comes from the confirmed map (`coverage.md`) and the nine door types (`universal.md`). Each example ends with where the same pattern shows up on other stacks; your product may have none of these and something else entirely.

## AWS: a function URL that returns personal data

- **Lead:** `aws lambda list-function-url-configs` shows `AuthType: NONE`.
- **Read:** the handler takes a customer id from the query string and returns the record, including the phone number. No token, signature or session check anywhere in the file.
- **Rating:** needs 🟠 the URL; gets 🔴 personal data → **Critical**.
- **Callers:** a chat bot that already sends a token on every request.
- **Fix direction:** require that token in the handler.
- **Same pattern:** Cloud Run or Cloud Functions with `allUsers` as invoker, Azure Functions with `authLevel: anonymous`, a Next.js API route or Netlify function with no session check.

## AWS: the second entrance to the same code

- **Lead:** `aws apigatewayv2 get-routes` shows `AuthorizationType: NONE` on a route that invokes the function above.
- **Read:** setting the function URL to require AWS IAM would not close this route; the gateway still calls the function.
- **Rating:** same as the function, **Critical**, until every entrance checks the caller.
- **Same pattern:** a GCP API Gateway in front of a Cloud Run service that is still public on its own URL; Azure API Management in front of a public Function App; a CDN or proxy in front of an origin that is reachable directly.

## AWS: a document that shows what a client paid

- **Lead:** another function URL with `AuthType: NONE`.
- **Read:** it builds a PDF quote from a sequential order number and includes the price.
- **Rating:** needs 🟠; gets 🔴 confidential business numbers, no personal data → **High**.
- **Callers:** the web dashboard, from the browser. A browser cannot sign an AWS request, so the fix uses the session the page already has.
- **Same pattern:** any invoice, quote or export endpoint keyed by a guessable id (IDOR), on any stack.

## AWS: paid lookups anyone can run

- **Lead:** function URLs with `AuthType: NONE` whose code calls a paid data API.
- **Read:** they return non-confidential data, but every call costs money.
- **Rating:** needs 🟠; gets 🟠 our money → **Medium**, sorted first inside Medium.
- **Callers:** hosted backend jobs using a plain HTTP fetch; they must move to a signed SDK call before the URL can require AWS IAM.
- **Same pattern:** any public route that calls OpenAI, Anthropic, Twilio, SendGrid, Google Maps or a paid data API without a caller check or rate limit.

## AWS: an open bucket

- **Lead:** `get-bucket-policy` grants `s3:GetObject` and `s3:ListBucket` to `"Principal": "*"`.
- **Read:** object names are signed contracts; the dashboard loads them by direct URL.
- **Rating:** needs 🔴 nothing; gets 🔴 private files → **Critical**.
- **Same pattern:** Google Cloud Storage with `allUsers` as viewer, an Azure container with `publicAccess: Container`, a Supabase Storage bucket with `public = true`, Firebase Storage rules `allow read: if true`.

## Supabase: an edge function with platform auth off

- **Lead:** `supabase/config.toml` has `verify_jwt = false` for a function. That is normal when the caller sends a server key instead of a user token.
- **Read:** the function does not check the caller at all, and each call runs a paid API.
- **Rating:** needs 🟠 the project URL; gets 🟠 our money → **Medium**.
- **Callers:** one backend job that already sends the service key; require it.
- **Same pattern:** any function where the platform's own login check is turned off for a webhook or server-to-server call, but nothing replaces it.

## Supabase / Postgres: a function the website key can run

- **Lead:** the Security Advisor flags a `security definer` function; `information_schema.routine_privileges` shows it granted to `anon`.
- **Read:** an edge function in front checks a shared secret, but the database function itself returns customer rows to anyone who calls it through the REST API with the public anon key.
- **Rating:** needs 🔴 the website key; gets 🔴 personal data → **Critical**.
- **Same pattern:** Postgres functions or views exposed through PostgREST, Hasura or the Neon Data API; any "the check is in the server in front" design where the data layer is also reachable directly.

## Supabase: a policy that trusts what the user can edit

- **Lead:** a row-level security policy uses `auth.jwt() -> 'user_metadata' ->> 'role' = 'admin'`.
- **Read:** users can update their own `user_metadata`, so anyone can make themselves admin.
- **Rating:** needs 🔴 a free account; gets 🔴 account control → **Critical**.
- **Same pattern:** Firestore rules checking a `role` field in a document the user can write; an API route that saves every field from the request body, including `role`; Cognito custom attributes the user can change.

## Firebase: rules that mean "anyone"

- **Lead:** Firestore rules `allow read: if request.auth != null` on `users`.
- **Read:** email signup is open and anonymous sign-in is on, so "signed in" means anyone.
- **Rating:** needs 🔴 nothing; gets 🔴 personal data → **Critical**.
- **Same pattern:** Supabase policies `using (auth.role() = 'authenticated')` with open signup; any "logged-in users can read everything" rule.

## Stripe (or any provider): a webhook that believes anyone

- **Lead:** a `/webhooks/stripe` route.
- **Read:** it marks orders paid from the request body and never calls `stripe.webhooks.constructEvent` to verify the signature.
- **Rating:** needs 🟠 the route; gets 🔴 orders marked paid for free → **Critical**.
- **Same pattern:** Razorpay, PayPal, Clerk, GitHub, Twilio and form-provider webhooks; any inbound integration that trusts the body.

## MongoDB Atlas: a database open to the internet

- **Lead:** `atlas accessLists list` shows `0.0.0.0/0`.
- **Read:** the cluster accepts connections from anywhere, but every database user has a long generated password kept only in the host's secret store.
- **Rating:** needs 🟢 a password they don't have → **Low**, with a note to restrict the network so one leaked password isn't enough. If the password were in a public repo, a client bundle or a readable CI log, the door would be 🔴 and the rating **Critical**.
- **Same pattern:** RDS, Cloud SQL or Azure SQL with a world-open firewall rule; Redis or Elasticsearch on a public IP.

## Cross-cloud: a caller that cannot sign requests

- **Situation (a fix, not a finding):** a Supabase edge function calls an AWS Lambda that is about to require AWS IAM. The edge function has no AWS role, so it cannot sign the request.
- **Fix direction:** give it a dedicated IAM user allowed to invoke only that one function, stored as a secret the edge function already reads. Do not add the permission to an existing user's keys that are used for something else.
- **Same pattern:** any hosted function on one platform calling a protected service on another (Vercel calling GCP, Cloudflare Workers calling Azure).

## Not a finding

- **The Supabase anon key or Firebase web config in the website bundle**, where every table's rules limit rows to their owner: public by design, and the rules hold. Note it; don't file it.
- **A public bucket that holds only the marketing site's images:** 🟢 impact, **Low** at most.
- **An expired token in git history**, with the expiry read from its payload: **Low**.
- **A function URL with `AuthType: NONE` that verifies a provider's signature first thing:** the platform check is off, but the handler checks the caller. Not a finding.
