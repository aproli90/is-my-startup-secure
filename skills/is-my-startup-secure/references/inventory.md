# Inventory

The inventory adds detail to each row of the confirmed coverage map (`coverage.md`), so the report says exactly what was read and how. A system missing here is a system nobody checked.

## Record for each system

| Kind | Record |
|---|---|
| Repo | name, local path, the commit you read; or "not checked out" |
| Deployed code with no repo | where it runs, and that you read the deployed copy (`code.md`) |
| Database | project or instance id, and the access you used (read-only connection, MCP server in read-only mode); or "not opened" |
| Cloud account | account, project or subscription id, regions, and the profile or login name actually used |
| Hosting | project name, which repo deploys there, which environments |
| File store | bucket or container name, which screens or jobs read or write it |
| Outside service | host name, which code calls it, whether each call costs money |
| Webhook | route, which provider calls it |

If reading turns up a system that is not on the map, add it and check with the user in one line before reviewing it.

## In the report

The inventory becomes the report's "What this run read" table, and every system not opened goes under "What this run did not open", with the reason.
