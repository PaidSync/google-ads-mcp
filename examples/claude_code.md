# Claude Code setup

PaidSync is a hosted remote MCP server. There is nothing to install and no key to paste.

## 1. Add the server

```bash
claude mcp add --transport http paidsync-google-ads https://mcp.paidsync.ai/mcp/google-ads
```

That registers the server for the current project. Add `--scope user` to make it available in every project.

## 2. Sign in

Start a session, type `/mcp`, pick `paidsync-google-ads` and sign in with your PaidSync login in the browser window that opens. Claude Code stores the OAuth token for you. New to PaidSync? Continue with Google creates the account; for email and password, sign up at [paidsync.ai/signup](https://paidsync.ai/signup) first.

## 3. Check it

```bash
claude mcp list
```

Then, inside a session:

```
List my Google Ads accounts and show last 7 days spend by campaign.
```

## 4. Connect Google Ads

If the assistant finds no Google Ads account, the server works but the ad account is not connected yet. Ask:

```
Connect my Google Ads
```

Open the link it returns and sign in on the platform's own screen.

## Headless runs

Prefer the OAuth sign-in above. For runs where nobody can sign in, keep a PaidSync API key in an environment variable and name it in a project `.mcp.json`, so Claude Code expands it when it connects and the key never lands in the URL, the file or your shell history:

```json
{
  "mcpServers": {
    "paidsync-google-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/google-ads",
      "headers": { "Authorization": "Bearer ${PAIDSYNC_API_KEY}" }
    }
  }
}
```

Applying a change to Google Ads still requires the OAuth sign-in, so a key only reads here. Treat it like a password.

## Troubleshooting

- **`paidsync-google-ads` missing from `claude mcp list`.** The add command ran in another directory with local scope. Run it again with `--scope user`.
- **A tool for another platform is missing.** Expected. This address carries Google Ads only. For every platform, add `https://mcp.paidsync.ai/mcp` instead.
- **Sign-in loop or 401.** Type `/mcp`, pick `paidsync-google-ads` and sign in again.
