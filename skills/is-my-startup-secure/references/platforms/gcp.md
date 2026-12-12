# Google Cloud (GCP)

Firebase projects are GCP projects: read `firebase.md` for rules and functions, and this file for everything around them.

## Access

Use a read-only identity: **Security Reviewer** (`roles/iam.securityReviewer`, reads IAM policies on every resource) plus **Viewer** (`roles/viewer`). Do not grant roles that read data or secrets, such as Storage Object Viewer or Secret Manager Secret Accessor. If buckets use fine-grained (legacy) ACLs, project viewers may still be able to read objects: never download customer files.

Run every command with `--project <id>`, for each project in the inventory.

## Cloud Run and Cloud Functions

```bash
gcloud run services list
gcloud run services get-iam-policy <service> --region <r>        # allUsers with roles/run.invoker = public
gcloud run services describe <service> --region <r> --format='value(metadata.annotations."run.googleapis.com/ingress")'
gcloud functions list
gcloud functions get-iam-policy <fn> --region <r>                # allUsers with an invoker role = public
```

- `allUsers` or `allAuthenticatedUsers` with an invoker role means no caller check at the platform. That is normal for a public website or a webhook. It is a lead: read the handler for a token, session, signature or shared-secret check.
- `allAuthenticatedUsers` means any Google account, not "your users".
- A service with ingress `internal` is not reachable from the internet; note it and move on.
- `describe` output includes environment variable **values**. Record names only.

## API Gateway and Endpoints

```bash
gcloud api-gateway apis list
gcloud api-gateway api-configs list --api <api>
gcloud api-gateway api-configs describe <config> --api <api> --view FULL
```

Read the OpenAPI spec in the config: a path with no `security` requirement, or one whose backend is also public directly, is a lead. Locking the gateway does not lock a Cloud Run service that is still public on its own URL; check both.

## Cloud Storage

```bash
gcloud storage buckets list --format='table(name, iamConfiguration.publicAccessPrevention, iamConfiguration.uniformBucketLevelAccess.enabled)'
gcloud storage buckets get-iam-policy gs://<bucket>              # allUsers / allAuthenticatedUsers
gcloud storage ls gs://<bucket> | head -20                       # names only
```

- `allUsers` with `roles/storage.objectViewer` = anyone can read every object; with `roles/storage.legacyBucketReader` or object listing, anyone can list.
- Public access prevention `enforced` closes all of that; note it.
- Rate by what the bucket stores, exactly as for S3: drafts, contracts, invoices, chat images and internal screenshots are 🔴; files the product already shows everyone are 🟢.

## IAM and service accounts

```bash
gcloud projects get-iam-policy <project>
gcloud iam service-accounts list
gcloud iam service-accounts keys list --iam-account <sa> --managed-by user   # long-lived keys and their age
```

- `allUsers` or `allAuthenticatedUsers` anywhere in a project policy is a finding.
- A user-managed service-account key in a repo, a bundle or a CI log is a server secret in code (see `../code.md`).
- A runtime service account with Owner or Editor is wider than its job: Low, unless a stranger can already run their own code in that service.

## Cloud SQL

```bash
gcloud sql instances list
gcloud sql instances describe <instance> --format='yaml(settings.ipConfiguration)'
```

`ipv4Enabled: true` with an authorized network of `0.0.0.0/0` is a database open to the world. Rate it Critical only when this run shows it accepts connections from anywhere and holds confidential data; otherwise list it as a lead, not rated.

## Network

```bash
gcloud compute firewall-rules list --filter='sourceRanges:0.0.0.0/0' --format='table(name, network, allowed[].map().firewall_rule().list(), targetTags.list())'
```

Ports 80 and 443 on a load balancer are the site. Anything else open to the world is rated by what listens there.

## Secrets

```bash
gcloud secrets list
```

Names only. Never `gcloud secrets versions access`.
