# Rating a door

Every finding answers two separate questions, rated separately:

1. **What does a stranger need?** (the door)
2. **What do they get, or what can they change?** (the impact)

**Severity follows impact, not how easy the door is.** A door that needs a long random link but returns phone numbers is still Critical. The one exception: a door that needs a secret, a valid token or a second break the attacker does not have is Low, whatever is behind it, because a stranger cannot use it.

## Data classes

Use the classes the user confirmed during coverage (`coverage.md`, part E). Defaults:

| Class | Default examples | Impact |
|---|---|---|
| Personal data | phone numbers, emails, home addresses, government IDs, dates of birth, chat messages, photos of people | 🔴 |
| Private files | contracts, invoices, drafts, uploaded documents, screenshots of internal pages | 🔴 |
| Account control | signing in as someone, resetting a password, changing a role, acting as staff | 🔴 |
| Confidential business numbers | what a client paid, margins, unpublished prices, revenue | 🔴 (rated High, not Critical) |
| Our money | a call that runs a paid API, sends SMS or email, or uses a paid AI model | 🟠 |
| Non-confidential reads | public catalogue data, feature flags, counts | 🟡 |
| Nothing useful | already public, expired, or empty | 🟢 |

Data the user names as higher-stakes (health, payments, children's data) is 🔴 and rated Critical.

A stranger who can **change or delete** data is rated at least as high as one who can read it. Changing data the product shows to everyone (prices, content, another user's profile) is 🔴 even when the data itself is public.

## What an attacker needs (door)

| Mark | Background | Meaning |
|---|---|---|
| 🔴 | `#f8d0d0` | Nothing at all, or the public website key that is already in the site |
| 🟠 | `#fde8c8` | A known project address or URL, no password |
| 🟡 | `#fff3cd` | A long random link, or the exact link of one file |
| 🟢 | `#e5f6e8` | A secret, a valid token, or a second break they do not have |

## What they get (impact)

| Mark | Background | Meaning |
|---|---|---|
| 🔴 | `#f8d0d0` | Confidential data or account control, read or changed |
| 🟠 | `#fde8c8` | The call spends our money |
| 🟡 | `#fff3cd` | A read of data that is not confidential |
| 🟢 | `#e5f6e8` | Nothing useful, or the data is already public |

## Severity

Sort the register Critical, High, Medium, Low.

- **🔴 Critical**: personal data, private files, account control, or data the user named as higher-stakes can be read or changed by a stranger.
- **🟠 High**: confidential business numbers, without personal data.
- **🟡 Medium**: the call spends our money, or a real read of non-confidential data. Inside Medium, rows that spend money come first.
- **🟢 Low**: nothing useful, already public, expired, or needs a secret or second break the attacker does not have. A role wider than its job is Low unless a stranger can already run their own code inside it.

## Status

- 🔴 **Open**: every new finding.
- 🟡 **In progress**: only when the user says a fix is under way.
- 🟢 **Fixed**: only after the fixed door has been read and every caller's test has passed (`closing-doors.md`). Never because an older report said so.

## Grouping

Group rows only when you read each member and they share the same door and the same impact. List every member in the finding's section.
