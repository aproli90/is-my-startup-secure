# Closing a door without breaking anything

Only do this after the user asks for a specific fix. A review never closes anything on its own, and fixing needs write access the review never uses: ask the user to grant it for this fix, and confirm each production change with them before you make it.

The risk in fixing security holes at a startup is not the hole; it is breaking the product while closing it. A screen, bot, job or partner that used the open door stops working, and nobody notices until a customer does. Every fix follows the same five stages, one door at a time.

## Stage 1: Find every caller

You cannot protect a caller you don't know about. Build a **caller list** for the door before changing anything.

1. **Search the code** in every repo on the coverage map (`coverage.md`): the URL, route, function name, bucket name, table, RPC or key the door uses. Include mobile apps, bots, scripts, infrastructure code and CI.
2. **Read the door's logs, read-only, over a full cycle.** At least 7 days, and 30 if the product has monthly jobs or billing runs. Group requests by caller: user agent, origin or referrer, source IP or service, API key or token type, path. Use the platform's own logs (CloudWatch or API Gateway access logs, Cloud Run or Cloud Functions logs, Azure Monitor, Supabase API and edge function logs, Vercel or Netlify function logs, database logs). If there are no logs, say so: the caller list then rests on code and the user's memory.
3. **Ask the user about callers code and logs can miss:**
   - old mobile app versions still installed on people's phones
   - partners, customers or agencies calling the API
   - no-code tools (Zapier, Make, n8n, Retool, Apps Script)
   - jobs that run rarely (monthly invoices, quarterly reports, year-end exports)
   - internal people using the URL directly (support, finance, ops)
4. **Write the caller list** into the finding: each caller, how it calls the door today, how often, and who would notice if it broke.

Every log entry that doesn't match a known caller is either an unknown legitimate caller or an attacker. Find out which before closing anything.

## Stage 2: Plan before you touch anything

Write these down and show them to the user:

- **The check each caller will send** (see the table below). It must be one the caller can already send, or can send after a small change.
- **A success test per caller.** The exact action (open this screen, run this job, send this webhook) and the result that proves it still works (the same rows, the PDF downloads, the message arrives). Save today's result as the baseline.
- **A failure test.** The call a stranger would make, and the response it should get after the fix (401, 403, empty result).
- **A rollback** that can be run in minutes: the previous deployment to restore, the grant or policy to put back, the setting to flip. Write the exact command or click path before the change, not after.
- **Where to try it first.** A staging environment with the same setup if one exists. If not, a quiet hour, with the user (or whoever answers customers) aware.

## Stage 3: Change callers first, one at a time

For each caller on the list, in turn:

1. Run its success test against today's setup and save the result.
2. Change that caller so it sends the new check. Deploy only that change.
3. Run its success test again. Continue only if it gives the same kind of result.
4. Leave the next caller alone until this one is proven.

The door is still open during this stage, so nothing can break yet.

## Stage 4: Warn first, then block

Where the platform allows it, close the door in two steps:

1. **Warn mode.** Deploy the check so it **accepts** calls without it but **logs** each one (caller, path, time). Leave it running for a full cycle (the same 7 or 30 days as Stage 1, or until the next run of every rare job).
2. Read the warnings. Each one is a caller you missed, or an attacker. Fix missed callers with Stage 3, then watch again.
3. **Block mode.** Only when the warnings show no legitimate callers, switch the check to reject calls without it. Run every caller's success test and the failure test right after.

Where warn mode isn't possible (a bucket made private, a grant revoked, a platform setting with no logging option), go straight to blocking, but only after Stages 1 to 3, and with the rollback ready to run.

**Mobile apps need longer.** Old versions stay on people's phones for months. Keep the old path working for them (warn mode, or a separate route for old versions) until the app forces an update or almost no requests come from old versions.

## Stage 5: Watch, then record

- **Right after blocking:** run every success test and the failure test, and check error rates (4xx and 5xx), failed jobs and the support inbox for the next few hours.
- **At the next run of each rare job** (weekly, monthly), check it succeeded. Put a reminder in the finding with the date.
- **If anything breaks:** roll back first, then investigate. A reopened door for an hour is better than a broken product for a day.
- **Record it** in the report the finding came from: update only **Effort to fix** and **Status** in its row. In the finding's section, list each caller with its before and after test result, the failure test result, and the date warn mode started and blocking began. What an attacker needs and the impact stay as the original hole, so the history stays honest. Mark it 🟢 Fixed only after you have read the closed door yourself and every caller's test has passed.

## Picking the check each caller can send

| Caller | A check it can already send |
|---|---|
| A browser screen with a signed-in user | The session token it already has |
| A bot or integration that already sends a token on the URL or in a header | That token, now required and verified |
| A server, job or another backend function | A server key or shared secret stored as a secret it already reads |
| A hosted function that cannot sign cloud requests (for example a Supabase edge function calling AWS) | A dedicated credential that may invoke only that one function, stored as a secret the function already reads. Do not widen an existing credential used for something else |
| A webhook from a provider | The provider's signature, verified with its library |
| A partner or customer calling your API | An API key issued to them, introduced with a date by which it becomes required |

## Things that commonly break, and how to avoid them

- **Requiring a cloud login on a URL** while a caller still uses a plain web request. Move that caller to the signed SDK call first.
- **Making a file store private** before the screens that load its files use signed links. Also check emails, PDFs and old links already sent to customers: they will stop working. Decide with the user whether that's acceptable.
- **Revoking a database grant or tightening a policy** before finding everything that uses it: server code, views, functions, triggers, scheduled jobs (`pg_cron` and similar), reporting tools, and jobs that run as the database owner.
- **Rotating a leaked secret all at once.** Add the new secret, move every caller to it, prove each one, then remove the old one. Do not delete the old secret first.
- **Changing CORS, cookies or redirect URLs** without testing every domain the product runs on, including staging, preview and mobile web views.
- **Locking every public URL at once.** One door per change, each with its own caller list.
- **Fixing on Friday evening** or just before a launch, a billing run or a holiday. Pick a time when someone can watch and roll back.
