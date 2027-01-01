# Google Ads prompts

Paste these into Claude, Claude Code, Cursor, Codex or any MCP client once the Google Ads address of PaidSync is connected. In ChatGPT this address lists reports and two change tools, for a paused Search campaign.

## 1. Find wasted spend

```
Where did my Google Ads waste money in the last 30 days, and how much could I recover?
```

Tools: `get_wasted_spend_report`

## 2. Costly search terms

```
Show the search terms from the last 30 days that cost the most without a single conversion.
```

Tools: `get_search_terms_report`

## 3. Negatives from n-grams

```
Which words in my search terms keep spending without converting? Preview adding them as negatives to my top campaign. Do not apply yet.
```

Tools: `analyze_search_term_ngrams`, `add_negative_keywords`

## 4. Budget pacing

```
My monthly Google Ads budget is $5,000. Am I on track, and where will the month end?
```

Tools: `get_budget_pacing`

## 5. Account audit

```
Run a full audit of my Google Ads account and tell me what to fix first.
```

Tools: `run_account_audit`

## 6. Budget change, previewed

```
Preview raising the daily budget of my best campaign to $80. Do not apply it yet.
```

Tools: `get_campaign_performance`, `update_campaign_budget`

## 7. Tracking check

```
Which conversion actions are primary on my Google Ads account, and is enhanced conversions on?
```

Tools: `list_conversion_actions`, `get_enhanced_conversions_status`

## 8. Quality Score

```
Show my keywords with a Quality Score below 5 in the campaigns that spend the most.
```

Tools: `get_quality_score_report`

## 9. What changed

```
Who changed what in my Google Ads account in the last 14 days?
```

Tools: `get_change_history`

## 10. Pick an account

```
List my Google Ads accounts, then switch to the one named Outlet.
```

Tools: `list_accounts`, `set_active_account`

Every tool named here is described in [docs/tools.md](../docs/tools.md).
