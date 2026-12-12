# Databases other than Supabase

Every database is checked with the same four questions from `../universal.md`:

1. **Who can connect, from where?** (network rules, public endpoints)
2. **Which credentials reach clients?** (a connection string or key in a browser bundle, mobile app or public repo)
3. **What do the access rules allow** the role the app or the public uses?
4. **Which users and functions have more rights than they need?**

Run only read queries. Never read application rows to "prove" a finding; describe what a query **would** return.

## Read-only access to ask for

| Database | What to ask the developer for |
|---|---|
| Postgres (any host: RDS, Cloud SQL, Azure, Neon, Supabase, self-hosted) | A login role with `CONNECT` on the database and `USAGE` on the app schemas. The system catalogs (`pg_policies`, `pg_proc`, `information_schema`) are readable without any table rights, so no `SELECT` on app tables is needed. |
| MySQL / MariaDB / PlanetScale | A user with `SELECT` on the `mysql` system schema (to read users and grants) and no rights on app schemas. On PlanetScale, an org member with read access to settings, or the dashboard together. |
| MongoDB Atlas | A **Project Read Only** Atlas user and the Atlas CLI. No database user is needed to read access lists and users. |
| Self-hosted MongoDB | The `mongod.conf` file and a user with the `clusterMonitor` role. |
| DynamoDB | Covered by the AWS read-only profile (`aws.md`). |
| Redis / Valkey / Upstash | The config file or the provider's dashboard settings; no data access. |
| Firestore / Realtime Database | See `firebase.md`. |

## Postgres (not on Supabase)

Use the SQL in `supabase.md` § Tables, Views and Functions: it works on any Postgres. Then:

- **Who is the app connecting as?** If the app uses the database owner or a superuser, every query bypasses row-level security. Note it; rate by what else lets a stranger reach those queries (usually an API route).
- **Is row-level security used at all?** With an ORM (Prisma, Drizzle, TypeORM, Sequelize, SQLAlchemy) it usually is not, and authorisation lives in the API code. Then the doors are the API routes: read them with `web-and-serverless.md`.
- **Network:** a public endpoint with an allow-list of `0.0.0.0/0`, or no TLS requirement. Read the host's settings (`aws.md`, `gcp.md`, `azure.md`, or the provider dashboard for Neon, Render, Railway, DigitalOcean).
- **Data APIs on top of Postgres** (Neon Data API, PostgREST, Hasura, PostGraphile): treat exactly like Supabase. The public role's grants and RLS policies are the doors.

```sql
-- Who can log in, and with what powers
select rolname, rolsuper, rolcreaterole, rolbypassrls, rolcanlogin from pg_roles where rolcanlogin order by 1;
```

## MySQL, MariaDB, PlanetScale

```sql
select user, host from mysql.user;                                -- host '%' = any address
select grantee, privilege_type, is_grantable from information_schema.user_privileges order by 1;
show grants for '<app_user>'@'<host>';
```

- A user with host `%` and a weak or shared password on a publicly reachable server is a lead; rate it after confirming the server is reachable from the internet.
- The app user with `ALL PRIVILEGES` or `SUPER` is wider than its job.
- PlanetScale and Vitess: check whether production branch passwords appear in client code, preview deployments, or CI logs.

## MongoDB

```bash
atlas clusters list
atlas accessLists list                    # 0.0.0.0/0 = any address may try to connect
atlas dbusers list                        # roles per user
```

- Self-hosted: `net.bindIp` of `0.0.0.0` together with `security.authorization: disabled` in `mongod.conf` is a database open to anyone who can reach the port. Critical if the port is reachable and the data is confidential.
- A MongoDB connection string in a client bundle or mobile app is the door.
- Realm / Atlas App Services rules: read them like Firebase rules.

## DynamoDB

```bash
aws dynamodb list-tables
aws dynamodb get-resource-policy --resource-arn <table-arn>       # if resource policies are used
```

The doors are IAM: which roles can call `dynamodb:*` on which tables. Check especially Cognito unauthenticated identities and roles used by public functions (`aws.md`).

## Redis, Valkey, Upstash, caches and queues

- A Redis port open to the internet without a password or ACL is Critical if it caches sessions or personal data.
- Upstash and similar REST-based stores: a read-write REST token in a browser bundle is a server secret in the client.
- Queues (SQS, Pub/Sub, RabbitMQ, Kafka): can anyone outside publish to or read from them? Check with the cloud's guide.

## Vector and search stores

Pinecone, Weaviate, Qdrant, Elasticsearch, OpenSearch, Algolia, Typesense, Meilisearch:

- An admin or write key in a client bundle is a server secret in the client.
- A search-only key in the client is fine **if** the index holds nothing confidential; read what is indexed.
- A self-hosted Elasticsearch or OpenSearch on a public address without auth is Critical if it holds personal data.
