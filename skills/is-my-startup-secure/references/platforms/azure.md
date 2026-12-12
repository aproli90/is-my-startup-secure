# Azure

Use a read-only identity: **Reader** plus **Security Reader** on each subscription. You do not need any key, connection-string or data-plane role. Run every command for each subscription in the inventory (`az account set --subscription <id>`).

Several Azure commands print secrets. **Never run** `az functionapp keys list`, `az functionapp function keys list`, `az webapp config appsettings list`, `az functionapp config appsettings list`, `az storage account keys list`, `az storage account show-connection-string`, `az cosmosdb keys list`, `az keyvault secret show`. App settings hold connection strings; if you must see which settings exist, read their names from infrastructure code instead.

## Functions and App Service

```bash
az functionapp list --query "[].{name:name, rg:resourceGroup, state:state, host:defaultHostName}" -o table
az functionapp function list -g <rg> -n <app> --query "[].{name:name, bindings:config.bindings}"
az webapp auth show -g <rg> -n <app>            # App Service authentication ("Easy Auth") on or off
az webapp list --query "[].{name:name, host:defaultHostName, httpsOnly:httpsOnly}" -o table
```

- An HTTP trigger with `authLevel: anonymous` (in `function.json` or `app.http(..., { authLevel: 'anonymous' })`) has no platform caller check. It is a lead: read the handler.
- `function` or `admin` auth levels need a function key in the URL. That key is a long secret, so the door is 🟢 unless the key is shipped in a client app or bundle; search the code for `?code=` and `x-functions-key`.
- Easy Auth on the app protects every route unless excluded paths say otherwise; read the excluded paths.

## API Management

```bash
az apim list --query "[].{name:name, rg:resourceGroup}" -o table
az apim api list -g <rg> -n <apim> --query "[].{name:name, path:path, subscriptionRequired:subscriptionRequired}" -o table
```

`subscriptionRequired: false` with no JWT validation policy is a lead. A backend that is also public on its own URL is not protected by APIM.

## Storage

```bash
az storage account list --query "[].{name:name, rg:resourceGroup, allowBlobPublicAccess:allowBlobPublicAccess, publicNetworkAccess:publicNetworkAccess}" -o table
az storage container-rm list --storage-account <account> -g <rg> --query "[].{name:name, publicAccess:publicAccess}" -o table
```

- `allowBlobPublicAccess: false` at the account closes every container; note it.
- Container `publicAccess: Container` = anyone can list and read; `Blob` = anyone with an object's exact URL can read (🟡 door).
- SAS links in code or bundles: long-lived account SAS tokens are server secrets.
- Rate by what the container holds, as for any file store.

## Databases

```bash
# Azure SQL
az sql server list --query "[].{name:name, rg:resourceGroup, publicNetworkAccess:publicNetworkAccess}" -o table
az sql server firewall-rule list -g <rg> -s <server> -o table
# PostgreSQL / MySQL flexible server
az postgres flexible-server list -o table
az postgres flexible-server firewall-rule list -g <rg> -n <server> -o table
az mysql flexible-server firewall-rule list -g <rg> -n <server> -o table
# Cosmos DB
az cosmosdb list --query "[].{name:name, publicNetworkAccess:publicNetworkAccess, ipRules:ipRules}" -o json
```

- A firewall rule from `0.0.0.0` to `255.255.255.255` lets any address try to connect.
- A rule from `0.0.0.0` to `0.0.0.0` ("Allow Azure services") lets **any** Azure customer's resources try to connect, not just yours. Note it as a lead.
- A connection string or Cosmos key in a client bundle is the door; rate by what the database holds.
- For Postgres access rules and functions, also use `supabase.md` (the SQL works on any Postgres).

## Network

```bash
az network nsg list --query "[].{name:name, rg:resourceGroup}" -o table
az network nsg rule list -g <rg> --nsg-name <nsg> --query "[?access=='Allow' && direction=='Inbound' && (sourceAddressPrefix=='*' || sourceAddressPrefix=='Internet')]" -o table
```

80 and 443 on a public front door or gateway are the site. Anything else open to the internet is rated by what listens there (RDP 3389 and SSH 22 on a VM are common).

## Identity

```bash
az role assignment list --all --query "[?roleDefinitionName=='Owner' || roleDefinitionName=='Contributor'].{who:principalName, role:roleDefinitionName, scope:scope}" -o table
```

- Service principals with Owner or Contributor on the whole subscription that a function or CI uses: Low by itself, higher if its secret is in code.
- If the product uses Entra ID or Azure AD B2C for customer sign-in, check where roles come from (app roles or a database field the user can edit).

## Secrets

```bash
az keyvault list -o table
az keyvault secret list --vault-name <vault> --query "[].name" -o tsv     # names only, if your role allows
```

Never `az keyvault secret show`.
