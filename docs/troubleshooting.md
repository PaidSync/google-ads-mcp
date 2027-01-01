# Google Ads MCP troubleshooting

## My Google Ads account is not in the list

You signed in with a Google login that cannot open that account. Say "Connect my Google Ads" again and pick the login that opens the account, or its manager account, in Google Ads. Client accounts under a manager (MCC) show up through the manager. "List my Google Ads accounts" shows what PaidSync reaches.

## The change I need has no tool here

This address leaves out 55 change tools, for example Display and Demand Gen campaigns, experiments, ad schedules and offline conversion uploads. They are on the main address, `https://mcp.paidsync.ai/mcp`. In ChatGPT this address has only two change tools, one that builds a paused Search campaign and one that turns it on. The PaidSync app in ChatGPT has more.

## The assistant shows a change but nothing happens in Google Ads

That was the preview. All 70 change tools start with one (`dry_run`). Read it, then say "apply it".

## A change is refused

- Your Google login has read access only. Ask for Standard or Admin access in Google Ads.
- Pausing, enabling, removing and budget changes need `confirm_destructive`. The assistant should send it only after your yes. A daily budget that moves by more than 50% needs one more confirmation.
- The app is connected with an API key. A key can read, but a Google Ads change needs the OAuth sign-in.

## Keyword ideas come back empty

Google's Keyword Planner gives `research_keywords` nothing on new or unfunded accounts. Use an account that has run ads.

## Reach planning or Audience Insights says it is not available

`list_plannable_locations`, `list_plannable_products`, `generate_reach_forecast` and `get_audience_insights` are in the list but do not work today. Google has not opened them to PaidSync, and the tools say so.

## The change history stops

It covers the last 30 days, which is what Google gives connected tools. For older changes, open Change history in Google Ads: it goes back two years.

## Every tool shows up twice

Your app has both the main address and this one. Remove one of them.

## There are no tools, or the sign-in comes back again and again

The PaidSync sign-in is not finished. Claude Code: `/mcp`, then `paidsync-google-ads`. Codex: `codex mcp login paidsync-google-ads`. Cursor: Customize, or Settings, MCP in older versions. If it loops, your browser is on another PaidSync login: sign out at [paidsync.ai](https://paidsync.ai) and start again from the app. On a company network, allow `mcp.paidsync.ai` and `api.paidsync.ai`.

## Still stuck

[CONTRIBUTING.md](../CONTRIBUTING.md) lists what to put in an issue. Account questions: support@paidsync.ai.
