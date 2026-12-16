# Confirm coverage before reviewing anything

A review is only as good as what it covers. Most startups have more than one repo, at least one thing deployed that nobody remembers, and something built outside code. So never assume the folder you were opened in is the whole product.

But don't make the user write it all out. **Find everything you can first, then show it and ask only about the gaps.** The user should be able to reply with "yes", a few names, or a number.

## 1. Find what you can, silently

Gather evidence before asking anything, read-only, from the workspace and from logins already on this machine. Do not browse the user's other folders.

- **The stack:** clouds, databases, auth, outside services and hosting, from the signals in `discover-access.md` § 1.
- **The parts of the product**, from:

| Look at | What it reveals |
|---|---|
| Each repo's remote (`git remote -v`), README, package names | The repos you have, and their organisation |
| git submodules, CI that checks out or deploys other repos, imports of private packages | Other repos |
| API base URLs, HTTP client targets, OpenAPI specs, mobile app config | Other services, backends and apps |
| CI deploy steps and deploy config | Where each part runs, and which environments exist |
| Domains and subdomains in code, CORS settings, OAuth redirect URLs | Sites and apps |
| Webhook routes, cron and scheduler config, queue consumers | Things that run without a screen |

- **What is actually deployed:** if a cloud, hosting or database tool is already signed in (`discover-access.md` § 2), list what it runs. Anything deployed with no matching repo is a gap.

## 2. Send one short message

Lead with what you found, so the user only confirms and fills holes. Keep it short enough to answer on a phone, and do not ask about anything you already found.

**A. The map you built.** One row per part of the product, best guess filled in, "?" where unsure:

| # | Part of the product | Code | Runs on | Data | Status |
|---|---|---|---|---|---|
| 1 | Customer web app | `acme-web` ✓ | Vercel | Supabase `acme-prod` | ready |
| 2 | Mobile app | not here (the API has `/mobile/*` routes) | App stores | same | **need repo** |
| 3 | `invoice-pdf` function | no repo found | AWS Lambda | S3 `acme-invoices` | **where is its code?** |

**B. Numbered questions about the gaps only**, each answerable in a word or a name, with a default:

- "Row 2: is there a mobile app repo? If yes, its name or link."
- "Row 3: I found this deployed but no code for it. Do you know where its code is? If not, I'll read the deployed copy."

**C. One catch-all** for what code rarely shows:

> Anything else that's part of the product? Reply with names, or "no":
> admin or internal dashboard · bots (WhatsApp, Slack, Telegram) · no-code tools (Zapier, Make, n8n, Retool, Bubble, Airtable) · another cloud account or project · staging or old versions still running · something an agency or freelancer built

**D. Access still missing**, with exact steps (`discover-access.md` § 4).

**E. Confidential data.** "I'll treat personal data, private files, account access and client prices as confidential. Anything else, like health or payment data?" (defaults in `rating.md`).

## 3. Update the map

Fold the answers in. Each row ends in one of: **ready** (code and access in hand), **missing** (known, but code or access not available), **out of scope** (the user chose to skip it, with their reason), or **unknown**.

When new access arrives, list what each account actually runs. Anything deployed that is not on the map goes back to the user in one line before the review starts.

## 4. The gate

Start the review only when every row is **ready** or **out of scope** and the user has confirmed the map is complete ("yes, that's everything" or equivalent).

If the user chooses to go ahead with rows still **missing** or **unknown**, say in one line what will not be covered, list those rows under "What this run did not open", and make the report's summary say how much of the product was covered. A partial review must never read as a complete one.
