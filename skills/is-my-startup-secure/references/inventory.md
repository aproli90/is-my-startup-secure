# Inventory

The inventory is the list of every system the product uses. A door you never listed is a door you never checked, so this step comes first and is written into the report.

## What goes on the list

| Kind | Examples | Record |
|---|---|---|
| Repos | website, mobile app, backend, functions, infrastructure-as-code, admin tools | name, local path, commit you read, or "not checked out" |
| Databases | Supabase project, RDS instance, Firestore, PlanetScale, MongoDB Atlas | project or instance id, which access you used, or "not opened" |
| Cloud accounts | AWS account and regions, GCP project, Azure subscription | account id, regions, the profile or login name you used |
| Hosting | Vercel, Netlify, Cloudflare, Render, Fly | project name, which repo deploys there |
| File stores | S3 buckets, Supabase Storage buckets, Firebase Storage, R2 | bucket name, which screens read or write it |
| Outside hosts | payment provider, email, SMS, maps, AI APIs, paid data lookups | host name, which code calls it, whether each call costs money |
| Webhooks | payment, auth, chat, form providers calling in | route, which provider calls it |

## How to fill it

1. Ask the user for the list. Founders often know the systems by product name ("the admin panel", "the WhatsApp bot"); ask which repo and which cloud each one lives in.
2. Open what you were given. Then look in the code you opened for more of the same: another repo name in a package file or CI config, another database id or project ref, another region in a template or SDK call, a bucket name, an outside host. Add each system you find. Add the system only; do not go and open it without asking.
3. A repo that is not checked out on this machine, or a repo with no local env file, still belongs on the list.
4. If a name is missing or ambiguous, ask. Do not search the whole disk and do not clone unless the user says yes.

## What to record about the run itself

Put these at the top of the report:

- The commit hash of each repo you read.
- Each cloud account and region, and the profile or login name actually used.
- Each database you opened, and how (read-only connection, MCP server in read-only mode, dashboard export).
- Every inventory item you could not open, and why.

## Access you need, and access you must not use

- Cloud: a login that can **read** functions and their URLs, API routes and authorizers, bucket policies and public-access settings, the role on each function, security groups, and secret **names**. It must not need to read secret values. Any profile name is fine.
- Database: enough to read schemas, row-level security, policies, grants and function bodies. No write access.
- If a tool you have could change something (an MCP server with write tools, an admin CLI), do not use those tools during a review.
