# Calibration examples

Made-up cases in the shape of real ones, across different stacks. Use them to see what "a lead", "a finding" and "a rating" look like. Copy the reasoning, not the names. They are not a list of things to scan for, and your product may have none of them.

## A function anyone can call that returns personal data

- **Lead:** a serverless function with a public URL and no platform login (AWS `AuthType: NONE`, Cloud Run `allUsers`, Azure `authLevel: anonymous`).
- **Read:** the handler takes a customer id from the query string and returns the record, including the phone number. No token, signature or session check anywhere in it.
- **Rating:** needs 🟠 the URL; gets 🔴 personal data → **Critical**.
- **Callers:** a chat bot that already sends a token on every request.
- **Fix direction:** require that token in the function.

## A second entrance to the same code

- **Lead:** an API gateway route with no authorizer, in front of the function above.
- **Read:** the route still invokes the function, so locking the function's own URL would leave this open.
- **Rating:** same as the function: **Critical**, until both entrances check the caller.

## A document that shows what a client paid

- **Lead:** a public endpoint that builds a PDF quote from an order number.
- **Read:** no caller check; order numbers are sequential; the PDF includes the price.
- **Rating:** needs 🟠; gets 🔴 confidential business numbers, no personal data → **High**.
- **Callers:** the web dashboard, from the browser, which already has a signed-in session.

## Paid calls anyone can trigger

- **Lead:** an edge function with platform auth turned off (`verify_jwt = false`), which is normal when the caller sends a server key.
- **Read:** the function does not check the caller at all, and each call runs a paid data API.
- **Rating:** needs 🟠; gets 🟠 our money → **Medium**, sorted first inside Medium.
- **Callers:** one backend job, which already sends the server key.

## A database function the website key can run

- **Lead:** a server checks a shared secret, then calls a database function.
- **Read:** the function runs with elevated rights (`security definer`), returns customer rows, and is granted to the public role. The website key can call it directly and skip the server.
- **Rating:** needs 🔴 the website key; gets 🔴 personal data → **Critical**.

## Rules that mean "anyone"

- **Lead:** Firestore rules `allow read: if request.auth != null` on `users`.
- **Read:** email signup is open and anonymous sign-in is on, so "signed in" means anyone.
- **Rating:** needs 🔴 nothing; gets 🔴 personal data → **Critical**.

## A user who can make themselves admin

- **Lead:** an API route that updates the user's profile.
- **Read:** it saves every field in the request body, including `role`, and admin screens check `role` from that table.
- **Rating:** needs 🔴 a free account; gets 🔴 account control → **Critical**.

## A webhook that believes anyone

- **Lead:** a payment webhook route.
- **Read:** it marks orders paid from the request body and never verifies the provider's signature.
- **Rating:** needs 🟠 the route; gets 🔴 changes to orders (free goods, fake payouts) → **Critical** if it changes money or access, otherwise **High**.

## Not a finding

- **A public anon key in the website bundle**, where every table has row-level security limiting rows to their owner: the key is public by design, and the rules hold. Note it, don't file it.
- **A bucket marked public** that holds only the marketing site's images: 🟢 impact, **Low** at most.
- **An expired token in git history**, with the expiry read from its payload: **Low**.
