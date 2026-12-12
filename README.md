<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-night.png">
  <img alt="Is my startup secure? A read-only security check. Example findings: storage/contracts critical, fn/invoice-pdf high, api/lookup medium." src="docs/images/hero-sand.png">
</picture>

# is-my-startup-secure

**A free, read-only security check for startups with no security team.**

Your developer runs it inside an AI coding tool (Claude Code, Cursor, Codex, Antigravity and others). It reads your code, cloud settings and database rules, finds the doors a stranger could open, and writes a plain-English report of what to fix first.

It is a set of Markdown instructions. No scripts, no servers, no sign-up.

> **Not a penetration test.** A lot better than nothing.

---

## Who it's for

Founders and small teams who have never had a security review and know they should. Typical setups: Supabase or Firebase, a few serverless functions, a storage bucket, some webhooks, and keys that may have ended up in the wrong place.

## Is it safe to run?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/never-night.png">
  <img alt="It will never: change code or settings, try passwords or attack, read secret values, send anything to us." src="docs/images/never-sand.png" width="560">
</picture>

- **Read-only by instruction and by access.** The skill tells the AI tool never to change anything, and you give it read-only logins (an [example AWS policy](skills/is-my-startup-secure/assets/aws-read-only-policy.json) is included). Read the instructions yourself; they are short.
- **Secret values stay secret.** It does not open `.env` files and never copies a key, token or password into the report.
- **It asks instead of guessing.** Missing a repo or a login? It stops and asks. It never searches your whole disk.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/data-flow-night.png">
  <img alt="Where your data goes: this repo (just Markdown) to your AI coding tool, which reads your systems and writes the report in your repo. The model provider sees what the AI tool reads. We receive nothing." src="docs/images/data-flow-sand.png" width="560">
</picture>

**One honest caveat:** this repo sends nothing anywhere, but your AI coding tool works as it always does. It sends what it reads to its model provider under that tool's terms. Check your tool's data settings before running it on a client's systems.

## What it is, and what it isn't

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/is-and-isnt-night.png">
  <img alt="It is: a first check, read-only, free, plain English. It isn't: a pentest, an attack, an audit, a guarantee." src="docs/images/is-and-isnt-sand.png" width="560">
</picture>

Get a professional penetration test before you handle payments or health data at scale, before an enterprise customer's security review, or after a real incident.

## Before you run it

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/before-you-run-night.png">
  <img alt="Before you run it: a developer, an AI coding tool, every repo checked out, read-only cloud access, read-only database access." src="docs/images/before-you-run-sand.png" width="560">
</picture>

1. **A developer** who can read code and approve each step.
2. **An AI coding tool** that can follow a `SKILL.md` (see [Install](#install)).
3. **Every repo checked out**: website, app, backend, functions, infrastructure.
4. **Read-only cloud access**: a profile that can read functions, routes, bucket rules and roles, but not secret values (examples for [AWS](skills/is-my-startup-secure/assets/aws-read-only-policy.json) and [Google Cloud](skills/is-my-startup-secure/references/platforms/gcp.md#access)).
5. **Read-only database access**: enough to read tables, row-level security, grants and functions.

## Install

**Claude Code** (plugin):

```
/plugin marketplace add aproli90/is-my-startup-secure
/plugin install is-my-startup-secure@is-my-startup-secure
```

**Any tool that reads Agent Skills**: copy the folder `skills/is-my-startup-secure` into your tool's skills directory.

| Tool | Project folder | Personal folder |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.cursor/skills/` or `.agents/skills/` | `~/.cursor/skills/` |
| Antigravity | `.agent/skills/` | `~/.gemini/antigravity/skills/` |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` |

**Anything else** (Devin, Windsurf, an agent of your own): clone this repo next to your project and tell the agent *"Read `skills/is-my-startup-secure/SKILL.md` and follow it."*

Folder names change as tools evolve; [docs/install.md](docs/install.md) has more detail.

## Run it

Open your AI coding tool in your main repo and say:

> Run the is-my-startup-secure check on this project.

It will list what it needs, ask for anything missing, read every door, and save a new report to `security-reports/`. If your repo is public, keep that folder out of git until the doors are closed: the report is a map of what's open.

## How a check runs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-it-runs-night.png">
  <img alt="How a check runs: 01 list every system, 02 read every door, 03 rate what leaks, 04 write the report." src="docs/images/how-it-runs-sand.png" width="560">
</picture>

A public URL or a warning from a dashboard is only a lead. The check reads the code or policy behind it before rating anything, and lists anything it could not read as **not rated**.

## Reading the report

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reading-the-report-night.png">
  <img alt="How risky is it? Critical: personal data or private files. High: business secrets like prices. Medium: spends your money. Low: nothing useful." src="docs/images/reading-the-report-sand.png" width="560">
</picture>

Each finding answers two questions: *what does a stranger need?* and *what do they get?* Severity follows what they get. A hard-to-reach door that leaks phone numbers is still critical.

See a full example: [examples/sample-report.md](examples/sample-report.md) (a made-up company).

## Fixing what it finds

Fixing is a separate step, done only when you ask, and one caller at a time: prove the screen or job still works with the new check, then close the old door. The rules are in [closing-doors.md](skills/is-my-startup-secure/references/closing-doors.md).

## What it covers today

| Area | Checks |
|---|---|
| Code and git history | server keys in code or bundles, secrets in history, routes that trust the client |
| AWS | Lambda function URLs, API Gateway, S3, IAM roles, Cognito, security groups |
| Google Cloud | Cloud Run, Cloud Functions, API Gateway, Cloud Storage, IAM and service-account keys, Cloud SQL, firewall rules |
| Supabase / Postgres | row-level security, grants, policies, views, `security definer` functions, storage, edge functions |
| Firebase | Firestore, Realtime Database and Storage rules, Cloud Functions, auth |
| Web and serverless | Next.js, Vercel, Netlify, Cloudflare, webhooks, CORS, paid endpoints |

Missing your stack (Azure, Render, Fly, MongoDB…)? [Contributions welcome](CONTRIBUTING.md).

## License

[MIT](LICENSE). Provided as is, with no warranty. Running it does not make a product secure; it shows you where to look first.
