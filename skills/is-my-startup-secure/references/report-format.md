# Report format

Write the report in the same shape every run, so two reports can be compared side by side. A filled example is in `examples/sample-report.md` in the is-my-startup-secure repo (it is not copied with the skill).

Each review run writes a new file. The only later edit to a report is a fix: update that finding's **Effort to fix** and **Status** (and its section) in the report it came from.

## File

- A new Markdown file each run, for example `security-reports/security-report-YYYY-MM-DD.md`. If that name exists, add `-2`, `-3`. Never overwrite.
- Number findings in this file only, after sorting: `V-001`, `V-002`, … The same hole can have a different number next run.

## Sections, in order

1. **Title and scope** — `# Security review — <product> — <date>`, then one line: "A read-only review. Not a penetration test."
2. **Summary for the founder** — three to six plain sentences: how much of the product was covered, how many doors were read, counts per severity, the one thing to fix first, and what was not checked.
3. **Coverage map** — the confirmed map from `coverage.md`; each row ends as reviewed, missing or out of scope.
4. **What this run read** — a table of repos with commit hashes, cloud accounts with regions and the profile used, databases opened and how.
5. **Vulnerability register** — the legends and table below.
6. **One section per finding** — in the same order as the table.
7. **What this run did not open** — every inventory item not opened, every door listed but not rated, and why. Dependency alerts are in scope only for repos you opened; say so.

## Legends, above the table, in this order

1. Door legend: "What an attacker needs: 🔴 nothing, or the public website key already in the site. 🟠 a known project address, no password. 🟡 a long random link, or the exact link of one file. 🟢 a secret, a valid token, or a second break they do not have."
2. Impact legend: "Impact: 🔴 confidential data read or changed, such as a phone number, an email, what a client paid, a private file, or someone's account. 🟠 the call spends our money. 🟡 a read of data that is not confidential. 🟢 nothing useful, or the data is already public."
3. Sort sentence: "Sorted by severity. Inside Medium, the rows that spend paid API calls come first, including those that also return data. The sections below follow this same order."
4. Status legend: "Status: 🟢 Fixed. 🟡 In progress. 🔴 Open."

## The register table

Columns, in this order: **ID, Description, Location, Category, What an attacker needs, Impact, Severity, Effort to fix, Status.**

- **Description** — a short plain description of the hole.
- **Location** — repo plus file, function name, route, or bucket name. Do not merge it into the impact sentence.
- **What an attacker needs** and **Impact** — always the original hole, even after a fix.
- **Effort to fix** — name every product caller found in this run (screens, bots, jobs, partners, old app versions) and say each must keep working. If the caller list may be incomplete (no logs, rare jobs), say so. Do not tell the reader to lock every public URL, or to make a bucket private, until the screens that use it are named.
- Each mark appears with its words, never colour alone.

Use this HTML table, not a Markdown table, so long columns can wrap. Do not set `table-layout`, `width:100%`, or a percentage `<colgroup>`; those squeeze the long columns.

```html
<div style="overflow-x:auto;">
<table style="border-collapse:collapse; width:max-content;">
```

Every header and body cell gets `padding:10px 14px; vertical-align:top; white-space:normal; overflow-wrap:break-word;` plus a `min-width` and a larger `max-width`. Do not set `width` equal to `min-width`; that freezes the column.

| Column | min-width | max-width |
|---|---|---|
| ID, Category, Severity, Status | 96px | 160px |
| Location | 220px | 420px |
| Description, Effort to fix | 320px | 560px |
| What an attacker needs, Impact | 560px | 760px |

Colour is a cell background only, and only on the door and impact cells: `#f8d0d0` red, `#fde8c8` orange, `#fff3cd` yellow, `#e5f6e8` green. Headers have no background. Some viewers (GitHub included) strip inline styles; the emoji marks keep the meaning when that happens.

## One section per finding

```markdown
### V-001

| Field | Value |
|---|---|
| Category | e.g. Missing caller check |
| Technical detail | What was read, where, and why it is open. File names and key names only. |
| Introduced | The commit or date, or "Not dated" if this run did not look it up |
| Impact | What a stranger gets or can change, in plain words |
| Ease | What a stranger needs |
| Severity | 🔴 Critical |
| Effort to fix | Every caller that uses this door, and the check each can already send |
| Status | 🔴 Open |

**Read in this run**
- [x] the handler, policy or grant behind the door
- [x] which product callers use it

**Must still work after a fix**
- [ ] each screen, job, bot or partner named above
```

## What stays out of the report

Secret values, tokens, passwords, webhook URLs, signed links, proxy URLs, and personal data seen while reading (say "returns the phone number field", never a real number).
