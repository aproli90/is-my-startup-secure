<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-night.png">
  <img alt="Is my startup secure? A read-only security check. Example findings: storage/contracts critical, fn/invoice-pdf high, api/lookup medium." src="docs/images/hero-sand.png">
</picture>

# is-my-startup-secure

**A free, read-only security check for startups with no security team.**

Your developer runs it inside an AI coding tool (Claude Code, Cursor, Codex, Antigravity and others). It reads your code, cloud settings and database rules, finds the doors a stranger could open, and writes a plain-English report of what to fix first.

It is a set of Markdown instructions. No scripts, no servers, no sign-up.

> **Not a penetration test.** A lot better than nothing.
>
> Only run it on systems you own, or have written permission to review.

**Status: v0.1, early.** The core method and the AWS and Supabase checks come from a real client review. The Google Cloud, Azure and other-database guides are new and haven't been through a real review yet. If something trips, please [open an issue](https://github.com/aproli90/is-my-startup-secure/issues).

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
  <img alt="Before you run it: a developer, an AI coding tool, your repos on one machine. It works out the access it needs and asks for it." src="docs/images/before-you-run-sand.png" width="560">
</picture>

You need **a developer**, **an AI coding tool** and **your repos checked out**. That's it.

You don't need to know what a security review requires. The check reads your code to work out your stack (clouds, databases, file stores, auth, outside services), tests what it can already read, and then sends one message listing exactly what's missing, with copy-paste steps to grant **read-only** access on your platform. It never asks for secret values or write access. Anything you choose not to grant is listed in the report as "not checked".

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

It first finds what it can on its own (your repos, where they deploy, any cloud logins already on the machine) and shows you a pre-filled map of your product. You just confirm it, answer a few short questions about the gaps, and grant any read-only access it still needs. Then it reads every door and saves a new report to `security-reports/`. If your repo is public, keep that folder out of git until the doors are closed: the report is a map of what's open.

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

Fixing is a separate step, done only when you ask, one door at a time, and built around not breaking anything:

1. **Find every caller** of the door: in the code, in a week or a month of logs, and by asking about old app versions, partners, no-code tools and rare jobs.
2. **Plan first:** a success test for each caller, a failure test for strangers, and a rollback that takes minutes.
3. **Move each caller** to the new check, one at a time, testing as you go.
4. **Warn, then block:** log calls that skip the check for a full cycle, then block once only strangers are left.
5. **Watch** errors, jobs and the support inbox, and record the before-and-after results.

The full method is in [closing-doors.md](skills/is-my-startup-secure/references/closing-doors.md).

## Works on any stack

The method is the same everywhere: every product has the same kinds of doors (public functions and APIs, databases, file stores, sign-up and roles, secrets, network, webhooks, paid API calls, admin tools). The check walks all of them on whatever you run.

For common platforms it has detailed guides with exact read-only commands:

| Area | Detailed guide |
|---|---|
| Any repo | secrets in code, bundles and git history; routes that trust the browser |
| Clouds | AWS · Google Cloud · Azure |
| Databases | Supabase / any Postgres · MySQL / MariaDB / PlanetScale · MongoDB · DynamoDB · Redis · vector and search stores |
| Backends | Firebase |
| Hosts and frameworks | Next.js · Vercel · Netlify · Cloudflare · webhooks |

On anything else (DigitalOcean, Render, Fly, Railway, Oracle Cloud, a self-hosted server, a database not listed), it maps the same door types to that platform, uses only commands that list or describe settings, and says in the report which checks it worked out itself. A guide for your stack makes that faster and sharper: [contributions welcome](CONTRIBUTING.md).

## License

[MIT](LICENSE). Provided as is, with no warranty. Running it does not make a product secure; it shows you where to look first.
