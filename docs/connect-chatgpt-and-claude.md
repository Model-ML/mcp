# Connecting Model ML to ChatGPT and Claude

This guide walks through connecting the Model ML MCP server to the two most common MCP clients: Claude and ChatGPT. It is written for both end users and the workspace administrators who need to enable the connector first.

Once connected, you can ask Model ML questions directly from your chat client, for example company financials backed by our Global Filings library, and get answers with citation links back to the original source documents.

## What you need

- Your Model ML sign-in. Model ML has already provisioned accounts for your organization; when the connector asks you to sign in, use your usual Model ML credentials. If you cannot sign in, contact your Model ML representative.
- The endpoint URL:

  ```
  https://mcp.modelml.com/mcp
  ```

- A supported plan: Claude Free, Pro, Max, Team, or Enterprise; or ChatGPT Pro, Business, Enterprise, or Edu. ChatGPT Pro supports read/search/fetch MCP apps, while full MCP capabilities require Business or Enterprise/Edu.

No API keys, no installation. The server is a remote MCP server over streamable HTTP with OAuth 2.0 sign-in.

---

## Claude

### For organizations (Team / Enterprise plan)

An Owner adds the connector once for the whole workspace:

1. Go to **Organization settings > Connectors**.
2. Click **Add**, hover over **Custom**, and select **Web**.
3. Enter the server URL: `https://mcp.modelml.com/mcp`.
4. Leave the OAuth client ID and secret under Advanced settings empty; the server supports Dynamic Client Registration.
5. Click **Add**.

Each member then connects it to their own Model ML account:

1. Go to **Customize > Connectors** and find the Model ML connector (marked "Custom").
2. Click **Connect** and complete the Model ML sign-in in the browser.
3. In a chat, open the tools menu (the **+** button), choose **Connectors**, and toggle Model ML on.

### For individual users

Custom connectors are available on Free, Pro, and Max plans (Free is limited to one custom connector):

1. Go to **Customize > Connectors**.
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

ChatGPT presents MCP integrations as **apps** (older interfaces and documentation say "connectors"). Creating a custom MCP app requires developer mode, and who can create and publish one depends on the plan:

- **Business**: only workspace admins/owners can use developer mode, create and test custom MCP apps, and publish them to the workspace.
- **Enterprise / Edu**: admins can authorize selected users to create and test apps via role-based access under **Workspace Settings > Permissions & Roles > Connected Data**, but only admins/owners can publish.
- **Pro**: individual users can connect custom MCP servers with read/search/fetch capabilities; full MCP functionality, including write and modify actions, requires Business or Enterprise/Edu.

### Creating the app (admin, or a user authorized for developer mode)

1. Go to **Settings > Apps** and, under **Advanced settings**, toggle **Developer mode** on.
2. Back in **Settings > Apps**, click **Create**.
3. Fill in:
   - **Name**: Model ML
   - **MCP server URL**: `https://mcp.modelml.com/mcp`
   - **Authentication**: OAuth
4. Run **Scan Tools**. When prompted during the scan, complete the Model ML sign-in to authorize the OAuth connection.
5. Create the app. On Business/Enterprise/Edu, an admin can then publish it to the workspace from **Workspace Settings > Apps** so other members can use it.

### Using it in ChatGPT

- In a chat, open the **+** menu, choose the Model ML app, and ask your question.
- Deep research can use the app for read and fetch actions only.
- Depending on your app permissions and the action being performed, ChatGPT may ask for confirmation before using the app, particularly for important write or modify actions.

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
| The custom connector option is missing in Claude | On Team/Enterprise only an Owner can add org-wide connectors; on the Free plan you are limited to one custom connector. |
| The app cannot be created in ChatGPT | Developer mode is admin/owner-only on Business, and on Enterprise/Edu you need to be authorized under Permissions & Roles > Connected Data. Ask your workspace admin. |
| The answer takes a long time | Normal. Model ML runs a full research agent per question; typical runs take one to a few minutes. |
| Sign-in loops or an expired token error | Disconnect the connector in your client's settings and connect again to refresh the OAuth grant. |

## Security notes for IT administrators

- Authentication is OAuth 2.0 with Dynamic Client Registration and short-lived bearer tokens. Static API keys and service credentials are not accepted.
- Every request runs as the signed-in Model ML user; data access is scoped to that user's organization and permissions.
- The connector exposes only the tools listed in the [README](../README.md); what the agent can do inside a run follows your organization's Model ML tool policy.
- Model ML organization admins can disable agent runs, file uploads, or artifact downloads over MCP independently of web app access.

## Support

For access questions or support, contact your Model ML representative.
