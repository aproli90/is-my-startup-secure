# Discover the stack and the access you need

The user may not know what a security review needs, and should not have to. Work out the stack, find out what you can already read, and ask once for the rest. This runs together with `coverage.md`: sections 1 and 2 happen before you ask anything, and section 4 goes into the same single message as the coverage map.

## 1. Read the stack from the code

In every repo you have, look for:

| Signal | Where | Tells you |
|---|---|---|
| Cloud SDKs | `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, `*.csproj` (`@aws-sdk/*`, `boto3`, `@google-cloud/*`, `firebase-admin`, `@azure/*`, `azure-*`) | Which clouds |
| Infrastructure as code | `*.tf`, `serverless.yml`, `template.yaml` (SAM), `cdk.json`, `pulumi.*`, `*.bicep`, `app.yaml`, `cloudbuild.yaml`, `fly.toml`, `render.yaml`, `vercel.json`, `netlify.toml`, `wrangler.toml` | Accounts, regions, functions, buckets, routes |
| Database clients and config | `@supabase/*`, `supabase/config.toml`, `prisma/schema.prisma`, `drizzle.config.*`, `mongoose`, `pg`, `mysql2`, `@planetscale/*`, `@neondatabase/*`, `redis`, `@aws-sdk/client-dynamodb`, `firebase.json`, `firestore.rules` | Which databases, and how the app reaches them |
| Auth providers | Clerk, Auth0, Cognito, Firebase Auth, Supabase Auth, NextAuth/Auth.js, Keycloak | Where identity and roles live |
| Outside services | Stripe, Razorpay, Twilio, SendGrid, Resend, OpenAI, Anthropic, maps, data APIs | Webhooks to check, calls that cost money |
| Env variable **names** | `.env.example`, `.env.sample`, CI config, IaC, code that reads `process.env.X` / `os.environ["X"]` | More systems (`DATABASE_URL`, `S3_BUCKET`, `GCP_PROJECT`) |

Names are enough; never open a real env file.

## 2. Probe what this machine can already read

Run only commands that show identity or list things. Stop at the first error and note it; do not try to fix logins yourself.

| Platform | Signed in? | Can it read? (one harmless list from a service this product uses) |
|---|---|---|
| AWS | `aws sts get-caller-identity` (try profiles from `aws configure list-profiles`) | e.g. `aws s3api list-buckets`, `aws lambda list-functions --max-items 1` |
| Google Cloud | `gcloud auth list`, `gcloud config list` | e.g. `gcloud run services list --limit 1` |
| Azure | `az account show` | e.g. `az resource list --query "[0].name"` |
| Supabase | `supabase projects list`, or a connected Supabase MCP server | `select 1` through a read-only connection |
| Firebase | `firebase projects:list` | `firebase use` |
| Vercel / Netlify / Cloudflare | `vercel whoami`, `netlify status`, `wrangler whoami` | list projects |
| Any database | a read-only connection the user gives you, or a database MCP server | `select 1` or the database's ping |
| GitHub | `gh auth status` | `gh repo view` |

Also note which MCP servers are connected in this session and whether they have a read-only mode.

## 3. Work out what is missing

Compare what the review needs (the door types in `universal.md`) with what the probe could read. Typical gaps: a cloud account or region seen in code but not reachable; a login that lists functions but cannot read bucket policies or IAM; a database you cannot connect to; a repo referenced but not checked out.

## 4. Ask once, with exact steps

This is part D of the single message in `coverage.md`. Write it so a developer can act on it without security knowledge:

1. **What you can already read**, in one line.
2. **What you need, read-only, with the exact steps for their platform:**
   - AWS: an IAM user or role with `assets/aws-read-only-policy.json`, as a named CLI profile.
   - Google Cloud: **Security Reviewer** and **Viewer** on each project (`gcloud projects add-iam-policy-binding <project> --member=<who> --role=roles/iam.securityReviewer`, then the same with `roles/viewer`).
   - Azure: **Reader** and **Security Reader** on each subscription (`az role assignment create --assignee <who> --role Reader --scope /subscriptions/<id>`, then the same with `"Security Reader"`). No Storage Blob Data roles are needed.
   - Supabase or Postgres: a read-only database role, or a Supabase MCP server started in read-only mode (`platforms/databases.md` § Read-only access to ask for).
   - Other databases: the read-only user listed for it in `platforms/databases.md`.
   - Hosts (Vercel, Netlify, Cloudflare): a CLI login with view access to the project.
   - Repos: which ones to check out, and where.
3. **What you will never need:** secret values, write access, production passwords. Say this plainly; it builds trust.
4. **What happens if they skip one:** that system is listed as "not opened", and you say what that leaves unchecked.
