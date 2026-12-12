# AWS

Use a read-only profile (see `../../assets/aws-read-only-policy.json`). Run every command with `--profile <name> --region <region>` for each region in the inventory. Skip `OPTIONS` routes everywhere.

## Lambda function URLs

```bash
aws lambda list-functions --query 'Functions[].FunctionName'
aws lambda list-function-url-configs --function-name <fn>     # AuthType NONE = no caller check at the URL
aws lambda get-policy --function-name <fn>                     # who may invoke
```

- `AuthType: NONE` is a lead, not a finding. Read the handler: does it check a token, a signature, a session, or a shared secret before doing anything? Read past the top of the file; the check is often further down.
- Record what the function returns, what it changes, and whether it calls a paid API.
- `get-function-configuration` returns environment variable **values**. If you run it, do not copy values into notes or the report; record variable names only.

## API Gateway

```bash
# REST APIs
aws apigateway get-rest-apis
aws apigateway get-resources --rest-api-id <id> --embed methods
#   per method: authorizationType NONE and apiKeyRequired false = no caller check
aws apigateway get-authorizers --rest-api-id <id>

# HTTP and WebSocket APIs
aws apigatewayv2 get-apis
aws apigatewayv2 get-routes --api-id <id>                      # AuthorizationType NONE = lead
aws apigatewayv2 get-authorizers --api-id <id>
```

- A function URL that requires AWS IAM does **not** close an API route that still invokes the same function. Check both.
- A template event with no auth property (SAM, Serverless Framework, CDK) is the same lead.

## S3

```bash
aws s3control get-public-access-block --account-id <acct>
aws s3api list-buckets
aws s3api get-public-access-block --bucket <b>
aws s3api get-bucket-policy-status --bucket <b>
aws s3api get-bucket-policy --bucket <b>
aws s3api get-bucket-acl --bucket <b>
aws s3api list-objects-v2 --bucket <b> --max-items 20 --query 'Contents[].Key'   # names only
```

- Look at what the bucket stores (object names, the code that writes it) before rating. Do not download customer files.
- If listing is denied to the public but objects are public, the door is "the exact link of one file" (🟡).
- Public access block off, with no policy or ACL that grants a read, is a note, not a finding.
- A file the product already shows everyone is a 🟢 impact. A draft, chat image, contract, invoice or screenshot of an internal page is 🔴. A public **write** to a bucket is a finding even for marketing images if the site serves those files.

## IAM and roles

```bash
aws lambda get-function-configuration --function-name <fn> --query Role
aws iam list-attached-role-policies --role-name <role>
aws iam list-role-policies --role-name <role>
aws iam get-role-policy --role-name <role> --policy-name <p>
aws iam list-users
aws iam list-access-keys --user-name <u>                        # key age and status, not secrets
```

- A role wider than its job is Low unless a stranger can already run their own code inside that function.
- Long-lived access keys for a user that a server or edge function uses: record age and scope.

## Cognito

```bash
aws cognito-identity list-identity-pools --max-results 60
aws cognito-identity describe-identity-pool --identity-pool-id <id>   # AllowUnauthenticatedIdentities
aws cognito-identity get-identity-pool-roles --identity-pool-id <id>
```

- Unauthenticated identities with a role that can read data are a door that needs nothing.
- A user pool that lets users write a custom attribute used for authorisation (role, tenant) is a self-promotion path.

## Network

```bash
aws ec2 describe-security-groups --query 'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]]'
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,PubliclyAccessible]'
```

- Ports 80 and 443 on a public load balancer are the site.
- Any other port open to the world is rated by what listens there.
- A database port open to the world is Critical only when this run shows the database is publicly accessible and accepts connections from anywhere; otherwise it is a lead you list as not rated.

## Secrets

```bash
aws secretsmanager list-secrets --query 'SecretList[].Name'
aws ssm describe-parameters --query 'Parameters[].Name'
```

Names only. Never `get-secret-value`, never `get-parameter --with-decryption`.
