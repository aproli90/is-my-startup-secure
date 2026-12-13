# Confirm coverage before reviewing anything

A review is only as good as what it covers. Never assume the folder you were opened in is the whole product. Most startups have more than one repo, at least one thing deployed that nobody remembers, and something built outside code entirely. This step builds a coverage map, checks it against evidence, and gets the user to confirm it. **No door is read until the map is confirmed.**

## 1. Ask what the product is made of

Ask the user these in one short message, in plain words. A founder should be able to answer most of them; a developer the rest.

1. **Every way customers or staff use the product:** website, web app, mobile apps (iOS, Android), admin or internal dashboard, chat or WhatsApp bots, browser extensions, public API or SDK, partner integrations, landing pages, docs sites.
2. **Everything that runs without a screen:** backend services, cloud functions, scheduled jobs, queues and workers, webhooks you receive, data pipelines, AI agents.
3. **Where code lives:** every repo (and which GitHub, GitLab or Bitbucket organisation), plus code that lives only in the cloud console, a notebook, or one developer's laptop.
4. **Things built without code:** Zapier, Make, n8n, Retool, Bubble, Webflow, Airtable, Google Apps Script, Supabase or Firebase dashboards edited by hand.
5. **Where it runs and stores data:** every cloud account or project, hosting provider, database, file store, and the regions used.
6. **Environments:** production, staging, preview, old versions still running, and whether any non-production environment uses production data.
7. **Old or retired things:** a previous version of the app, a pilot for one client, a hackathon project, a domain you stopped using. Old doors are often the open ones.
8. **People and vendors:** an agency or freelancer who built part of it and may hold code or access.

## 2. Check the answers against evidence

Do not rely on the answers alone. Cross-check them, read-only, and add anything you find:

| Evidence | Where to look | What it reveals |
|---|---|---|
| Other repos | git submodules, CI workflows that check out or deploy other repos, package names from a private registry, imports of internal packages | Repos not mentioned |
| Other services | API base URLs, `fetch`/HTTP client targets, env variable **names** like `*_API_URL`, `*_SERVICE_URL`, OpenAPI specs, mobile app config | Backends and outside hosts |
| Deploy targets | CI deploy steps, IaC, `vercel.json`, `netlify.toml`, `fly.toml`, `app.yaml`, `serverless.yml`, Dockerfiles | Where code runs |
| Cloud inventory | Once read access exists: the list of functions, services, buckets and databases in each account and region | Deployed things with **no repo** in the workspace |
| Domains | Domains and subdomains in code, emails, CORS settings, OAuth redirect URLs | Sites and apps not mentioned |
| Git organisation | `gh repo list <org>` (or the GitLab/Bitbucket equivalent), only if the user agrees | Repos nobody listed |

The most important cross-check: **every deployed thing should map to source you can read, and every repo should map to something deployed or retired.** A cloud function, container or bucket with no matching repo is a coverage gap: ask where its code lives. If nobody knows, its deployed code is the source (read it from the cloud read-only, as `code.md` describes) and say so in the report.

## 3. Show the coverage map and get confirmation

Write the map as a short table and ask the user to confirm it is complete, or to add what is missing:

| Part of the product | Code | Runs on | Data | Status |
|---|---|---|---|---|
| Customer web app | `acme-web` (checked out) | Vercel | Supabase `acme-prod` | ready |
| Mobile app | `acme-mobile` | App stores | same | **repo not checked out** |
| Admin dashboard | ? | ? | ? | **unknown: ask** |
| Invoice function | none found | AWS Lambda `ap-south-1` | S3 `acme-invoices` | **deployed, no repo** |

Each row ends in one of: **ready** (code and access in hand), **missing** (named, but code or access not available yet), **out of scope** (the user decided to skip it, with their reason), or **unknown** (still needs an answer).

## 4. The gate

Move on to the review only when:

- every row is **ready** or **out of scope**, and
- the user has said, in their own words, that the list is complete ("yes, that's everything").

If the user wants to go ahead with some rows still **missing** or **unknown**, that is their call. Say plainly what will not be covered and what kind of door it could hide, then record those rows under "What this run did not open" in the report. Never let a partial review read as a complete one: the report's summary must say how much of the product was covered.

Do not search the whole disk, browse the user's other folders, or clone repos without a yes. Ask.
