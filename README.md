# Kabeen for Claude

Kabeen is a French SaaS management and application mapping platform for IT departments. This plugin connects Claude to your Kabeen workspace so you can ask questions about your information system and keep its inventory up to date in plain language.

## What it does

- **Application portfolio**: find critical, phased-out or refused applications, their owners, lifecycle, contracts and technologies.
- **Shadow IT**: review auto-discovered applications and unidentified web domains.
- **Usage and costs**: adoption and satisfaction by application or team, TCO, budgets and upcoming renewals.
- **Data and infrastructure**: data objects, application-to-application flows, servers, networks, cloud resources and workstations.
- **Organization**: teams and team groups, responsibilities and workspace members.
- **Changes**: create or edit applications, flows, data objects and servers, create teams and team groups, after you confirm each change.

## What it contains

- A connector to the Kabeen MCP server at `https://api.kabeen.io/mcp` (Streamable HTTP).
- A `kabeen` skill that tells Claude how to use the Kabeen tools reliably: which tool answers which question, how Kabeen's data model works, and to confirm every write with you first.

The plugin runs no local code and contacts no other service.

## Requirements

A Kabeen account. The first time Claude uses a Kabeen tool, a browser window opens: sign in to Kabeen, choose the workspace and select **Authorize** (OAuth 2.1). Claude then sees exactly what your Kabeen role allows, and nothing more. You can revoke access at any time from Kabeen.

## Data and privacy

Claude sends your requests to `api.kabeen.io` and receives the matching workspace data. Every change made through the plugin is recorded in the workspace audit history. Kabeen's privacy policy: <https://www.kabeen.io/en/legal/privacy>. Terms: <https://www.kabeen.io/en/legal/cgvu>.

## Support

Documentation: <https://www.kabeen.io/en/docs/integration/mcp/overview>. Contact: <https://www.kabeen.io/en/contact>.
