# Google Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect Google Ads to Claude, ChatGPT, Cursor, Codex or any MCP client. The assistant reads your reports and makes the changes you ask for.

- **Address:** `https://mcp.paidsync.ai/mcp/google-ads`
- **Tools:** 150 Google Ads tools (76 read, 70 change, 4 for the connection). Each one is described in [docs/tools.md](./docs/tools.md).
- **Setup:** sign in with OAuth, no Google Cloud project, developer token or code to run.
- **Plans:** a free plan, no card ([pricing](https://paidsync.ai/pricing)).

This address carries Google Ads only. To reach Google Ads together with Meta, LinkedIn, Microsoft Ads, GA4 and the rest, use the main address, `https://mcp.paidsync.ai/mcp` (14 platforms, 770+ tools, [setup](https://github.com/PaidSync/paidsync-mcp)). The login and plan are the same. Add one of the two, or every Google Ads tool shows up twice. PaidSync is a third party, independent of Google.

## Prompts to try

1. "Where did my Google Ads waste money in the last 30 days, and how much could I recover?" (`get_wasted_spend_report`)
2. "Show the search terms from the last 30 days that cost the most without a single conversion." (`get_search_terms_report`)
3. "Which words in my search terms keep spending without converting? Preview adding them as negatives to my top campaign. Do not apply yet." (`analyze_search_term_ngrams`, `add_negative_keywords`)
4. "My monthly Google Ads budget is $5,000. Am I on track, and where will the month end?" (`get_budget_pacing`)
5. "Run a full audit of my Google Ads account and tell me what to fix first." (`run_account_audit`)

More in [examples/prompts.md](./examples/prompts.md).

## What it can do

- **Read.** Account, campaign, keyword, ad and search term reports, wasted spend, Quality Score, budget pacing, anomalies, Performance Max and Shopping results, policy issues, change history, conversion actions, and any read-only GAQL query (`run_gaql_query`).
- **Change.** Budgets, status, bidding and targets, location, radius and language targeting, keywords and negatives (campaign, ad group, account and existing shared lists), conversion actions and goals, sitelinks, callouts and other assets, exclusions.
- **Create.** Search, Performance Max and Shopping campaigns, a whole Search build in one go (`create_search_build`), ad groups, responsive search ads, Performance Max asset groups, and ads in an existing Demand Gen ad group.
- **Accounts.** One connection holds several Google logins and works through manager (MCC) accounts, nested ones included. `list_accounts` shows them and `set_active_account` picks one.

## Limits

- Another 55 Google Ads change tools are not listed on this address, among them Display and Demand Gen campaigns, experiments, ad schedules, device bids, portfolio bidding strategies, customer lists and offline conversion uploads. Use the main address, `https://mcp.paidsync.ai/mcp`, for those.
- Video campaigns cannot be created, because Google's API does not allow it. Make them in Google Ads.
- Reach planning and Audience Insights (`list_plannable_locations`, `list_plannable_products`, `generate_reach_forecast`, `get_audience_insights`) are listed but do not work today: Google has not opened them to PaidSync, and the tools say so.
- A new Search campaign starts paused and Search-only (search partners and Display off).
- Removing a campaign, ad group or ad is permanent in Google Ads. Pause it if you may want it back.
- Keyword Planner ideas (`research_keywords`) return nothing on new or unfunded Google Ads accounts.
- Change history covers the last 30 days, because Google keeps no more.
- Reports need read access on the account. Changes need Standard or Admin access in Google Ads.
- An API key (headless use) can read, but applying a Google Ads change needs the OAuth sign-in.

## Checks before changes

The PaidSync server applies these whichever app you use. They are defaults, not locks: the assistant can change a live campaign when you ask it to.

- **Preview first.** All 70 change tools return a preview by default (`dry_run`) and change nothing until a second, explicit call.
- **Confirmation.** Pausing, enabling, removing and budget changes also refuse to run without `confirm_destructive`. A daily budget change of more than 50% needs one more confirmation.
- **Safe starting state.** New campaigns start paused.
- **Your app's own question.** Claude, ChatGPT, Cursor and Codex can each ask before a tool runs. Leave that on for tools that spend money.
- **Tokens.** PaidSync keeps your Google token encrypted in Google Cloud in the United States and deletes it when you disconnect. If that does not suit you, Google's self-hosted server below keeps it with you.

## Set up

```
https://mcp.paidsync.ai/mcp/google-ads
```

Use this one address in every app. The app opens a PaidSync sign-in the first time it calls the server. Signing in with Google creates a PaidSync account if you have none; for email and password, [sign up](https://paidsync.ai/signup) first.

**Claude (claude.ai and Claude Desktop).** Open Customize, then Connectors, click `+`, choose Add custom connector and paste the address. Keep OAuth as the sign-in method, click Connect and press Approve. On Team and Enterprise, an Owner adds it under Organization settings first, and Claude's free plan has room for one custom connector ([Claude's guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). To skip the address and get all 14 platforms, connect [PaidSync from Claude's directory](https://claude.ai/directory/connectors/paidsync-mcpp).

**ChatGPT.** In ChatGPT this address lists 76 tools, and only two of them change something in the account: one builds a paused Search campaign, the other turns that build on. The listed app has more change tools, so use it if you want to edit campaigns from ChatGPT. Install the [PaidSync app](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc) from Plugins; its developer shows as Advanced Technology Labs LLC, the company behind PaidSync. To add only this address, use ChatGPT on the web and choose Add custom MCP server under Plugins ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)).

**Claude Code.** Add the server, then type `/mcp` in a session and sign in. `--scope user` makes it available in every project, `--scope project` writes a `.mcp.json` you can share.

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

**Codex.** Add this to `~/.codex/config.toml` and run `codex mcp login paidsync-google-ads`. The last line makes Codex ask before any tool that is not read-only:

```toml
[mcp_servers.paidsync-google-ads]
url = "https://mcp.paidsync.ai/mcp/google-ads"
default_tools_approval_mode = "writes"
```

**Then connect the ad account.** Say "Connect my Google Ads" and open the link. You sign in on Google's page, so PaidSync never sees the password. Use the Google login that opens your account or your manager account, then check with "List my Google Ads accounts".

Ready-made files, Devin and Windsurf included, are in [examples](./examples). An AI agent can follow [llms-install.md](./llms-install.md). An account that does not show, a sign-in that loops or an empty tool list: [troubleshooting](https://github.com/PaidSync/paidsync-mcp/blob/main/TROUBLESHOOTING.md).

## How it compares with Google's own server

Google publishes a free, open-source [Google Ads MCP server](https://github.com/googleads/google-ads-mcp) (Apache-2.0) that you run yourself. Its README, read on 1 January 2027, lists nine tools: three that read (`search_search` for GAQL queries, `metadata_get_resource_metadata`, `customers_list_accessible_customers`) and six that change things (`assets_create_asset`, `assets_upload_video_asset` (local stdio only), `labels_manage_labels`, `labels_manage_label_associations`, `criteria_manage_negative_keywords`, `criteria_manage_shared_negative_sets`), each behind a propose-and-confirm step with a checksum. [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says it can't create, modify, pause or enable campaigns, ad groups, ads, budgets or bids, or manage positive keywords. It needs a Google Cloud project with the Google Ads API enabled and Application Default Credentials (or an OAuth client for its HTTP deployment).

| | Google's server | This server (PaidSync) |
|---|---|---|
| Hosting | You run it (local stdio or your own HTTP deployment) | Hosted, one URL |
| Source | Open source, Apache-2.0 | Server source not published |
| Tools | 9 (3 read, 6 that change assets, labels and negative keywords) | 150 on this address ([list](./docs/tools.md)) |
| Campaign, ad group, ad, budget and bid changes | Not supported, per Google's page | Yes, with a preview |
| Labels | Creates, edits and attaches them | Lists them here; changes are on the main address |
| Negative keywords | Yes, and creates shared negative lists | Yes, and adds to existing shared lists; new lists are on the main address |
| Setup | Google Cloud project and credentials, then local pipx, a container or an HTTP deployment | Sign in with OAuth |
| Where the tokens are | With you | With PaidSync, encrypted, in the United States |
| Cost | Free | A free plan, no card, then paid plans ([pricing](https://paidsync.ai/pricing)) |

Pick Google's server if you want to host the code yourself, keep tokens in your own project, and mainly read data or manage assets, labels and negative keywords. Pick this one if you want a hosted server that also changes campaigns, budgets, bids and keywords.

## Questions

### Which Google Ads MCP server should I use?

It depends on the job. For self-hosting, read access and asset, label or negative keyword changes, [Google's own server](https://github.com/googleads/google-ads-mcp) is free and open source. This one is hosted and also changes campaigns, budgets, bids and keywords. Compare the tool lists against the tasks you run.

### Do I need a Google Ads developer token?

No. PaidSync uses its own API access, and you sign in on Google's consent screen. [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says Google sunset developer tokens on September 9, 2026, and that the Google Cloud project behind your credentials now sets your API access level.

### Does it work with manager (MCC) accounts?

Yes. Sign in with the Google login that opens the manager account, then list and pick the client account to work on.

## Sources and help

Tools were counted on 1 January 2027 and your app's own list wins if it differs. Google's [README](https://github.com/googleads/google-ads-mcp#available-tools) and [server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) were read the same day.

Setup guides: [Claude](https://paidsync.ai/connect/google-ads-to-claude), [ChatGPT](https://paidsync.ai/connect/google-ads-to-chatgpt), [Claude Code](https://paidsync.ai/connect/google-ads-to-claude-code), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/google-ads-mcp](https://paidsync.ai/google-ads-mcp).

A tool that fails or is missing: [open an issue](../../issues/new), see [CONTRIBUTING.md](./CONTRIBUTING.md). Keep tokens and customer data out of it. Account questions go to support@paidsync.ai.

Contents of this repository: MIT, see [LICENSE](./LICENSE). The server is hosted by PaidSync and its source is not published here.
