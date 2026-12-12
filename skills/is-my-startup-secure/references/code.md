# Code and git history

Do this for every repo you opened.

## Secrets in code

- Look for server secrets, access tokens, private keys, and long-lived staff sessions in the current tree **and in git history**. Record the path and the commit, never the value.
- A public website key (a Supabase anon or publishable key, a Firebase web config, a Stripe publishable key) is **not** a server secret. Note where it is and move on; its risk is whatever the database and functions let it do.
- A server key in a browser or mobile bundle is a finding. Check built output and `NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_` style variables for anything that should be server-only.
- An expired token is Low, but only after reading the expiry from the token's own payload. An unexpired token is rated by what it can still do.
- A secret hard-coded in a deployed package that is not in git (for example a function zip in the cloud) counts. The deployed copy is what runs.
- A gitignored env file may hold live secrets. Say that it exists and that it is gitignored. Do not open it.

## Trust in the client

- A server route that trusts a **role, price, owner id or user id** sent by the client, when the database does not check that claim again, is a finding. Read where the value comes from: the signed session, or the request body.
- A signup path that lets a new account set its own role, user type or staff flag is a finding.
- An admin screen protected only in the front end (a hidden button, a route guard) with an API that does not check the caller is a finding.

## Dependencies

- Dependency alerts (npm audit, GitHub Dependabot, pip-audit) are in scope only for repos you opened. Report what the tool says, the package, and whether the vulnerable code path is used, if you can tell. Do not rate a dependency alert Critical on its own score; rate it by what a stranger gets in this product.
