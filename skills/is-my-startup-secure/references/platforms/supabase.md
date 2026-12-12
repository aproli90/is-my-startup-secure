# Supabase and Postgres

The SQL in this file works on any Postgres (RDS, Cloud SQL, Azure, Neon, self-hosted). On plain Postgres, read `databases.md` first for who the app connects as and whether row-level security is in use at all.

Use a read-only connection, or a Supabase MCP server started in read-only mode. Run only `select` statements. Never `alter`, `grant`, `revoke`, `drop`, `insert`, `update` or `delete` during a review.

The anon (publishable) key is in the website by design. The question for every table, function and bucket is: **what can that key, or any signed-in user, do here?**

## Advisors

If you have the Supabase advisors (dashboard Security Advisor, or the MCP `get_advisors` tool), run the security advisor. Every row is a **lead**. Rate it only after reading the policy, grant or function body it points at.

## Tables: row-level security and grants

```sql
-- RLS on or off, per table
select n.nspname as schema, c.relname as table, c.relrowsecurity as rls_on
from pg_class c join pg_namespace n on n.oid = c.relnamespace
where c.relkind = 'r' and n.nspname not in ('pg_catalog','information_schema','auth','storage','realtime','supabase_functions','extensions','graphql','graphql_public','pgsodium','vault')
order by 1, 2;

-- What anon and authenticated may do on each table
select table_schema, table_name, grantee, string_agg(privilege_type, ', ') as privileges
from information_schema.role_table_grants
where grantee in ('anon','authenticated') and table_schema not in ('pg_catalog','information_schema')
group by 1, 2, 3 order by 1, 2, 3;

-- Every policy
select schemaname, tablename, policyname, roles, cmd, qual, with_check
from pg_policies order by 1, 2;
```

- **RLS off, with a grant to anon or authenticated**: the API can read or write the whole table. Rate by what the table holds.
- **RLS off, no grant**: the API cannot reach it. Not a finding.
- **RLS on, no policy**: a normal login sees no rows. Count these in a note; do not file one row per table.
- **A policy that lets any login read or write every row** (`using (true)`, or `auth.role() = 'authenticated'` with no row check): a finding when anyone can sign up. Leave it out when only the service role can use it.
- **A policy that trusts `user_metadata`** (`auth.jwt() -> 'user_metadata'`, `raw_user_meta_data`): users can edit their own user metadata, so a role or tenant read from it is a self-promotion path. Roles belong in `app_metadata` or a table only the server writes.

## Views

```sql
select schemaname, viewname from pg_views where schemaname = 'public';
select relname, reloptions from pg_class where relkind = 'v' and relnamespace = 'public'::regnamespace;
```

A view runs with its owner's rights unless it was created with `security_invoker = true`. A view over an RLS-protected table, readable by anon or authenticated, can bypass RLS.

## Functions

```sql
-- Who may execute what (Postgres grants EXECUTE to PUBLIC by default)
select routine_schema, routine_name, grantee
from information_schema.routine_privileges
where grantee in ('anon','authenticated','PUBLIC') and routine_schema = 'public'
order by 2, 3;

-- Security definer functions and their bodies
select p.proname, p.prosecdef as security_definer, pg_get_functiondef(p.oid)
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public' and p.prosecdef;
```

- A `security definer` function the website key can execute runs with its owner's rights. Read the body. Leave it out when the body stops unless the caller is staff, owns that record, or is asking for their own row. Do not trust the function name.
- A check in the edge function or server in front of it is **not** a grant on the function. If the anon key can call the function directly through the REST API, the check in front does not protect it.
- A database HTTP helper (`http`, `pg_net`) the website key can run: impact is what it fetches, or our data if the body returns our data.

## Storage

```sql
select id, name, public from storage.buckets;
select policyname, roles, cmd, qual, with_check from pg_policies where schemaname = 'storage' and tablename = 'objects';
```

- `public = true` means anyone with an object's URL can read it. Look at what the bucket stores before rating.
- A policy on `storage.objects` that lets anon list or read every object in a bucket of private files is Critical.

## Edge functions

- Read `supabase/config.toml`. `[functions.<name>] verify_jwt = false` turns off the platform's own caller check. That is normal for webhooks and server-to-server calls. It is a lead: read the function to see what it checks instead (a signature, a shared secret, the service key).
- A function that spends money (calls a paid API, sends SMS) with no caller check is at least Medium.
- Record environment variable **names** only.

## Auth settings

- Is email signup open to anyone? Are anonymous sign-ins on? If yes, "any signed-in user" means "anyone".
- Does signup accept a role, user type or staff flag from the client?

## Server key

The service-role key bypasses RLS by design. File it only when a browser bundle, a mobile app or a public endpoint is given that key.
