# Google Ads prompts

Paste these into Claude, ChatGPT, Cursor, Codex or any MCP client once PaidSync is connected.

Most prompts below that change something preview first and wait for your confirmation. Checks vary by tool: some configuration and upload tools apply on the first call, so read the tool's notes before you approve.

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
Am I on track to spend my monthly Google Ads budget? Name the campaigns running over or under.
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

Tools: `update_campaign_budget`

## 7. Tracking health

```
Is conversion tracking healthy on my Google Ads account? Flag anything spending with zero conversions and tell me if Enhanced Conversions is on.
```

Tools: `get_conversion_tracking_status`, `get_enhanced_conversions_status`

## 8. Quality Score

```
Show my keywords with a Quality Score below 5 in the campaigns that spend the most.
```

Tools: `get_quality_score_report`

## 9. Cross-platform view

```
Compare spend, CPA and ROAS for Google Ads, Meta and LinkedIn over the last 30 days.
```

Tools: `get_cross_platform_performance`

## 10. Pick an account

```
List my Google Ads accounts, then switch to the one named Outlet.
```

Tools: `list_accounts`, `set_active_account`

Tool names come from the PaidSync tool pages on paidsync.ai. `paidsync_context` returns the live catalog.
