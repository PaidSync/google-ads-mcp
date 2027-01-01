# Contributing

The Google Ads MCP server itself is hosted at `https://mcp.paidsync.ai/mcp/google-ads` and runs as a managed service, so there is no server source in this repo. This repo is the developer entry point. The docs, the client configs in [`examples/`](./examples), the prompt library, and the tool reference in [`docs/tools.md`](./docs/tools.md) are what live here, and all of them are open to contributions.

## Report a tool bug

A tool bug is any Google Ads tool that errors, returns the wrong data, ignores an argument, or writes something different from what it previewed in the dry run.

[Open an issue](https://github.com/PaidSync/google-ads-mcp/issues/new) with:

1. **The tool name.** For example `get_search_terms_report`. The exact names are in [`docs/tools.md`](./docs/tools.md).
2. **The arguments you passed.** Redact the customer ID if you prefer, but keep the shape.
3. **What you expected and what you got.** Paste the error text verbatim if there was one.
4. **The client.** Claude Desktop, Claude Code, ChatGPT, Cursor, Codex, or another MCP client, and the date and time of the call so we can find it in the server logs.

Never paste your API key, an OAuth token, or a customer match upload into an issue. Anything with a key in it goes to support@paidsync.ai instead.

If the account is live and money is moving, email support@paidsync.ai directly rather than waiting on the issue queue.

## Request a tool

Google Ads has a large API surface and not all of it is exposed yet. Another 55 change tools are on the main address, `https://mcp.paidsync.ai/mcp`, so check there first. Then ask for what is missing.

[Open an issue](https://github.com/PaidSync/google-ads-mcp/issues/new) titled `Tool request` and cover:

1. **The job to be done.** "Bulk edit ad schedules across a campaign group", not "add scheduling support".
2. **The Google Ads API resource or report** it maps to, if you know it. A link to the Google Ads API reference page speeds this up a lot.
3. **Read or write.** If it is a write, say what the destructive path looks like so we can scope the approval gate.
4. **How often you would run it.** Daily, weekly, once per client onboarding.

Requests that name a real workflow get built first. We ship tools in batches and note them in the release notes.

## Contribute to this repo

Documentation fixes, a client config for an MCP client we do not cover, and new prompts in [`examples/prompts.md`](./examples/prompts.md) are all welcome.

1. Fork the repo.
2. Branch: `git checkout -b add-prompt-pmax-audit`
3. One topic per pull request.
4. In the pull request, say what you added and the real scenario it applies to.

We review weekly. Most pull requests get merged or get feedback within 7 days.

## Style rules

- Plain English. No "supercharge", no "unleash", no "game-changer".
- No em dashes. Use commas, periods, or rewrite the sentence.
- Prompts must be paste-ready and must only use tool names listed in [`docs/tools.md`](./docs/tools.md).
- Specific beats vague. "Pause ad groups with CPA above $50 and fewer than 5 conversions in 30 days" beats "pause underperformers".
- Never claim a number the product does not hit. Tool counts and platform counts change, so link to [`docs/tools.md`](./docs/tools.md) rather than adding another figure in prose.
- No claims about other people's products. Competitor tool counts, prices, and feature gaps go on [paidsync.ai/vs](https://paidsync.ai/vs/google-ads-mcp), where they carry a check date, not in this repo.

## Checklist when a count changes

Counts live in `docs/tools.md`, `README.md` and `llms-install.md`. If you change one, change all of them in the same pull request, with the date you counted. Compare against the tool list your client shows for `https://mcp.paidsync.ai/mcp/google-ads`. Plan limits and prices are not written here; link to [paidsync.ai/pricing](https://paidsync.ai/pricing).

## server.json

`server.json` describes this address for MCP directories. The copy published to the MCP Registry is `servers/google-ads/server.json` in [PaidSync/paidsync-mcp](https://github.com/PaidSync/paidsync-mcp/tree/main/servers/google-ads). Change both together, so one address never appears under two names.

## Out of scope

- Server source code. The MCP server is a hosted managed service.
- Pricing and plan changes. Pricing is set by the PaidSync team and lives at [paidsync.ai/pricing](https://paidsync.ai/pricing).
- Anything containing credentials.

## Contact

- Bugs and tool requests: [GitHub issues](https://github.com/PaidSync/google-ads-mcp/issues)
- Account, billing, and anything with a key in it: support@paidsync.ai
- Docs: [paidsync.ai/docs](https://paidsync.ai/docs)

## License

By contributing you agree your contribution is licensed under MIT, the same as this repo.
