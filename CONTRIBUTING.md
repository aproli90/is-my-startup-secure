# Contributing

Thanks for helping more small teams find their open doors.

## What helps most

- **A new platform reference.** Render, Fly, Railway, DigitalOcean, Oracle Cloud, Clerk, Auth0, Appwrite, PocketBase, Convex, Hasura… Add a file under `skills/is-my-startup-secure/references/platforms/` and link it from `SKILL.md`. Follow the shape of the existing files: read-only commands or queries, what counts as a lead, and how to rate what you find.
- **A sharper check** in an existing reference, especially one that reduces false positives ("this looks open but isn't, because…").
- **A calibration example** for `references/examples.md`, from a real review you did, rewritten so no client, company or resource can be identified.

## Rules for every change

1. **Read-only.** A review step must never change anything. Commands that write, revoke, rotate or delete belong only in `closing-doors.md`.
2. **No secret values.** Never add a step that reads a secret's value, opens a `.env` file, or downloads customer files.
3. **No scripts.** This repo is Markdown and a sample policy file. Keep it that way, so anyone can read everything it will make their agent do.
4. **Plain words.** Write for a founder first and a developer second. Put the security term in brackets after the plain one.
5. **Nothing identifiable.** No real company, client, domain, account id or resource name in examples.

## Testing a change

Run the skill against a project you own (a throwaway Supabase or Firebase project with a deliberately open table is ideal) and include the relevant part of the report in your pull request, with anything sensitive removed.
