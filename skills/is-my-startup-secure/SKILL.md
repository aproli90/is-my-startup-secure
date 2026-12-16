---
name: is-my-startup-secure
description: Read-only security review of a startup's own product, on any stack. Use when someone asks whether their app, startup or client project is secure, wants a security audit or review, wants to find exposed endpoints, open buckets or databases, leaked keys, missing auth or access rules, or wants a plain-English vulnerability report. Works out what access it needs, asks for it, reads code and cloud settings, changes nothing.
---

# Is my startup secure?

A product has doors: a website, an API, a database, a file store, a webhook, a cloud function. This skill finds which of those doors a stranger can use, what they get if they do, and writes that down so a founder who does not know security terms can act on it.

It works on any stack. The method in `references/universal.md` applies to every cloud, database and framework; platform guides add exact commands where they exist.

This is a structured first check, not a penetration test. Say so in the report.

## The rules that never bend

1. **Only systems the user owns or may review.** If the systems belong to someone else (a client, an employer), confirm the user has permission before you start, and note it in the report.
2. **Read only.** Do not try passwords, send attack traffic to a live site, rotate or delete a key, or change code, a migration, a grant, a policy, a bucket, a function or a setting. If a connected tool can write, use only its read tools. Fixing is a separate task, done only when the user asks (`references/closing-doors.md`).
3. **No secret values.** Do not open gitignored env files (`.env`, `.env.local` and the like); say they exist. Do not run commands that print secret values. Never put a secret, token, signed link, webhook URL or personal data in the report; names of files and keys are fine.
4. **Find first, ask only about gaps, then review.** Never assume the workspace holds the whole product, and never make the user write out what you could have found yourself. Read no door until the user confirms the coverage map. Do not search the whole disk, and do not clone anything without a yes.
5. **A lead is not a finding.** A public URL, an open-looking setting or an advisor warning is a lead. Rate it only after reading the handler, policy, grant or function body behind it, all the way through. If you could not read it, list the door as **not rated**.
6. **Judge fresh.** Each review run writes a new report and never overwrites an older one. Do not use an older report, fix list or conversation to decide what is wrong, what is safe, or which ID to reuse.

## How a check runs

### 1. Find, then confirm coverage

Follow `references/coverage.md` (what the product is made of) and `references/discover-access.md` (the stack and the access you need). Gather everything you can silently, then send the user **one** short message: the pre-filled coverage map, numbered questions only about gaps, one catch-all checklist, the read-only access still missing, and which data counts as confidential. Wait. Start the review only when the user confirms the map is complete.

### 2. Inventory

Fill in `references/inventory.md` for every row of the confirmed map: what was read, at which commit, with which login.

### 3. Read each door

Walk every system with `references/universal.md`: nine kinds of door, and five questions for each door you find. Load the guide for each platform the product uses:

- Code and git history (every repo): `references/code.md`
- AWS: `references/platforms/aws.md`
- Google Cloud: `references/platforms/gcp.md`
- Azure: `references/platforms/azure.md`
- Supabase or any Postgres: `references/platforms/supabase.md`
- Other databases (MySQL, MongoDB, DynamoDB, Redis, search and vector stores): `references/platforms/databases.md`
- Firebase: `references/platforms/firebase.md`
- Web frameworks, serverless hosts and webhooks: `references/platforms/web-and-serverless.md`

For a platform with no guide, follow `universal.md` § "A platform with no guide".

### 4. Rate

Rate each door with `references/rating.md`. `references/examples.md` shows worked findings on popular platforms (AWS, Supabase, Firebase, Stripe, MongoDB and others) for calibration; they are not the scope of the review.

### 5. Write the report

Use `references/report-format.md`. Save it as a new file, for example `security-reports/security-report-YYYY-MM-DD.md` in the main repo. The report is a map of open doors: if the repo is public or shared beyond the team, tell the user to add `security-reports/` to `.gitignore` until the doors are closed.

## What to say at the end

- How much of the product was covered, and what was left out.
- Doors read, doors not rated and why, and the count per severity.
- The single most important fix, in one sentence a founder understands.
- Which access was missing, and what checking it would add.
- That fixing is a separate step, done only if they ask, and planned so nothing breaks (`references/closing-doors.md`).
- That this is not a penetration test, and when a professional test is worth paying for: before handling payments or health data at scale, before an enterprise security review, after a real incident.
