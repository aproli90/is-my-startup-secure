# Confirm coverage before reviewing anything

A review is only as good as what it covers. Never assume the folder you were opened in is the whole product: most startups have more than one repo, at least one thing deployed that nobody remembers, and something built outside code.

But don't make the user write it all out. **Find everything you can first, then show it and ask only about the gaps.** The user should be able to reply with "yes", a few names, or a number.

No door is read until the user has confirmed the map.

## 1. Find what you can, silently

Before asking anything, gather evidence, read-only. Do not search the whole disk or browse the user's other folders.

**From the code in the workspace**

| Look at | What it reveals |
|---|---|
| Each repo's remote (`git remote -v`), README, package names | The repos you have, and their organisation |
| git submodules, CI workflows that check out or deploy other repos, imports of private packages | Other repos |
| API base URLs, HTTP client targets, env variable **names** (`*_API_URL`, `*_SERVICE_URL`), OpenAPI specs, mobile app config | Other services and backends |
| CI deploy steps, IaC, `vercel.json`, `netlify.toml`, `fly.toml`, `app.yaml`, `serverless.yml`, Dockerfiles | Where each piece runs, and which environments exist |
| Domains and subdomains in code, CORS settings, OAuth redirect URLs | Sites and apps |
| Webhook routes, cron and scheduler config, queue consumers | Things that run without a screen |
| SDKs and config for databases, storage, auth and outside services | Data stores and third parties |

**From logins already on this machine** (see `discover-access.md` § Probe): if a cloud, hosting or database CLI is already signed in, list what it runs (functions, services, buckets, databases, projects). Compare it with the code: anything deployed with no matching repo is a gap.

## 2. Show a pre-filled map and ask short questions

Send **one** message. Lead with what you found, so the user only confirms and fills holes.

**Part A: the map you built.** One row per part of the product, with your best guess filled in and anything unsure marked with "?":

| # | Part of the product | Code | Runs on | Data | Status |
|---|---|---|---|---|---|
| 1 | Customer web app | `acme-web` ✓ | Vercel | Supabase `acme-prod` | ready |
| 2 | Backend API | `acme-api` ✓ | AWS Lambda `ap-south-1` | same | ready |
| 3 | Mobile app | not here (the API has `/mobile/*` routes) | App stores | same | **need repo** |
| 4 | `invoice-pdf` function | no repo found | AWS Lambda | S3 `acme-invoices` | **where is its code?** |

**Part B: questions, only about what you could not settle.** Number them, make each answerable in a word or a name, and offer a default:

1. Specific gaps you found: "Row 3: is there a mobile app repo? If yes, its name or link."
2. Specific uncertainties: "Row 4: I found this function deployed but no code for it. Do you know where its code is? (If not, I'll read the deployed copy.)"
3. **One** catch-all for things code rarely shows, as a checklist the user ticks or ignores:

   > Anything else that's part of the product? Reply with names, or "no":
   > admin or internal dashboard · bots (WhatsApp, Slack, Telegram) · no-code tools (Zapier, Make, n8n, Retool, Bubble, Airtable) · another cloud account or project · staging or old versions still running · something an agency or freelancer built

Keep the whole message short enough to answer on a phone. Do not ask about anything you already found.

**Part C: access**, if you already know what's missing (`discover-access.md` § Ask). Put it in the same message so the user answers once.

## 3. Update the map

Fold the answers in. Each row ends in one of: **ready** (code and access in hand), **missing** (known, but code or access not available), **out of scope** (the user chose to skip it, with their reason), or **unknown**.

If new read access reveals more deployed things later (a cloud listing shows functions nobody mentioned), add them and check with the user in one line before going on.

## 4. The gate

Start the review only when:

- every row is **ready** or **out of scope**, and
- the user has confirmed the map is complete ("yes, that's everything" or equivalent).

If the user wants to go ahead with rows still **missing** or **unknown**, that's their call. Say in one line what will not be covered, record those rows under "What this run did not open", and make the report's summary say how much of the product was covered. A partial review must never read as a complete one.
