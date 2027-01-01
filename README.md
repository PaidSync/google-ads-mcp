# Google Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect Google Ads to Claude, ChatGPT, Cursor, Codex or any MCP client. The assistant reads your reports and makes the changes you ask for.

- **Address:** `https://mcp.paidsync.ai/mcp/google-ads`
- **Tools:** 150 (76 read, 70 change, 4 for the connection), all in [docs/tools.md](./docs/tools.md).
- **Setup:** sign in with OAuth, no Google Cloud project, developer token or code to run.
- **Plans:** a free plan, no card ([pricing](https://paidsync.ai/pricing)).

This address carries Google Ads only. For Google Ads together with Meta, LinkedIn, Microsoft Ads, GA4 and the rest, use the main address, `https://mcp.paidsync.ai/mcp` (14 platforms, 770+ tools, [setup](https://github.com/PaidSync/paidsync-mcp)), with the same login and plan. Add one of the two, not both. PaidSync is a third party, independent of Google.

## Prompts to try

1. "Where did my Google Ads waste money in the last 30 days, and how much could I recover?" (`get_wasted_spend_report`)
2. "Show the search terms from the last 30 days that cost the most without a single conversion." (`get_search_terms_report`)
3. "Which words in my search terms keep spending without converting? Preview adding them as negatives to my top campaign. Do not apply yet." (`analyze_search_term_ngrams`, `add_negative_keywords`)
4. "My monthly Google Ads budget is $5,000. Am I on track, and where will the month end?" (`get_budget_pacing`)
5. "Run a full audit of my Google Ads account and tell me what to fix first." (`run_account_audit`)

More: [examples/prompts.md](./examples/prompts.md).

## What it can do

- **Read.** Account, campaign, keyword, ad and search term reports, wasted spend, Quality Score, budget pacing, anomalies, Performance Max and Shopping results, policy issues, change history, conversion actions, and any read-only GAQL query (`run_gaql_query`).
- **Change.** Budgets, status, bidding and targets, location, radius and language targeting, keywords and negatives (campaign, ad group, account and existing shared lists), conversion actions and goals, sitelinks, callouts and other assets, exclusions.
- **Create.** Search, Performance Max and Shopping campaigns, a whole Search build in one go (`create_search_build`), ad groups, responsive search ads, Performance Max asset groups, and ads in an existing Demand Gen ad group.
- **Accounts.** One connection holds several Google logins and works through manager (MCC) accounts, nested ones included.

## Limits

- Another 55 Google Ads change tools are not listed on this address, among them Display and Demand Gen campaigns, experiments, ad schedules, device bids, portfolio bidding strategies, customer lists and offline conversion uploads. Use the main address, `https://mcp.paidsync.ai/mcp`, for those.
- Video campaigns have to be made in Google Ads, because Google's API does not allow it.
- Reach planning and Audience Insights are listed but [do not work today](./docs/troubleshooting.md#reach-planning-or-audience-insights-says-it-is-not-available).
- A new Search campaign starts paused and Search-only (search partners and Display off).
- Removing a campaign, ad group or ad is permanent. Pause it if you may want it back.
- Keyword Planner ideas (`research_keywords`) return nothing on new or unfunded Google Ads accounts.
- Change history covers the last 30 days, because Google keeps no more.
- Reports need read access, changes Standard or Admin access in Google Ads.
- An API key (headless use) can read, but applying a Google Ads change needs the OAuth sign-in.

## Checks before changes

These apply in every app. They are defaults, not locks: the assistant can change a live campaign when you ask.

- **Preview first.** All 70 change tools return a preview by default (`dry_run`) and change nothing until a second, explicit call.
- **Confirmation.** Pausing, enabling, removing and budget changes also refuse to run without `confirm_destructive`. A daily budget change of more than 50% needs one more confirmation.
- **Safe starting state.** New campaigns start paused.
- **Your app's own question.** Keep it on for tools that spend money.
- **Tokens.** Your Google token is kept encrypted in Google Cloud in the United States and deleted when you disconnect. Google's self-hosted server below keeps it with you.

## Set up

```
https://mcp.paidsync.ai/mcp/google-ads
```

Every app uses this address and opens a PaidSync sign-in on the first call. Signing in with Google creates an account if you have none; for email, [sign up](https://paidsync.ai/signup) first.

**Claude (claude.ai and Claude Desktop).** Open Customize, then Connectors, click `+`, choose Add custom connector and paste the address. Keep OAuth as the sign-in method, click Connect and press Approve. On Team and Enterprise, an Owner adds it under Organization settings first, and Claude's free plan has room for one custom connector ([Claude's guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). To skip the address and get all 14 platforms, connect [PaidSync from Claude's directory](https://claude.ai/directory/connectors/paidsync-mcpp).

**ChatGPT.** In ChatGPT this address lists 76 tools, and only two of them change something in the account: one builds a paused Search campaign, the other turns that build on. The listed app has more change tools, so use it if you want to edit campaigns from ChatGPT. Install the [PaidSync app](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc) from Plugins (developer: Advanced Technology Labs LLC, the company behind PaidSync). To add only this address, use ChatGPT on the web and choose Add custom MCP server under Plugins ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)).

**Claude Code.** Add the server, then type `/mcp` in a session and sign in. More options: [examples/claude_code.md](./examples/claude_code.md). As a plugin: `/plugin install paidsync-google-ads --marketplace PaidSync/google-ads-mcp`, unless you already have one of PaidSync's plugins from Claude's store, which bring the main address.

```bash
claude mcp add --transport http paidsync-google-ads https://mcp.paidsync.ai/mcp/google-ads
```

**Cursor.** Put this in `.cursor/mcp.json` (one project) or `~/.cursor/mcp.json` (all projects), then sign in from Customize, or from Settings, MCP in older versions:

```json
{
  "mcpServers": {
    "paidsync-google-ads": { "url": "https://mcp.paidsync.ai/mcp/google-ads" }
  }
}
```

**Codex.** Add this to `~/.codex/config.toml` and run `codex mcp login paidsync-google-ads`. Its last line makes Codex ask before every change:

```toml
[mcp_servers.paidsync-google-ads]
url = "https://mcp.paidsync.ai/mcp/google-ads"
default_tools_approval_mode = "writes"
```

**Gemini CLI.** Install the extension, then sign in with `/mcp auth paidsync-google-ads`:

```bash
gemini extensions install https://github.com/PaidSync/google-ads-mcp
```

**Then connect the ad account.** Say "Connect my Google Ads" and open the link. You sign in on Google's page, so PaidSync never sees the password. Pick the login that opens your account or manager account, then check with "List my Google Ads accounts".

Files for these apps, Devin and Windsurf: [examples](./examples). For an AI agent: [llms-install.md](./llms-install.md). Problems: [docs/troubleshooting.md](./docs/troubleshooting.md).

## Local help server

Not signed in yet? [help-server](./help-server/server.mjs) is a small MCP server that you run yourself. An assistant can ask it which of the 150 tools fits a job or how to get past an error. It answers from the files here. It has no login and cannot open Google Ads. In a clone, with Node.js 20 or newer:

```bash
claude mcp add google-ads-help -- node "$PWD/help-server/server.mjs"
```

Or use the [Dockerfile](./Dockerfile).

## How it compares with Google's own server

Google publishes a free, open-source [Google Ads MCP server](https://github.com/googleads/google-ads-mcp) (Apache-2.0) that you run yourself. Its README, read on 1 January 2027, lists nine tools, [named here](./docs/google-server.md). [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says it can't create, modify, pause or enable campaigns, ad groups, ads, budgets or bids, or manage positive keywords.

| | Google's server | This server (PaidSync) |
|---|---|---|
| Hosting | You run it (local stdio or your own HTTP deployment) | Hosted, one URL |
| Source | Open source, Apache-2.0 | Server source not published |
| Tools | 9 (3 read, 6 that change assets, labels and negative keywords) | 150 on this address ([list](./docs/tools.md)) |
| Campaign, ad group, ad, budget and bid changes | Not supported, per Google's page | Yes, with a preview |
| Labels | Creates, edits and attaches them | Lists them here; changes are on the main address |
| Negative keywords | Yes, and creates shared lists | Yes, and adds to shared lists; new lists are on the main address |
| Setup | Google Cloud project and [credentials](./docs/google-server.md), then local pipx, a container or an HTTP deployment | Sign in with OAuth |
| Tokens | With you | With PaidSync, encrypted |
| Cost | Free | A free plan, no card, then paid plans |

## Questions

### Which Google Ads MCP server should I use?

Google's own, free and open source, if you want to host it and only read or change assets, labels and negatives. This one also changes campaigns, budgets, bids and keywords.

### Do I need a Google Ads developer token?

No. PaidSync uses its own API access, and you sign in on Google's consent screen. [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says Google sunset developer tokens on September 9, 2026, and that the Google Cloud project behind your credentials now sets your API access level.

### Does it work with manager (MCC) accounts?

Yes. Sign in with the login that opens the manager account. `list_accounts` shows the client accounts and `set_active_account` picks one.

## Sources and help

Tools were counted on 1 January 2027; your app's own list wins if it differs.

Setup guides: [Claude](https://paidsync.ai/connect/google-ads-to-claude), [ChatGPT](https://paidsync.ai/connect/google-ads-to-chatgpt), [Claude Code](https://paidsync.ai/connect/google-ads-to-claude-code), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/google-ads-mcp](https://paidsync.ai/google-ads-mcp).

Tool failing or missing? [Open an issue](../../issues/new) without tokens or customer data ([how](./CONTRIBUTING.md)). Account questions: support@paidsync.ai.

These files: [MIT](./LICENSE). The server's source is not published.
