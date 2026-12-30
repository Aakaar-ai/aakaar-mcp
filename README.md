# Aakaar MCP

The Aakaar MCP lets AI assistants such as Claude and ChatGPT work with your Amazon seller and Amazon Ads data through [Aakaar AI](https://aakaarai.com). You ask questions in plain English, and the assistant pulls the numbers from your connected Amazon accounts.

This repository holds documentation only. The server is hosted by Aakaar AI, and there is nothing to install or run locally.

## Server URL

```
https://mcp.aakaarai.com/mcp
```

Transport: remote MCP over HTTP. Sign-in: OAuth (see below).

## What you can do

The server has 60+ tools, a prompt library and approval-gated actions. It covers:

- **Amazon Ads:** Sponsored Products, Sponsored Brands, Sponsored Display and DSP.
- **Seller Central:** orders, inventory, FBA fees, returns, listings and profit after fees.
- **Vendor Central:** shipped revenue, margin, purchase orders and forecasts.
- **Brand Analytics:** search query performance and search terms.
- **Amazon Marketing Cloud (AMC):** path-to-purchase and overlap analyses, and building audiences. This needs an AMC instance linked to your Amazon Ads account.
- **Market intelligence:** keyword search volume, who holds the top positions for large keywords, and category growth, next to your own data.
- **History and freshness:** hourly ad metrics, new orders within minutes, and 1 to 2 years of stored history.
- **Marketplaces:** 23 Amazon marketplaces through one connection. Agencies can switch between brands by name.

Examples of outcome-level tools: `get_account_health_report`, `get_asin_profitability_report`, `create_amc_audience`.

Example questions:

- "Give me a health check of my Amazon account for the last 30 days."
- "Why did my ACoS jump last week?"
- "Which high-volume keywords in my category am I not bidding on?"

**Changes are approval-gated.** The assistant can change bids and budgets, add negative keywords, create and update campaigns, update listings and build AMC audiences, but only after you approve each change. Aakaar logs each change with the prompt that asked for it, the time, and the before and after values, and it can be rolled back where Amazon allows.

Aakaar also publishes a free prompt library on [aakaarai.com/mcp](https://aakaarai.com/mcp).

## Sign in

The server uses OAuth 2.1 with PKCE and dynamic client registration:

1. Add the server URL in your MCP client.
2. Your client sends you to Aakaar to sign in and approve access.
3. You are redirected back and connected.

No API keys are pasted into the client. Aakaar takes your identity from the authenticated session, never from parameters the model sends.

You need an Aakaar account (there is a 14-day free trial) with your Amazon accounts connected.

## Setup

### Claude (claude.ai and Claude Desktop)

1. In Claude, click the add (+) icon, hover over **Add connector** and select **Add custom connector**.
2. Paste `https://mcp.aakaarai.com/mcp` as the Server URL, enter a name such as "Aakaar AI" and click **Continue**.
3. Review the connector settings, click **Add**, then finish signing in to Aakaar in the pop-up window.

### ChatGPT

Aakaar AI is an official ChatGPT plugin, so you don't need the server URL or Developer mode.

1. In ChatGPT, click **Plugins** in the left sidebar.
2. Search for "Aakaar AI" and open it, or go straight to the [plugin page](https://chatgpt.com/plugins/plugin_asdk_app_6af8fe1c26648191892c25d22bd6ab90).
3. Click **Install plugin**, then sign in to Aakaar and connect your Amazon account when asked.

### Grok

1. Go to [grok.com/connectors](https://grok.com/connectors), click **New Connector** and select **Custom**.
2. Paste `https://mcp.aakaarai.com/mcp` as the Server URL, enter a name such as "Aakaar AI" and click **Add Connector**.
3. Finish signing in to Aakaar in the pop-up window.

### Gemini

Google currently limits custom apps to personal Google Accounts, users 18 or over in the US, and English. **History** must be on.

1. On your computer, open [gemini.google.com](https://gemini.google.com) and go to **Settings**, then **Connected Apps**. If you don't see it, click **Personal Intelligence** first.
2. Under **Custom apps**, paste `https://mcp.aakaarai.com/mcp` as the MCP server URL and click **Next**.
3. Follow the on-screen instructions and sign in to Aakaar.

### Microsoft 365 Copilot

An admin adds the connector once for the organization.

1. In the [Microsoft 365 admin center](https://admin.microsoft.com), go to **Copilot**, then **Connectors**, and create a new connector for an MCP server.
2. Fill in the form and paste `https://mcp.aakaarai.com/mcp` as the server URL.
3. Choose OAuth 2.0 with dynamic client registration (DCR), click **Authorize**, sign in to Aakaar and create the connector.
4. In Microsoft 365 Copilot, each user connects Aakaar from their data sources and signs in.

### Cursor

1. Add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

   ```json
   {
     "mcpServers": {
       "aakaar": {
         "url": "https://mcp.aakaarai.com/mcp"
       }
     }
   }
   ```

2. Save the file and restart Cursor.
3. Open **Customize**, then **MCPs**, select Aakaar and sign in through your browser.

### GitHub Copilot CLI

```bash
copilot mcp add --transport http aakaar https://mcp.aakaarai.com/mcp
```

Start `copilot` and sign in to Aakaar when prompted. If it doesn't prompt you, run `/mcp auth aakaar`.

### Claude Code

```bash
claude mcp add --transport http aakaar https://mcp.aakaarai.com/mcp
```

Start `claude`, run `/mcp`, select **aakaar** and sign in through your browser.

### Codex

```bash
codex mcp add aakaar --url https://mcp.aakaarai.com/mcp
codex mcp login aakaar
```

If the first command already opened the sign-in page, you can skip the second.

### Other MCP clients

Any client that supports remote MCP over HTTP with OAuth can use the server URL above, as long as Aakaar accepts its sign-in redirect address. Local (`localhost`) redirects are accepted. If sign-in fails with `invalid_redirect_uri`, email support@aakaarai.com.

## Privacy and security

From what Aakaar states at [aakaarai.com/mcp](https://aakaarai.com/mcp):

- Sign-in uses OAuth 2.1 with PKCE. Tokens are scoped to the MCP, not a long-lived API key handed to the model.
- Access is scoped to the Amazon accounts you connect.
- Data is isolated per tenant, with encryption in transit and at rest.
- Every tool call is logged with a timestamp, and the audit log is exportable.
- Writes run only after you approve them.

See the [privacy policy](https://www.aakaarai.com/privacy-policy) and [terms of use](https://www.aakaarai.com/terms-and-conditions).

## Links

- Product page and setup guides: https://aakaarai.com/mcp
- Docs: https://www.aakaarai.com/docs
- Support: support@aakaarai.com
- Website: https://aakaarai.com

## License

The documentation in this repository is released under the [MIT License](LICENSE).
