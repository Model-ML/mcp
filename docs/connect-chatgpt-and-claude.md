# Connecting Model ML to ChatGPT and Claude

This guide walks through connecting the Model ML MCP server to the two most common MCP clients: Claude and ChatGPT. It is written for both end users and the workspace administrators who need to enable the connector first.

Once connected, you can ask Model ML questions directly from your chat client, for example company financials backed by our Global Filings library, and get answers with citation links back to the original source documents.

## What you need

- Your Model ML sign-in. Model ML has already provisioned accounts for your organization; when the connector asks you to sign in, use your usual Model ML credentials. If you cannot sign in, contact your Model ML representative.
- The endpoint URL:

  ```
  https://mcp.modelml.com/mcp
  ```

- A Claude or ChatGPT plan that supports custom connectors (details per client below).

No API keys, no installation. The server is a remote MCP server over streamable HTTP with OAuth 2.0 sign-in.

---

## Claude

### For organizations (Team / Enterprise plan)

An Owner adds the connector once for the whole workspace:

1. Go to **Organization settings > Connectors**.
2. Click **Add**, hover over **Custom**, and select **Web**.
3. Enter the server URL: `https://mcp.modelml.com/mcp`.
4. Click **Add**. No OAuth client ID or secret is needed; the server supports Dynamic Client Registration.

Each member then connects it to their own Model ML account:

1. Go to **Settings > Connectors** and find the Model ML connector (marked "Custom").
2. Click **Connect** and complete the Model ML sign-in in the browser.
3. In a chat, open the tools menu (the **+** button), choose **Connectors**, and toggle Model ML on.

### For individual users (Pro / Max plan)

1. Go to **Settings > Connectors**.
2. Click **+**, then **Add custom connector**.
3. Enter the server URL: `https://mcp.modelml.com/mcp` and click **Add**.
4. Click **Connect** and complete the Model ML sign-in.

### Claude Code (optional, for technical users)

```bash
claude mcp add --transport http modelml https://mcp.modelml.com/mcp
```

Then run `/mcp` inside Claude Code and authenticate via the browser prompt.

---

## ChatGPT

Custom MCP connectors in ChatGPT require developer mode.

### For workspace administrators (Business / Enterprise / Edu)

Custom MCP connectors are off by default in managed workspaces. An admin needs to:

1. Open the admin **Workspace Settings**, then **Permissions & Roles**.
2. Enable **developer mode / custom MCP connectors** (the "Connected Data" permission group).
3. Optionally restrict who can create connectors and review connectors before they reach the wider workspace. Enterprise and Edu plans support role-based access to published connectors.

### Adding the connector (any user, once enabled)

1. Go to **Settings > Connectors**.
2. Under **Advanced settings**, toggle **Developer mode** on.
3. Back in **Connectors**, click **Create** (or **Add custom connector**).
4. Fill in:
   - **Name**: Model ML
   - **MCP server URL**: `https://mcp.modelml.com/mcp`
   - **Authentication**: OAuth
5. Save, then complete the Model ML sign-in when prompted.

### Using it in ChatGPT

- In a chat, open the **+** menu, choose your Model ML connector, and ask your question.
- In deep research, Model ML can be selected as a source.
- ChatGPT asks you to confirm before it performs actions through the connector.

---

## Try it out

A good first prompt to verify everything works end to end:

> What was Nestle's revenue in the last reported period? Use Model ML and cite the filings.

What to expect:

- Runs are asynchronous and usually take one to a few minutes. The client polls Model ML in the background, so the answer can take a little longer than a normal chat reply.
- The answer includes citation links, inline and in a closing Sources list, that open the underlying filing pages in your browser.
- If you ask for a deliverable (a PowerPoint, Excel, or Word file), the reply includes a short-lived download link.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Sign-in completes but tool calls fail with "permission denied" | Your account is not provisioned for Model ML, or your organization does not have MCP access enabled. Contact your Model ML representative. |
| "... disabled for this organisation over the MCP server" | Your organization has switched off that capability (agent runs, file uploads, or artifact downloads) for the connector. Ask your Model ML admin. |
| The custom connector option is missing in Claude | Custom connectors need a Pro, Max, Team, or Enterprise plan; on Team/Enterprise only an Owner can add org-wide connectors. |
| The connector cannot be created in ChatGPT | A workspace admin has not enabled developer mode / custom MCP connectors for your workspace. |
| The answer takes a long time | Normal. Model ML runs a full research agent per question; typical runs take one to a few minutes. |
| Sign-in loops or an expired token error | Disconnect the connector in your client's settings and connect again to refresh the OAuth grant. |

## Security notes for IT administrators

- Authentication is OAuth 2.0 with Dynamic Client Registration and short-lived bearer tokens. Static API keys and service credentials are not accepted.
- Every request runs as the signed-in Model ML user; data access is scoped to that user's organization and permissions.
- The connector exposes only the tools listed in the [README](../README.md); what the agent can do inside a run follows your organization's Model ML tool policy.
- Model ML organization admins can disable agent runs, file uploads, or artifact downloads over MCP independently of web app access.

## Support

For access questions or support, contact your Model ML representative.
