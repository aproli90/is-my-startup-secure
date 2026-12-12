# Calibration examples

These are made-up cases in the shape of real ones. Use them to see what "open", "rated" and "fixed" look like. Copy the test, not the names. They are not a list of things to scan for.

## A function URL with no caller check

- **Lead:** an AWS Lambda function URL with `AuthType: NONE`.
- **What was read:** the handler. It takes a customer id from the query string, looks up the customer and returns their record, including the phone number. No token, signature or session check anywhere in the file.
- **Rating:** needs 🟠 a known address; gets 🔴 personal data → **Critical**.
- **Who calls it:** the chat bot, which already sends a token on every request.
- **Fix:** the function now requires that token and rejects calls without it. Called again from the bot: same result. Called with no token: rejected.

## A function that builds a document with confidential numbers

- **Lead:** another function URL with `AuthType: NONE`.
- **What was read:** it builds a PDF quote, including what the client paid.
- **Rating:** needs 🟠; gets 🔴 confidential business numbers, no personal data → **High**.
- **Who calls it:** the web dashboard, from the browser. A browser cannot sign an AWS request.
- **Fix:** the page sends the signed-in session it already has; the function verifies it.

## Paid lookups behind an open URL

- **Lead:** several function URLs that call a paid data API.
- **What was read:** each returns ordinary, non-confidential data, but each call costs money.
- **Rating:** needs 🟠; gets 🟠 spends our money → **Medium**, sorted first inside Medium.
- **Who calls them:** hosted backend jobs using a plain HTTP fetch.
- **Fix:** each job moved to a signed SDK invoke first; only then was the URL set to require an AWS login.

## The API route that stayed open

- **Lead:** API Gateway routes with no authorizer and no API key, in front of the same functions.
- **What was read:** requiring AWS login on the function URL did not close the API route, which still invoked the function.
- **Fix:** the route the product calls now requires the signed-in session. A route the product does not call was set to AWS IAM.

## An edge function with platform auth turned off

- **Lead:** a Supabase edge function with `verify_jwt = false`. That is normal when the caller sends a server key rather than a user token.
- **What was read:** the function did not check the caller at all, and each call spent money on a paid API.
- **Rating:** needs 🟠; gets 🟠 → **Medium**.
- **Fix:** the function now requires the server key its one caller already sends. A call with no key stops before any paid work.

## A database function the website key could run

- **Lead:** an edge function checked a shared secret, then called a Postgres function with the server key.
- **What was read:** the Postgres function was `security definer`, returned customer rows, and was granted to `anon`. The public website key could call it directly through the REST API and skip the edge function entirely.
- **Rating:** needs 🔴 the website key; gets 🔴 personal data → **Critical**.
- **Fix:** the execute grant for `anon` and `authenticated` was revoked, after confirming the edge function still returned the same rows.

## A cross-cloud caller

- **Situation:** a Supabase edge function has no AWS role, so it cannot sign a request to a now-protected Lambda.
- **Fix:** each Lambda it calls got its own IAM user allowed to invoke only that function. The key was stored as a secret the edge function already reads. An existing user's keys (used for email) were not given this permission.
