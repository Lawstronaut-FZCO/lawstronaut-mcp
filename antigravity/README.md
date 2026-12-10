# Lawstronaut Legal Research for Antigravity

Use Lawstronaut's remote MCP server to find legislation, regulations and
court decisions, and retrieve links to official sources.

## Install and configure

From a checkout of this repository, run:

```shell
agy plugin validate --strict ./antigravity
agy plugin install ./antigravity
```

Open `/plugin` in Antigravity, enable Lawstronaut, and enter the OAuth 2.0
client ID and client secret issued for your Lawstronaut subscription.
For manual OAuth credentials, register
`https://antigravity.google/oauth-callback` as the redirect URI on the
Lawstronaut OAuth client. Keep credentials out of the repository and enter them
only in Antigravity's setup prompt.

Try: “Find the official text of the EU AI Act and link to the source.”

## Licence

The distributed Antigravity plugin, including its icon, is available under the
[MIT License](LICENSE). The hosted Lawstronaut MCP service, API and legal
database are separate commercial offerings and remain subject to a
subscription or other agreement.
