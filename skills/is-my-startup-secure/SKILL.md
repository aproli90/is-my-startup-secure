---
name: is-my-startup-secure
description: Read-only security review of a startup's own product. Use when someone asks whether their app, startup or client project is secure, wants a security audit or review, wants to find exposed endpoints, open buckets, leaked keys, missing auth or database access rules, or wants a plain-English vulnerability report. Reads code and cloud settings, changes nothing.
---

# Is my startup secure?

A product has doors: a website, an API, a database, a file store, a webhook, a cloud function. This skill finds which of those doors a stranger can use, what they get if they do, and writes that down so a founder who does not know security terms can act on it.

This is a structured first check, not a penetration test. Say so in the report.

## The rules that never bend

1. **Read only.** Do not try passwords, send attack traffic to a live site, rotate or delete a key, or change code, a migration, a grant, a policy, a bucket, a function or a setting. Closing a door is a separate task, done only when the user asks, with `references/closing-doors.md`.
2. **No secret values.** Do not open a gitignored env file (`.env`, `.env.local` and the like). Say it exists and that it is gitignored. Do not call an API that returns secret values. Never put a secret value, token, webhook URL or proxy URL in the report. File names and key names are fine.
3. **Ask, do not hunt.** If a repo, database or cloud account is missing or cannot be opened, ask the user. Do not search the whole disk. Do not clone anything unless the user says yes.
4. **A lead is not a finding.** A public URL, an open-looking setting or an advisor warning is a lead. Rate it only after reading the handler, policy, grant or function body behind it. If you could not read it, list the door as **not rated**. The top of a file is not enough when the check sits further down.
5. **Judge fresh.** Each run writes a new report and never overwrites one. Do not open an older report, a fix list or an earlier conversation to decide what is wrong, what is safe, or which ID to reuse.

## Before you start

Confirm these with the user, briefly, and stop to ask for anything missing:

- **Who is running this.** A developer who can approve each step. If the user is not technical, say they need a developer and stop.
- **Every repo**, checked out locally: website, app, backend, functions, infrastructure. A repo that is not checked out still goes on the inventory as "not opened".
- **Read-only cloud access** for each cloud account and region the product uses. See `assets/aws-read-only-policy.json` for an AWS example; for Google Cloud, Security Reviewer plus Viewer (details in `references/platforms/gcp.md`). The access must be able to read functions and their URLs, API routes and authorizers, bucket policies and public-access settings, roles, security groups, and secret *names*. It must not need secret values.
- **Database access** that can read schemas, row-level security policies, grants and function bodies. For Supabase or Postgres, a read-only connection or an MCP server in read-only mode.
- **What counts as confidential here.** Start from the default data classes in `references/rating.md` and ask the user to add anything specific to their product (health records, payment details, children's data, source code, contracts).

## How a check runs

1. **Inventory.** Follow `references/inventory.md`. List every system: repos, databases, cloud accounts and regions, file stores, outside hosts the app calls. Then scan the code you opened for more of the same (another repo, database id, region, bucket name) and add those systems. Say which items you could not open.
2. **Read each door.** Walk the inventory. For each platform the project uses, load its reference and follow it:
   - AWS: `references/platforms/aws.md`
   - Google Cloud (Cloud Run, Cloud Functions, Cloud Storage, Cloud SQL): `references/platforms/gcp.md`
   - Supabase or plain Postgres: `references/platforms/supabase.md`
   - Firebase: `references/platforms/firebase.md`
   - Vercel, Netlify, Cloudflare, Next.js, webhooks and front-end bundles: `references/platforms/web-and-serverless.md`
   - Code and git history, for every repo: `references/code.md`
   Skip what the project does not have. For a platform with no reference file, apply the same questions by hand and say so in the report.
3. **Record each door.** For every door, write down: what a stranger must already have, what they receive, what they can change, whether the call spends the company's money, and which product caller uses that door (which screen, job or service). Find the caller before you write any fix.
4. **Rate.** Use `references/rating.md`. Severity follows impact, not how hard the door is to open.
5. **Write the report.** Use `references/report-format.md` exactly. Save it as a new file, for example `security-reports/security-report-YYYY-MM-DD.md` in the main repo, without overwriting an older one. The report is a map of open doors: if the repo is public, or shared beyond the team, tell the user to keep the report out of git (add `security-reports/` to `.gitignore`) until the doors are closed. Tell the user where it is and summarise the top three findings in plain words.

Use `references/examples.md` to calibrate what a real finding and a real fix look like. Copy the test, not the names.

## What to say at the end

- The number of doors read, how many were not rated and why, and the count per severity.
- The single most important fix, in one sentence a founder understands.
- That closing doors is a separate step, done one caller at a time, and only if they ask.
- That this is not a penetration test, and when a professional test is worth paying for (before handling payments or health data at scale, before an enterprise security review, after a real incident).
