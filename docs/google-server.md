# Google's own Google Ads MCP server, tool by tool

From the [README of googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp#available-tools), read on 1 January 2027. The comparison with PaidSync's server is in [our README](../README.md#how-it-compares-with-googles-own-server).

| Google's tool | Kind | Note |
| --- | --- | --- |
| `search_search` | Reads | Runs GAQL queries |
| `metadata_get_resource_metadata` | Reads | |
| `customers_list_accessible_customers` | Reads | |
| `assets_create_asset` | Changes | |
| `assets_upload_video_asset` | Changes | Only when the server runs locally over stdio |
| `labels_manage_labels` | Changes | |
| `labels_manage_label_associations` | Changes | |
| `criteria_manage_negative_keywords` | Changes | |
| `criteria_manage_shared_negative_sets` | Changes | |

The six that change something sit behind a propose-and-confirm step with a checksum.

You need a Google Cloud project with the Google Ads API enabled, and Application Default Credentials, or an OAuth client if you deploy it over HTTP.
