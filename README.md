# Crunchbase for Google Antigravity

Use the Crunchbase MCP server to research private companies, funding rounds, and investors from Antigravity.

## Requirements

- Run the Antigravity App, CLI, or IDE locally with support for Client ID Metadata Documents (CIMD). Google introduced this support in release 2.6.0. [Antigravity MCP authentication](https://antigravity.google/docs/mcp/#client-id-metadata-document-cimd)
- Use a Crunchbase account with access to Crunchbase MCP. [Getting started with Crunchbase MCP](https://data.crunchbase.com/docs/getting-started-with-mcp)

## Install

Install from GitHub with the Antigravity CLI.

```sh
agy plugin install https://github.com/crunchbase/crunchbase-antigravity-plugin
```

To install from a local checkout, run these commands from the repository root.

```sh
agy plugin validate --strict .
agy plugin install .
```

The CLI installs the plugin globally for the local App, CLI, and IDE. To limit the plugin to one workspace, place the checkout in `.agents/plugins/crunchbase` at the workspace root. [Antigravity plugin installation](https://antigravity.google/docs/plugins/#managing-plugins-by-surface)

## Sign in and run your first query

1. Open a new local Antigravity conversation. Find Crunchbase under **Customizations → Installed** in the App, `/plugin` in the CLI, or **Customizations** in the IDE agent side panel.
2. Choose **Sign in** for the Crunchbase MCP server. Sign in to Crunchbase in your browser and authorize the connection. If Antigravity asks for an authorization code, copy the code from the browser back into Antigravity. Antigravity discovers OAuth settings automatically.
3. Select the starter prompt on the plugin’s detail page in the App, or paste it into your conversation in the CLI or IDE.

> Use Crunchbase to find Anthropic's latest funding round. Give the announcement date, round type, amount, and lead investors, and link to the Crunchbase source. Flag any undisclosed details.

Check that the conversation shows a Crunchbase MCP tool call and links to the Crunchbase source for the round.

## License

[MIT](LICENSE)
