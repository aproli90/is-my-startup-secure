# Rating a door

Every finding answers two separate questions, and the answers are rated separately.

1. **What does a stranger need?** (the door)
2. **What do they get?** (the impact)

**Severity follows impact.** A hard door that returns a phone number is still a red impact. An easy door that returns a public page can be a green impact.

## Data classes

Before rating, agree with the user which data is confidential for this product. Start from these defaults and add to them:

| Class | Default examples | Impact colour |
|---|---|---|
| Personal data | phone numbers, email addresses, home addresses, government IDs, dates of birth, chat messages, photos of people | 🔴 |
| Private files | contracts, invoices, drafts, chat images, screenshots of internal pages, uploaded documents | 🔴 |
| Account control | anything that lets a stranger sign in as someone, reset a password, change a role, or act as staff | 🔴 |
| Confidential business numbers | what a client paid, margins, unpublished prices, revenue | 🔴 (rated High, not Critical) |
| Our money | a call that runs a paid API, sends SMS or email, generates images or text with a paid model | 🟠 |
| Non-confidential reads | public catalogue data, feature flags, counts | 🟡 |
| Nothing useful | already public, expired, or empty | 🟢 |

Higher-stakes data the user names (health, payments, children's data) goes in the 🔴 row and is rated Critical.

## What an attacker needs (door)

| Mark | Background | Meaning |
|---|---|---|
| 🔴 | `#f8d0d0` | The public website key or anon key, already in the site; or nothing at all |
| 🟠 | `#fde8c8` | A known project address or URL, no password |
| 🟡 | `#fff3cd` | A long random link, or the exact link of one file |
| 🟢 | `#e5f6e8` | A secret, an expired token, or a second break they do not have |

## What they get (impact)

| Mark | Background | Meaning |
|---|---|---|
| 🔴 | `#f8d0d0` | Confidential: personal data, private files, account control, or confidential business numbers |
| 🟠 | `#fde8c8` | The call spends our money |
| 🟡 | `#fff3cd` | A read of data that is not confidential |
| 🟢 | `#e5f6e8` | Nothing useful, or the data is already public |

Door colour and impact colour are independent.

## Severity

Sort the register Critical, High, Medium, Low.

- **🔴 Critical** — personal data, private files or account control can be read or changed, and the caller does not need a second lock.
- **🟠 High** — confidential business numbers (such as what a client paid) without personal data.
- **🟡 Medium** — the call spends our money, or the read is real but not confidential. Inside Medium, rows that spend money come first, including those that also return data.
- **🟢 Low** — nothing useful, already public, expired, or needs a second break the attacker does not have. A role wider than its job is Low unless a stranger can already run their own code inside that function.

## Status

- 🔴 Open — every new finding from this run.
- 🟡 In progress — only when the user tells you a fix is under way.
- 🟢 Fixed — only when this run read the fixed door. Never because an older report said so.

## Grouping

Group rows only when this run read each member and they share the same door and the same impact. List every member in the detail section. A shared label is not a reason to skip reading one of them.
