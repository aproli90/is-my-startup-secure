# The universal method: every door, on any stack

Every product, whatever it runs on, has the same nine kinds of doors. Clouds and databases only change the commands you use to see them. Walk this list for every system in the inventory; platform guides give exact commands.

For each door, answer the same five questions:

1. **What must a stranger already have** to use it? (nothing, the public website key, a URL, a long random link, a secret)
2. **What do they get?** (rows, files, a page, nothing)
3. **What can they change?**
4. **Does each call spend money?**
5. **Which product callers use it?** (the screens, bots, jobs, services or partners that must keep working; needed before any fix is suggested)

Then rate it with `rating.md`.

## 1. Public compute: functions, containers, API routes

Serverless functions and their URLs, containers and app services, API gateways, framework API routes and server actions, edge workers.

- **Lead:** anything reachable from the internet without the platform's own login (an "anonymous", "public", `allUsers`, `NONE` or `verify_jwt = false` setting, or no gateway authorizer).
- **Read:** the handler. Does it check a session, token, signature or shared secret before it reads data, changes data, or calls a paid API? Does it trust a user id, role or price from the request?
- **Remember:** locking one entrance (a function URL) does not lock another (a gateway route, a direct container URL) to the same code.

## 2. Databases

Relational, document, key-value, vector, search and cache stores.

- **Who can connect from where?** Network rules that allow `0.0.0.0/0` or "any IP", public endpoints, no TLS requirement.
- **Which credentials ship to clients?** A database key or connection string in a browser bundle or mobile app is the door. For backends-as-a-service (Supabase, Firebase, Appwrite, PocketBase, Hasura, Convex), the public key is shipped by design: then the question is what the **access rules** let it do.
- **Per-row and per-collection rules.** Row-level security, security rules, permissions: does a normal or anonymous user see only their own rows?
- **Functions and views** that run with elevated rights and can be called by the public role.
- **Default or shared admin users**, and database users with more rights than the app needs.

## 3. File stores

Buckets and containers (S3, Cloud Storage, Azure Blob, R2, Supabase Storage, Firebase Storage, Backblaze, uploads folders on a server).

- Can anyone **list** the store? Can anyone **read** an object if they know or guess its name? Can anyone **write**?
- What does it hold? Look at object names and the code that writes them. Never download customer files.

## 4. Identity and roles

Auth providers, user tables, cloud IAM.

- Can a new user set their own role, plan, tenant or staff flag at signup or through a profile update?
- Are roles stored where only the server can write them?
- Is signup open to anyone, and are anonymous sign-ins on? If so, "any signed-in user" means "anyone".
- Cloud identities: anything granted to everyone (`allUsers`, `*`, anonymous identities), long-lived keys, roles much wider than their job.

## 5. Secrets

- In code, git history, built bundles, mobile apps, CI logs, deployed packages, container images.
- Secret **names** in the cloud's secret store are fine to list; values are never read.
- A key that is public by design (a publishable or anon key, a web SDK config) is not a secret. Its risk is what the rules let it do.

## 6. Network

- Firewall or security-group rules open to the world on anything other than the website's 80 and 443.
- Admin panels, dashboards, databases, caches and queues on public addresses.

## 7. Webhooks and inbound integrations

- Every route an outside service calls: does it verify the sender's signature or a shared secret before trusting the body?
- What can a faked event do? (mark an order paid, create a user, trigger a payout)

## 8. Calls that spend money

- Any public route that calls a paid API (AI models, SMS, email, maps, data lookups) without a caller check or rate limit. A stranger can run up the bill in a loop.

## 9. Admin and internal tools

- Admin screens protected only in the front end; internal tools on public URLs; staging or preview deployments connected to production data.

## A platform with no guide

When the product uses something no platform guide covers (Azure services not listed, DigitalOcean, Hetzner, Render, Fly, Railway, Oracle, Alibaba, a self-hosted server, a database not listed):

1. Map each door type above to that platform's service names. Use the platform's own documentation and CLI help (`<cli> --help`, `<cli> <service> --help`).
2. Use only commands that **list, describe, show or get settings**. Never `create`, `update`, `delete`, `set`, `put`, `apply`, `deploy`, `exec`, `ssh`, `connect` with write rights, or anything that prints secret values.
3. If you are unsure whether a command changes anything, do not run it. Read the setting in the web console with the user instead, or list the door as not rated.
4. In the report, say which checks you derived and from what, so the next reviewer can check your reasoning.
5. If the platform turns up often, suggest the user contribute a guide (see CONTRIBUTING.md in the repo).
