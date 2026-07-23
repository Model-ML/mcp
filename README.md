# Model ML MCP Server

The Model ML MCP server lets any [Model Context Protocol](https://modelcontextprotocol.io) client (Claude, ChatGPT, and other MCP-compatible tools) work with Model ML, our AI analyst for financial and professional work. From your MCP client you can send Model ML a task in plain language and it will research the web, news, filings, companies, financial markets, and contacts, read files you upload, run analysis, and produce PowerPoint, Excel, and Word deliverables.

## Endpoint

```
https://mcp.modelml.com/mcp
```

It is a remote MCP server over streamable HTTP. There is nothing to install.

## Authentication

The server uses OAuth 2.0. When you add the connector, your MCP client walks you through a standard Model ML sign-in, and every request is authorized with a short-lived bearer token:

```
Authorization: Bearer <access token>
```

Access is scoped to your own Model ML user and organization: the connector can only see and do what you can already do in Model ML. It is the same identity you use for the Model ML web app. Static API keys and internal service credentials are not accepted.

Dynamic Client Registration is supported, so most clients can connect without manual setup.

## Connecting

1. In your MCP client, add a custom connector / MCP server pointing at `https://mcp.modelml.com/mcp`.
2. Complete the Model ML sign-in when prompted.
3. The Model ML tools become available in that client.

If your organization uses Model ML through a managed workspace, an administrator may add this connector for everyone.

Step-by-step instructions for ChatGPT and Claude, including workspace admin setup, are in [docs/connect-chatgpt-and-claude.md](docs/connect-chatgpt-and-claude.md).

## Tools

The server exposes a small, focused set of tools.

**Run the analyst**
- `modelml_agent_run` — send a task in plain language and start a run (runs are asynchronous and usually take one to a few minutes).
- `modelml_agent_get_run` — wait for and fetch a run's result.
- `modelml_agent_list_runs` — find recent runs if a run or thread reference is lost.
- `modelml_agent_cancel_run` — cancel an active run.

**Provide input files**
- `modelml_file_create_upload` — get a direct upload target for a file up to 200 MB (upload the bytes, then complete it).
- `modelml_file_complete_upload` — finish a direct upload and queue the file for the agent to read.
- `modelml_file_upload` — upload a small file (up to 10 MB) inline.
- `modelml_file_get` — check whether an uploaded file is ready.

**Retrieve outputs**
- `modelml_artifact_download` — get a short-lived download link for a deliverable produced by a run.

## A typical session

1. (Optional) Upload any input files and wait until they are ready.
2. Call `modelml_agent_run` with your task, attaching file IDs if needed.
3. Poll `modelml_agent_get_run` until the run finishes.
4. Download any resulting deliverables with `modelml_artifact_download`.

## For IT administrators

- Access requires an authenticated Model ML user in your organization; the connector never exposes data outside your organization.
- What the agent can do inside a run follows your organization's Model ML tool policy, so tools your organization has disabled are not available through the connector either.
- The server exposes only the tools listed above. It does not accept static API keys or service credentials.

## Support

For access questions or support, contact your Model ML representative.
