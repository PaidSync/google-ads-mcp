# Google Ads tools

Address: `https://mcp.paidsync.ai/mcp/google-ads`

150 tools: 76 read, 70 change something in Google Ads, 4 handle the connection to PaidSync. 70 of the 70 change tools show a preview first.

Counted on 1 January 2027 from the server version that was live that day. ChatGPT gets a shorter list (76 tools). The list your client shows is the live one and wins if this page disagrees.

Kind: `read` changes nothing. `change` writes to the platform. `connection` signs in, picks the account or reports a problem to PaidSync. Preview first: `yes` means the tool, by default, shows what it would do and sends nothing until a call tells it to apply.

## Connection and accounts

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `connect_platform` | connection |  | Returns a sign-in link to connect Google Ads to PaidSync. |
| `set_active_account` | connection |  | Chooses the Google Ads account later calls work on. |
| `select_mcc` | connection |  | Older tool that pins a manager account as a fallback route; not needed in normal use. |
| `list_accounts` | read |  | Lists every Google Ads account your connected Google logins can open, including those under manager accounts. |
| `list_google_ads_accounts` | read |  | Same list as list_accounts, under another name. |
| `list_my_mccs` | read |  | Lists only your manager accounts. |
| `get_account_summary` | read |  | Shows the account's name, currency, time zone and status. |
| `create_account` | change | yes | Creates a new standalone Google Ads account and invites you as admin by email. |
| `create_account_under_mcc` | change | yes | Creates a new Google Ads account under a manager account you name. |
| `paidsync_report_issue` | connection |  | Sends PaidSync a short description of a problem; changes nothing in Google Ads. |

## Reports

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_performance_summary` | read |  | Account totals for a period: cost, clicks, conversions, conversion rates, ROAS and Search impression share. |
| `get_spend_by_day` | read |  | Cost per day for the account. |
| `get_campaign_performance` | read |  | Results per campaign, sorted by spend, with budget, status and bidding; optional split by device or conversion date. |
| `get_keyword_performance` | read |  | The top 100 keywords by cost or conversions, with Quality Score and max CPC. |
| `get_search_terms_report` | read |  | Up to 500 search terms that triggered your ads, with cost, clicks and conversions. |
| `get_ad_performance` | read |  | Results per ad: impressions, clicks, CTR, CPC and conversions. |
| `get_shopping_performance` | read |  | Shopping results per product: cost, clicks, conversions and conversion value. |
| `get_product_group_performance` | read |  | Shopping results for every product group, with its campaign and ad group. |
| `get_performance_by_conversion_actions` | read |  | Results split by conversion action, for all actions or the ones you name. |
| `get_pmax_insights` | read |  | Performance Max results with asset groups, asset ratings and search themes; no split by channel. |
| `get_budget_pacing` | read |  | This month's spend against a monthly budget you give, with a month-end projection. |
| `get_report_snapshot` | read |  | A month's data for an account, laid out for a written report. |
| `run_gaql_query` | read |  | Runs any read-only Google Ads Query Language (GAQL) query. |
| `list_invoices` | read |  | Lists the account's invoices for a month; only accounts on monthly invoicing have them. |

## Audits and diagnosis

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `run_account_audit` | read |  | Checks the account across 20 areas, such as wasted spend, search terms, Quality Score and bidding. |
| `get_wasted_spend_report` | read |  | Adds up spend on keywords, search terms and ads without results and ranks the fixes. |
| `analyze_search_term_ngrams` | read |  | Finds word patterns in search terms that cost money and never convert, and suggests negatives. |
| `get_quality_score_report` | read |  | Quality Score and its parts for the top 200 keywords by cost. |
| `get_impression_share_analysis` | read |  | Shows Search impression share lost to budget or rank for the top 20 enabled campaigns. |
| `detect_anomalies` | read |  | Compares the last 7 full days with the 7 before and flags changes above 20%. |
| `diagnose_google_zero_delivery` | read |  | Explains why a campaign, ad group or ad is not delivering, from the status Google reports at each level. |
| `get_bid_target_recommendation` | read |  | Reads 90 days of conversions and says whether Target CPA or Target ROAS fits. |
| `list_recommendations` | read |  | Lists Google's own recommendations for the account. |
| `get_change_history` | read |  | Who changed what and when; Google keeps the last 30 days. |

## Policy checks

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `get_ad_policy_issues` | read |  | Lists ads that are disapproved or under review, with the policy topics. |
| `get_keyword_policy_issues` | read |  | Lists keywords Google has not approved, with the policy topics. |
| `get_google_policy_evidence` | read |  | Shows the full policy evidence Google holds against one ad or asset. |
| `get_google_policy_evidence_bundle` | read |  | Collects the evidence for a policy appeal; the appeal itself is made in Google Ads. |

## Campaigns and budgets

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_campaigns` | read |  | Lists campaigns with status, budget, type and results. |
| `get_campaign_details` | read |  | Shows one campaign's settings, bidding, networks and results. |
| `create_search_build` | change | yes | Builds a whole Search campaign at once, paused: ad groups, keywords, ads, negatives and extensions. |
| `enable_campaign_build` | change | yes | Turns on a paused campaign made with create_search_build, with exactly the parts you approved. |
| `create_search_campaign` | change | yes | Creates a Search campaign, paused. |
| `create_performance_max_campaign` | change | yes | Creates a Performance Max campaign, paused; asset groups are added afterwards. |
| `create_shopping_campaign` | change | yes | Creates a standard Shopping campaign, paused; needs a linked Merchant Center account. |
| `update_campaign` | change | yes | Changes a campaign's name, status, bidding, targets or dates. |
| `update_campaign_budget` | change | yes | Changes a campaign's daily budget; a change above 50% needs a second confirmation. |
| `pause_campaign` | change | yes | Pauses a campaign. |
| `enable_campaign` | change | yes | Turns a paused campaign on. |
| `remove_campaign` | change | yes | Removes a campaign for good; it cannot be turned on again. |
| `list_bidding_strategies` | read |  | Lists portfolio bidding strategies with their results. |
| `list_experiments` | read |  | Lists experiments with status, dates and traffic split. |
| `list_campaign_drafts` | read |  | Lists campaign drafts. |
| `list_labels` | read |  | Lists the account's labels. |
| `update_tracking_settings` | change | yes | Sets the tracking template, final URL suffix, custom parameters or auto-tagging. |

## Locations and languages

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_campaign_targeting` | read |  | Shows the locations, radius targets and languages of your campaigns. |
| `get_location_intent` | read |  | Shows whether campaigns reach people in a location or also people interested in it. |
| `set_geo_targeting` | change | yes | Adds target locations and excluded locations to a campaign. |
| `remove_geo_targeting` | change | yes | Removes locations from a campaign. |
| `set_radius_targeting` | change | yes | Adds or removes radius targets around a point or an address. |
| `set_language_targeting` | change | yes | Adds languages to campaigns other than Search. |
| `remove_language_targeting` | change | yes | Removes languages from a campaign. |
| `search_geo_targets` | read |  | Finds Google's location ids by place name. |
| `search_language_constants` | read |  | Finds Google's language ids by name or code. |
| `get_location_assets` | read |  | Shows the linked Google Business Profile locations and the campaigns limited to some of them. |

## Ad groups

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_ad_groups` | read |  | Lists ad groups for one campaign or the whole account. |
| `create_ad_group` | change | yes | Creates an ad group, paused unless you ask for it on. |
| `update_ad_group` | change | yes | Changes an ad group's name, status or CPC bid. |
| `pause_ad_group` | change | yes | Pauses an ad group. |
| `enable_ad_group` | change | yes | Turns a paused ad group on. |
| `remove_ad_group` | change | yes | Removes an ad group for good, with its ads and keywords. |
| `plan_ad_group_copy` | read |  | Shows what a copy of an ad group into another campaign would contain; sends nothing. |
| `copy_ad_group` | change | yes | Copies an ad group into another existing campaign of the same account. |
| `cutover_ad_group_copy` | change | yes | Turns the copied ad group on and then pauses the original. |

## Keywords and negatives

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_keywords` | read |  | Lists keywords with match type, bid and Quality Score. |
| `research_keywords` | read |  | Keyword ideas from Keyword Planner with search volume, competition and bid estimates. |
| `add_keywords` | change | yes | Adds keywords to an ad group with a match type. |
| `update_keyword` | change | yes | Changes a keyword's bid, final URL, status or match type. |
| `pause_keyword` | change | yes | Pauses a keyword. |
| `enable_keyword` | change | yes | Turns a paused keyword on. |
| `remove_keyword` | change | yes | Removes a keyword or a negative keyword. |
| `batch_pause_keywords` | change | yes | Pauses keywords by their text across several accounts in one call. |
| `batch_enable_keywords` | change | yes | Turns several paused keywords on in one call. |
| `list_negative_keywords` | read |  | Lists negative keywords on campaigns and ad groups. |
| `add_negative_keywords` | change | yes | Adds negative keywords to a campaign or ad group. |
| `list_account_negative_keywords` | read |  | Lists the shared account-level negative keywords. |
| `add_account_negative_keywords` | change | yes | Adds negatives to one shared list and attaches it to the campaigns that can take it. |
| `list_shared_sets` | read |  | Lists shared negative keyword lists. |
| `add_to_negative_keyword_list` | change | yes | Adds keywords to an existing shared negative list. |

## Ads

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_ads` | read |  | Lists ads in a campaign or ad group with their results. |
| `create_responsive_search_ad` | change | yes | Creates a responsive search ad, paused by default. |
| `update_responsive_search_ad` | change | yes | Edits a responsive search ad's headlines, descriptions, paths or final URL. |
| `create_demand_gen_ad` | change | yes | Creates an image or video ad in an existing Demand Gen ad group. |
| `pause_ad` | change | yes | Pauses an ad. |
| `enable_ad` | change | yes | Turns a paused ad on. |
| `remove_ad` | change | yes | Removes an ad for good. |

## Extensions and assets

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_assets` | read |  | Lists sitelinks, callouts, calls and structured snippets. |
| `list_all_assets` | read |  | Lists up to 500 creative assets of every type with their ids. |
| `list_account_extensions` | read |  | Lists extensions set for the whole account. |
| `list_ad_group_assets` | read |  | Lists assets linked to ad groups. |
| `add_sitelinks` | change | yes | Adds sitelinks to a campaign. |
| `add_callout_extensions` | change | yes | Adds callouts to a campaign. |
| `add_structured_snippets` | change | yes | Adds structured snippets to a campaign. |
| `add_account_callout_extensions` | change | yes | Adds callouts for the whole account. |
| `remove_account_callout_extension` | change | yes | Removes an account-level callout. |
| `create_call_asset` | change | yes | Creates a call asset with a phone number. |
| `create_text_asset` | change | yes | Creates a text asset, such as a headline or business name. |
| `create_image_asset` | change | yes | Creates an image asset from a web address. |
| `link_asset_to_campaign` | change | yes | Links an existing asset to a campaign. |
| `link_assets_to_ad_group` | change | yes | Links existing assets to an ad group. |
| `remove_assets_from_ad_group` | change | yes | Unlinks assets from an ad group; the assets stay in the account. |
| `pause_asset_link` | change | yes | Stops one extension from showing where it is used, without removing it. |
| `enable_asset_link` | change | yes | Lets a paused extension show again. |
| `remove_asset` | change | yes | Unlinks an asset from one place; Google cannot delete assets from the library. |

## Performance Max

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_asset_groups` | read |  | Lists a campaign's asset groups. |
| `create_asset_group` | change | yes | Creates an asset group with its texts and existing images. |
| `update_asset_group` | change | yes | Changes an asset group's name, status or URLs. |
| `add_asset_group_asset` | change | yes | Links an existing asset to an asset group. |
| `remove_asset_group_asset` | change | yes | Removes an asset from an asset group. |
| `add_asset_group_signal` | change | yes | Adds an audience signal to an asset group. |
| `list_pmax_search_themes` | read |  | Lists the search themes on asset groups. |
| `add_pmax_search_themes` | change | yes | Adds search themes to an asset group, up to 50. |
| `get_pmax_controls` | read |  | Shows a campaign's URL expansion, automation, new-customer goal and feed settings. |
| `disable_pmax_url_expansion` | change | yes | Turns final URL expansion off for a campaign. |
| `set_pmax_new_customer_goal` | change | yes | Sets how a campaign values new customers. |
| `list_pmax_brand_exclusions` | read |  | Lists the brands excluded on a campaign. |
| `search_google_brands` | read |  | Finds Google's id for a brand name. |

## Shopping products

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_product_partitions` | read |  | Shows an ad group's product groups with bids, exclusions and results. |
| `list_asset_group_listing_filters` | read |  | Shows which products an asset group includes. |
| `update_asset_group_listing_filters` | change | yes | Chooses which Merchant Center products an asset group advertises. |

## Audiences and exclusions

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_audiences` | read |  | Lists audiences attached to campaigns. |
| `list_user_lists` | read |  | Lists remarketing and customer lists. |
| `list_custom_audiences` | read |  | Lists custom audiences with the keywords, URLs and apps they are built from. |
| `get_google_audience_detail` | read |  | Shows what Google holds about one audience id. |
| `list_google_exclusions` | read |  | Lists excluded placements, topics, labels, URLs, audiences and demographics. |
| `add_google_exclusions` | change | yes | Excludes placements, topics, content labels, URLs, audiences or demographics. |

## Conversion tracking and goals

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_conversion_actions` | read |  | Lists conversion actions and which ones are primary. |
| `create_conversion_action` | change | yes | Creates a conversion action, primary or secondary. |
| `update_conversion_action` | change | yes | Changes a conversion action's primary setting, value, counting or windows. |
| `get_conversion_tag_snippet` | read |  | Returns Google's tag code for a conversion action. |
| `get_enhanced_conversions_status` | read |  | Shows whether enhanced conversions is on and ready. |
| `list_conversion_goals` | read |  | Lists account goals and a campaign's own goals. |
| `update_campaign_conversion_goal` | change | yes | Turns one conversion goal on or off for a campaign's bidding. |
| `create_custom_conversion_goal` | change | yes | Creates a named set of conversion actions a campaign can bid toward. |
| `set_campaign_conversion_goal_source` | change | yes | Points a campaign at the account goals or at one custom goal. |
| `list_conversion_value_rules` | read |  | Lists conversion value rules. |

## Listed but not available today

| Tool | Kind | Preview first | What it does |
| --- | --- | --- | --- |
| `list_plannable_locations` | read |  | Reach planning locations; Google has not opened this to PaidSync, so the tool only says so. |
| `list_plannable_products` | read |  | Reach planning ad products; Google has not opened this to PaidSync, so the tool only says so. |
| `generate_reach_forecast` | read |  | Reach and frequency forecast; Google has not opened this to PaidSync, so the tool only says so. |
| `get_audience_insights` | read |  | Google's Audience Insights; PaidSync is not on Google's list for it, so the tool only says so. |
