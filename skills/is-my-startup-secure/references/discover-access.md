# Discover the stack and the access you need

This runs together with `coverage.md`: sections 1 and 2 here are part of finding what you can before asking anything, and section 4 goes into the same single message as the coverage map, so the user answers once.

The user may not know what a security review needs, and should not have to. Your job: work out the stack, find out what you can already read, and ask once, clearly, for the rest.

## 1. Read the stack from the code

In every repo you were opened in, look for:

| Signal | Where | Tells you |
|---|---|---|
| Cloud SDKs | `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, `*.csproj` (`@aws-sdk/*`, `boto3`, `@google-cloud/*`, `firebase-admin`, `@azure/*`, `azure-*`) | Which clouds |
| Infrastructure as code | `*.tf`, `serverless.yml`, `template.yaml` (SAM), `cdk.json`, `pulumi.*`, `*.bicep`, `azuredeploy.json`, `app.yaml`, `cloudbuild.yaml`, `fly.toml`, `render.yaml`, `vercel.json`, `netlify.toml`, `wrangler.toml` | Accounts, regions, functions, buckets, routes |
| Database clients and config | `@supabase/*`, `supabase/config.toml`, `prisma/schema.prisma`, `drizzle.config.*`, `knexfile.*`, `mongoose`, `pg`, `mysql2`, `@planetscale/*`, `@neondatabase/*`, `redis`, `ioredis`, `@aws-sdk/client-dynamodb`, `firebase.json`, `firestore.rules` | Which databases, and how the app reaches them |
| Auth providers | Clerk, Auth0, Cognito, Firebase Auth, Supabase Auth, NextAuth/Auth.js, Lucia, Keycloak | Where identity and roles live |
| Outside services | Stripe, Razorpay, Twilio, SendGrid, Resend, OpenAI, Anthropic, maps, data APIs | Webhooks to check, calls that cost money |
| Env variable **names** | `.env.example`, `.env.sample`, CI config, IaC, code that reads `process.env.X` / `os.environ["X"]` | More systems (`DATABASE_URL`, `S3_BUCKET`, `GCP_PROJECT`, `AZURE_STORAGE_ACCOUNT`) |
| Other repos | git submodules, CI that checks out other repos, API base URLs, mobile app configs | Repos to ask for |

Never open a gitignored env file to find these. Names from example files, CI and code are enough.

## 2. Probe what this machine can already read

Run only commands that show identity or list things. Stop at the first error and note it; do not try to fix logins yourself.

| Platform | Is the tool here and signed in? | Can it read what we need? (one harmless list) |
|---|---|---|
| AWS | `aws sts get-caller-identity` (try `--profile` names from `aws configure list-profiles`) | `aws lambda list-functions --max-items 1` |
| Google Cloud | `gcloud auth list`, `gcloud config list` | `gcloud run services list --limit 1` |
| Azure | `az account show` | `az functionapp list --query "[0].name"` |
| Supabase | `supabase projects list`, or a connected Supabase MCP server | a `select 1` through a read-only connection |
| Firebase | `firebase projects:list` | `firebase use` |
| Vercel / Netlify / Cloudflare | `vercel whoami`, `netlify status`, `wrangler whoami` | list projects |
| Any database | a read-only connection string the user gives you, or a database MCP server | `select 1` (or the database's ping) |
| GitHub | `gh auth status` | `gh repo view` |

Also check which MCP servers are connected in this session, and whether they offer a read-only mode. If a connected tool can write (run SQL, deploy, change settings), use only its read tools during the review.

## 3. Work out what is missing

For each platform in the stack, compare what you need (`universal.md` lists the door types) with what the probe could read. Typical gaps:

- a cloud account or region seen in IaC but not reachable,
- a login that can list functions but not read bucket policies or IAM,
- a database you know exists but cannot connect to,
- a repo referenced in code but not checked out.

## 4. Ask once, with exact steps

This is Part C of the single message in `coverage.md`. Don't repeat the stack back at length; the coverage map already shows it. Write it so a developer can act on it without security knowledge:

1. **What you can already read** — one line, so they don't redo it.
2. **What you need, and the exact steps to grant it, read-only** — for their platform:
   - AWS: an IAM user or role with `assets/aws-read-only-policy.json`, as a named CLI profile.
   - Google Cloud: a principal with **Security Reviewer** and **Viewer** on each project (`gcloud projects add-iam-policy-binding <project> --member=<who> --role=roles/iam.securityReviewer`, and the same with `roles/viewer`).
   - Azure: **Reader** plus **Security Reader** on each subscription (`az role assignment create --assignee <who> --role Reader --scope /subscriptions/<id>`, and the same with `"Security Reader"`). Do not ask for Storage Blob Data roles: container settings are read through the management plane (see `platforms/azure.md`).
   - Supabase or Postgres: a read-only database role (see `platforms/databases.md` § Read-only access to ask for), or a Supabase MCP server started in read-only mode.
   - Other databases: the read-only user described for that database in `platforms/databases.md`.
   - Hosts (Vercel, Netlify, Cloudflare): a CLI login with view access to the project.
   - Repos: the clone URLs you need, and where to check them out.
3. **What you will never need** — secret values, write access, production passwords. Say this plainly; it builds trust.
4. **What happens if they skip one** — that system goes in the report as "not opened", and you say what that leaves unchecked.

Then wait. Do not start reading doors until the user has answered or said to go ahead with what you have. When read access arrives, list what each cloud account actually runs and compare it with the coverage map: anything deployed that is not on the map goes back to the user before the review starts.
