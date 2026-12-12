# Security review — Acme — 2026-12-12

A read-only review. Not a penetration test. **Acme is a made-up company; every name below is invented.**

## Summary for the founder

We read 37 doors across 4 repos, 1 database and 1 AWS account. One is critical: the bucket that stores client contracts lets anyone on the internet list and download every file. Fix that first. One more is high (an open link shows what each client paid), one costs you money each time a stranger calls it, and one is low. Three doors could not be rated because the code behind them was in a repo we did not have.

## What this run read

| System | Detail |
|---|---|
| `acme-web` | commit `4f2c9e1` |
| `acme-api` | commit `a91b03d` |
| `acme-functions` | commit `77de210` |
| `acme-bot` | commit `c0ffee4` |
| AWS account `1234-5678-9012` | `ap-south-1`, `us-east-1`, profile `acme-readonly` |
| Supabase project `acme-prod` | read-only connection, `select` only |

## Vulnerability register

What an attacker needs: 🔴 the public website key, already in the site, or nothing. 🟠 a known project address, no password. 🟡 a long random link, or the exact link of one file. 🟢 a secret, an expired token, or a second break they do not have.

Impact: 🔴 confidential data, such as a phone, an email, what a client paid, or a private file. 🟠 the call spends our money. 🟡 a read of data that is not confidential. 🟢 nothing useful, or the file is already public.

Sorted by severity. Inside Medium, the rows that spend paid API calls come first, including those that also return data. The sections below follow this same order.

Status: 🟢 Fixed. 🟡 In progress. 🔴 Open.

<div style="overflow-x:auto;">
<table style="border-collapse:collapse; width:max-content;">
<thead>
<tr>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">ID</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Description</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:220px; max-width:420px;">Location</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Category</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px;">What an attacker needs</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px;">Impact</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Severity</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Effort to fix</th>
<th style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Status</th>
</tr>
</thead>
<tbody>
<tr>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">V-001</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">The contracts bucket lets anyone list and download every file.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:220px; max-width:420px;">S3 bucket <code>acme-contracts</code></td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Public file store</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#f8d0d0;">🔴 Nothing. The bucket policy allows public list and read.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#f8d0d0;">🔴 Every signed client contract, with names and prices.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🔴 Critical</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Small. The dashboard's "Contracts" screen loads files by direct URL; it must move to signed links first, then the public grant can go.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🔴 Open</td>
</tr>
<tr>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">V-002</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">The invoice function builds a PDF for any order id, with no caller check.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:220px; max-width:420px;"><code>acme-functions</code> <code>invoice-pdf/handler.ts</code>, Lambda URL</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Missing caller check</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#fde8c8;">🟠 The function URL and an order id. Order ids are sequential.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#f8d0d0;">🔴 What each client paid.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🟠 High</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Small. Called only from the dashboard in the browser, which already has a session; the function should verify it.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🔴 Open</td>
</tr>
<tr>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">V-003</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">A lookup edge function calls a paid data API for anyone.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:220px; max-width:420px;">Supabase edge function <code>lookup</code>, <code>verify_jwt = false</code></td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Missing caller check</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#fde8c8;">🟠 The project address.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#fde8c8;">🟠 Each call spends money on the data API.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🟡 Medium</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Small. Its one caller, the bot, already sends the server key; require it.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🔴 Open</td>
</tr>
<tr>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">V-004</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">An old staff token is committed in git history.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:220px; max-width:420px;"><code>acme-api</code> <code>scripts/old-token.json</code>, commit <code>3b1d2aa</code></td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">Secret in history</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#e5f6e8;">🟢 Read access to the repo, and the token expired in 2025 (read from its payload).</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:560px; max-width:760px; background:#e5f6e8;">🟢 Nothing; the token is expired.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🟢 Low</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:320px; max-width:560px;">Trivial. Delete the file; no caller uses it.</td>
<td style="padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word; min-width:96px; max-width:160px;">🔴 Open</td>
</tr>
</tbody>
</table>
</div>

### V-001

| Field | Value |
|---|---|
| Category | Public file store |
| Technical detail | `get-bucket-policy` on `acme-contracts` grants `s3:ListBucket` and `s3:GetObject` to `"Principal": "*"`. Object names are client contract PDFs. No file was downloaded. |
| Introduced | Not dated |
| Impact | Anyone can list and download every signed contract, including client names and prices. |
| Ease | Nothing beyond the bucket name, which appears in the website's network requests. |
| Severity | 🔴 Critical |
| Effort to fix | The dashboard's Contracts screen loads files by direct URL. Move it to signed links, confirm it still opens a contract, then remove the public statements from the bucket policy. |
| Status | 🔴 Open |

**Read in this run**
- [x] bucket policy and public-access block
- [x] object names (no contents)
- [x] the dashboard code that loads contracts

**Must still work before a fix**
- [ ] Dashboard → Contracts → open a contract

*(V-002 to V-004 follow the same shape.)*

## What this run did not open

- `acme-mobile` repo: not checked out on this machine. The three API routes it calls were listed but **not rated**.
- `.env` and `.env.production` in `acme-web`: gitignored, not opened.
- Dependency alerts: checked only for the four repos above.
