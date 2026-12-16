---
name: is-my-startup-secure
description: Read-only security review of a startup's own product, on any stack. Use when someone asks whether their app, startup or client project is secure, wants a security audit or review, wants to find exposed endpoints, open buckets or databases, leaked keys, missing auth or access rules, or wants a plain-English vulnerability report. Works out what access it needs, asks for it, reads code and cloud settings, changes nothing.
---

# Is my startup secure?

A product has doors: a website, an API, a database, a file store, a webhook, a cloud function. This skill finds which of those doors a stranger can use, what they get if they do, and writes that down so a founder who does not know security terms can act on it.

It works on any stack. The method in `references/universal.md` applies to every cloud, database and framework. Platform guides add exact commands where they exist; where they don't, you derive the same checks yourself.

This is a structured first check, not a penetration test. Say so in the report.

## The rules that never bend

0. **Only systems the user owns or may review.** If the user says the systems belong to someone else (a client, an employer, a third party), confirm they have permission before you start, and note it in the report.

1. **Read only.** Do not try passwords, send attack traffic to a live site, rotate or delete a key, or change code, a migration, a grant, a policy, a bucket, a function or a setting. Closing a door is a separate task, done only when the user asks, with `references/closing-doors.md`.
2. **No secret values.** Do not open a gitignored env file (`.env`, `.env.local` and the like). Say it exists and that it is gitignored. Do not run a command that prints secret values. Never put a secret value, token, webhook URL or proxy URL in the report. File names and key names are fine.
3. **Find first, then confirm coverage, then review.** Never assume the workspace holds the whole product. Gather what you can yourself, show it, and ask only about the gaps; read no door until the user confirms the map. Do not expect the user to know what a security review needs: ask for exactly what is missing, with copy-paste steps. Never search the whole disk, and do not clone anything unless the user says yes.
4. **A lead is not a finding.** A public URL, an open-looking setting or an advisor warning is a lead. Rate it only after reading the handler, policy, grant or function body behind it. If you could not read it, list the door as **not rated**. The top of a file is not enough when the check sits further down.
5. **Judge fresh.** Each run writes a new report and never overwrites one. Do not open an older report, a fix list or an earlier conversation to decide what is wrong, what is safe, or which ID to reuse.

## How a check runs

### 1. Find what you can, then confirm coverage (a gate: nothing is reviewed before this is done)

Follow `references/coverage.md`, with the probing in `references/discover-access.md`. Never assume the folder you were opened in is the whole product, and never make the user write out what you could have found yourself.

- **Find first, silently.** Read the code in the workspace (remotes, CI, deploy config, infrastructure templates, SDKs, API URLs, env variable names) and list what any already-signed-in cloud, hosting or database tool can see. Note anything deployed that has no matching repo.
- **Then send one short message** the user can answer on a phone:
  - the coverage map you built (part of the product → code → where it runs → data → status), pre-filled;
  - numbered questions only about the gaps you found, each answerable with a word or a name;
  - one catch-all checklist for what code rarely shows (admin panels, bots, no-code tools, other accounts, old versions, agency-built parts);
  - the read-only access still missing, with exact steps for their platform, and what you will **never** need (secret values, write access).
- Ask which data is confidential for this product, offering the defaults in `references/rating.md` for a yes.

Wait for the answers. Start the review only when the user confirms the map is complete. If they go ahead with gaps, record them and say in the report how much of the product was covered. If later access reveals more deployed things, add them and check with the user in one line.

### 2. Inventory

Follow `references/inventory.md`. Record every system, the commit of each repo, each cloud account and region, the login actually used, and each database opened.

### 3. Read each door

Walk the inventory with the door-by-door method in `references/universal.md`. For each kind of door it lists, find that door on this product's platforms and read what is behind it.

Where a guide exists, load it for exact commands:

- Code and git history (every repo): `references/code.md`
- AWS: `references/platforms/aws.md`
- Google Cloud: `references/platforms/gcp.md`
- Azure: `references/platforms/azure.md`
- Supabase or Postgres: `references/platforms/supabase.md`
- Other databases (MySQL, MongoDB, DynamoDB, Redis, PlanetScale, Neon and others): `references/platforms/databases.md`
- Firebase: `references/platforms/firebase.md`
- Web frameworks, serverless hosts and webhooks: `references/platforms/web-and-serverless.md`

For a platform with no guide, use `references/universal.md` § "A platform with no guide": find that platform's read-only commands for the same questions, run only commands that list or describe, and say in the report which checks you derived.

### 4. Record and rate

For every door, write down: what a stranger must already have, what they receive, what they can change, whether the call spends the company's money, and which product caller uses that door (which screen, job or service). Find the caller before you write any fix. Rate with `references/rating.md`. Severity follows impact, not how hard the door is to open.

### 5. Write the report

Use `references/report-format.md` exactly. Save it as a new file, for example `security-reports/security-report-YYYY-MM-DD.md` in the main repo, without overwriting an older one. The report is a map of open doors: if the repo is public, or shared beyond the team, tell the user to keep it out of git (add `security-reports/` to `.gitignore`) until the doors are closed.

Use `references/examples.md` to calibrate what a real finding and a real fix look like. Copy the test, not the names.

## What to say at the end

- How much of the product was covered, from the confirmed coverage map, and what was left out.
- The number of doors read, how many were not rated and why, and the count per severity.
- The single most important fix, in one sentence a founder understands.
- Which access was missing, and what checking it would add.
- That closing doors is a separate step, done only if they ask, with `references/closing-doors.md`: find every caller, plan tests and a rollback, move callers one at a time, warn before blocking, then watch.
- That this is not a penetration test, and when a professional test is worth paying for (before handling payments or health data at scale, before an enterprise security review, after a real incident).
