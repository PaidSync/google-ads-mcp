# Google Ads MCP server for Claude, ChatGPT, Cursor and Codex (hosted by PaidSync)

Connect Google Ads to Claude, ChatGPT, Cursor, Codex or any MCP client, and let the assistant read your reports and make the changes you approve.
This repo documents PaidSync's hosted Google Ads MCP server: 150+ Google Ads tools on one address, `https://mcp.paidsync.ai/mcp`, with no Google Cloud project, developer token or code to run. Free for 100 tasks a month with no card. This repo holds the setup, configs and examples; the server is hosted and its source is not published here.

## Quickstart

The server address is the same for every client.

```
https://mcp.paidsync.ai/mcp
```

There is no API key in the address and nothing to install or host. Each client signs you in to PaidSync with OAuth the first time it calls the server. New to PaidSync? Signing in with Google creates the account; for email and password, sign up at [paidsync.ai/signup](https://paidsync.ai/signup) first.

### Claude (claude.ai and Claude Desktop)

1. Open [PaidSync in the Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) and click Connect. Or open Customize, then Connectors, click `+`, search `PaidSync` and click Connect.
2. Sign in to PaidSync and press Approve.
3. On a client with no directory, add a custom connector with the server address above instead. On a Team or Enterprise plan, an Owner adds it first under Organization settings, then Connectors.

### ChatGPT

1. The PaidSync app is listed in ChatGPT's directory. Open the [PaidSync listing in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a2da571f8f88191a20309aa4d11fdfc), or open Plugins in the ChatGPT sidebar and search `PaidSync`. The developer is Advanced Technology Labs LLC, the company that operates PaidSync.
2. Click Install plugin and sign in with your PaidSync login.
3. To add it as a custom MCP server instead, use ChatGPT on the web ([OpenAI's guide](https://developers.openai.com/api/docs/guides/custom-mcp-server)): open Plugins, select `+`, then Add custom MCP server. Enter a name and the server address above, choose OAuth, review the risk warning, select Create as a plugin, then install the plugin and start a new chat. Workspace permissions can restrict this.

ChatGPT's app makes Google Ads changes as well as reports. Performance Max, Display, Shopping and Demand Gen campaigns are created from Claude and the other MCP clients.

### Claude Code

```bash
claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp
```

Then type `/mcp` inside a session, pick `paidsync` and sign in. Add `--scope user` to make it available in every project. To share it with a team, commit a `.mcp.json` at the repo root:

```json
{
  "mcpServers": {
    "paidsync": { "type": "http", "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "paidsync": { "url": "https://mcp.paidsync.ai/mcp" }
  }
}
```

Open Cursor Settings, then MCP, and sign in when Cursor asks. Windsurf takes the same entry with `serverUrl` in `~/.codeium/windsurf/mcp_config.json`.

### Codex

```bash
codex mcp add paidsync --url https://mcp.paidsync.ai/mcp
codex mcp login paidsync
```

The login opens a browser window for your PaidSync sign-in. The entry lands in `~/.codex/config.toml`, which the Codex CLI, the IDE extension and Codex in the ChatGPT desktop app all read. To have Codex ask before any PaidSync tool that is not read-only, add the last line below to the entry:

```toml
[mcp_servers.paidsync]
url = "https://mcp.paidsync.ai/mcp"
default_tools_approval_mode = "writes"
```

### Then connect your ad account

In any chat, ask "Connect my Google Ads". The assistant replies with a link to the platform's own sign-in screen, so PaidSync never sees that password. You can also connect from the PaidSync dashboard; both routes use the same PaidSync login.

Ready-made config files are in [`examples/`](./examples).

Setup trouble (sign-in loops, a missing account, 0 tools)? See [TROUBLESHOOTING.md](https://github.com/PaidSync/paidsync-mcp/blob/main/TROUBLESHOOTING.md). What each platform needs on its side (Google Ads, Meta, LinkedIn, GA4): [docs/connect-platforms.md](https://github.com/PaidSync/paidsync-mcp/blob/main/docs/connect-platforms.md).

## Five prompts to try

1. "Where did my Google Ads waste money in the last 30 days, and how much could I recover?" (`get_wasted_spend_report`)
2. "Show the search terms from the last 30 days that cost the most without a single conversion." (`get_search_terms_report`)
3. "Which words in my search terms keep spending without converting? Preview adding them as negatives to my top campaign. Do not apply yet." (`analyze_search_term_ngrams`, `add_negative_keywords`)
4. "Am I on track to spend my monthly budget? Name the campaigns running over or under." (`get_budget_pacing`)
5. "Run a full audit of my Google Ads account and tell me what to fix first." (`run_account_audit`, which scores 20 areas)

More in [`examples/prompts.md`](./examples/prompts.md).

## What it can do

- **Read.** Account, campaign, keyword, ad and search term reports, wasted spend, Quality Score, budget pacing, anomalies, Performance Max and Shopping insights, change history, conversion tracking health, and any read-only GAQL query (`run_gaql_query`).
- **Change.** Budgets, status, bids and bid strategies (including target CPA and target ROAS), location, language, schedule and audience targeting, keywords and negatives (campaign, ad group, account and shared lists), conversion actions and offline conversion uploads, sitelinks and other assets, experiments, and Google's recommendations.
- **Create.** Search, Performance Max, Display, Shopping and Demand Gen campaigns, ad groups, responsive search and display ads, and Performance Max asset groups.
- **Accounts.** One connection holds several Google logins and works through manager (MCC) accounts, nested ones included. `list_accounts` shows them and `set_active_account` picks one.
- **Other platforms.** The same connection reaches 14 platforms and 630+ tools, including Meta, LinkedIn, Microsoft Ads and GA4. See [PaidSync/paidsync-mcp](https://github.com/PaidSync/paidsync-mcp).

## What it cannot do, or does differently

- A new Search campaign starts paused and Search-only (search partners and Display off, manual CPC). Ad groups, keywords and ads are separate steps.
- Removing ads, keywords or assets is permanent in Google Ads. PaidSync asks for `confirm_destructive` first, but there is no undo inside Google Ads.
- A Google Ads campaign budget move of more than 50% needs a second confirmation.
- Keyword Planner ideas return nothing on new or unfunded Google Ads accounts.
- Headless API-key access can read, but applying a Google Ads change needs the OAuth sign-in.

## Checks before changes

These run on the PaidSync server, whatever client you use.

Checks vary by tool. Most campaign creates and updates preview first; some configuration and upload tools apply on the first call.

- **Dry run first.** Most campaign create and update tools return a preview by default (`dry_run`) and change nothing until a second, explicit call. Some Google Analytics, Tag Manager and upload tools have no dry run.
- **Confirmation for hard-to-undo moves.** On the campaign tools, pauses, enables, removals and budget changes refuse to run without `confirm_destructive`.
- **Safe starting state.** New Google Ads and Meta campaigns start paused, and new LinkedIn campaigns start as drafts, unless you ask for them live.
- **Your client's approval.** Claude, ChatGPT, Cursor and Codex can each ask before a tool call. Keep that on for tools that change your account. The server checks above are defaults, not locks, and the assistant can make a live change when you ask it to.
- **Approval cards and Undo** live in the PaidSync web workspace. Over MCP, the approval step is your client's own prompt.
- **Tokens.** Platform tokens are stored encrypted (AES-256-GCM) in Google Cloud in the United States and deleted when you disconnect.

## How it compares with Google's official server

Google publishes a free, open-source [Google Ads MCP server](https://github.com/googleads/google-ads-mcp) (Apache-2.0) that you run yourself. Its README, read on 11 December 2026, lists nine tools: three that read (`search_search` for GAQL queries, `metadata_get_resource_metadata`, `customers_list_accessible_customers`) and six that change things (`assets_create_asset`, `assets_upload_video_asset` (local stdio only), `labels_manage_labels`, `labels_manage_label_associations`, `criteria_manage_negative_keywords`, `criteria_manage_shared_negative_sets`), each behind a propose-and-confirm step with a checksum. [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says it cannot create, modify, pause or enable campaigns, ad groups, ads, budgets or bids. It needs a Google Cloud project with the Google Ads API enabled and Application Default Credentials (or an OAuth client for its HTTP deployment). Google documents it for Gemini CLI, Antigravity, Claude, ChatGPT, Codex, Claude Code, Cursor and VS Code.

| | Google's official server | PaidSync (this repo) |
|---|---|---|
| Hosting | You run it (local stdio or your own HTTP deployment) | Hosted, one URL |
| Source | Open source, Apache-2.0 | Server source not published |
| Google Ads tools | 9 (3 read, 6 that change assets, labels and negative keywords) | 150+ |
| Campaign, ad group, ad, budget and bid changes | Not supported, per Google's page | Yes, with dry run and confirmation |
| Negative keywords | Yes, including shared negative lists | Yes, with dry run |
| Setup | Google Cloud project and credentials, then local pipx, a container or an HTTP deployment | Sign in with OAuth |
| Other ad platforms | Google Ads only | 14 platforms on one connection |
| Cost | Free | Free for 100 tasks a month with no card, then paid plans ([pricing](https://paidsync.ai/pricing)) |

Pick Google's server if you want to host the code yourself, keep tokens in your own project, and mainly read data or manage assets, labels and negative keywords. Pick PaidSync if you want a hosted server that changes campaigns, budgets, bids and keywords, or covers more than Google Ads.

## FAQ

### How do I connect Google Ads to Claude?

Add PaidSync from the [Claude connector directory](https://claude.ai/directory/connectors/paidsync-mcpp) (or as a custom connector at `https://mcp.paidsync.ai/mcp`), sign in and press Approve. Then ask "Connect my Google Ads" and sign in on Google's own screen with the login that opens your Google Ads or manager account. Ask "List my Google Ads accounts" to check it. In Claude Code, run `claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp` and type `/mcp`.

### How do I connect Google Ads to ChatGPT?

Install PaidSync from Plugins in ChatGPT, sign in, then ask "Connect my Google Ads". To add it as a custom MCP server instead, follow the ChatGPT steps in the Quickstart above.

### What is the best MCP server for Google Ads?

It depends on the job. For self-hosting, read access and asset, label or negative keyword changes, [Google's official server](https://github.com/googleads/google-ads-mcp) is free and open source. For a hosted server that also changes campaigns, budgets, bids and keywords and covers other ad platforms in the same chat, PaidSync is built for that. Compare the tool lists against the tasks you actually run.

### Do I need a Google Ads developer token?

No. PaidSync uses its own API access, and you sign in on Google's consent screen. [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) says Google sunset developer tokens on September 9, 2026, and that the Google Cloud project behind your credentials now sets your API access level.

### Is it safe to let an AI change my ads?

You decide how much it can do. Your client (Claude, ChatGPT, Cursor, Codex) can ask before a tool call. On PaidSync, checks vary by tool: most campaign creates and updates preview as a dry run first, campaign pauses and removals need an explicit confirmation, and new Google Ads and Meta campaigns start paused (LinkedIn as drafts). Some configuration and upload tools apply on the first call. Sign-in to the ad platform happens on the platform's own screen, so PaidSync never sees that password, and you can disconnect at any time. PaidSync is a third party that stores the platform's access tokens (encrypted, United States), so weigh that the way you would any hosted ads tool.

### Does it work with manager (MCC) accounts?

Yes. Sign in with the Google login that opens the manager account, then list and pick the client account to work on.

## Where the numbers come from

- 150+ Google Ads tools: [paidsync.ai/google-ads-mcp](https://paidsync.ai/google-ads-mcp) and [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json).
- 630+ tools across 14 platforms: tools that call an ad or analytics platform's API, from [paidsync.ai/capability-matrix.json](https://paidsync.ai/capability-matrix.json) (636 on 11 December 2026). The server's own catalog also holds account, helper and cross-platform tools, so `paidsync_context` lists more.
- Google's official server: its [README](https://github.com/googleads/google-ads-mcp#available-tools) and [Google's MCP server page](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server).

Checked on 11 December 2026. The catalog changes as tools ship. `paidsync_context` returns the live list, and it wins if this file disagrees.

More setup guides: [Claude](https://paidsync.ai/connect/google-ads-to-claude), [ChatGPT](https://paidsync.ai/connect/google-ads-to-chatgpt), [Claude Code](https://paidsync.ai/connect/google-ads-to-claude-code), [Cursor](https://paidsync.ai/connect/ads-to-cursor), [Codex](https://paidsync.ai/connect/ads-to-codex). Product page: [paidsync.ai/google-ads-mcp](https://paidsync.ai/google-ads-mcp).

## Get help

- Report a tool bug or ask for a tool: [open an issue](../../issues/new) (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). Never paste a token or customer data into an issue.
- Account questions: support@paidsync.ai
- Plans: [paidsync.ai/pricing](https://paidsync.ai/pricing)

This repository holds docs and client configs. The server itself is hosted by PaidSync, and its source is not published here.

## License

MIT for the contents of this repository. See [LICENSE](./LICENSE).
