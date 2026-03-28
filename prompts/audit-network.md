# audit.network

Goal: analyze request waterfall and expensive resources.

## Use only these tools
- navigate_page
- list_network_requests
- get_network_request

## Required checks
- document
- scripts
- styles
- images
- fonts
- xhr/fetch

## Procedure
1. Reuse the currently loaded page when possible; otherwise navigate to the target page first.
2. List all network requests and group by type.
3. Identify large, slow, blocking, duplicated, and uncacheable assets.
4. Inspect key requests with `get_network_request`.
5. Record confirmed issues and optimization opportunities.

## Output
- `audit-reports/network.md` (use `templates/network.md`)

## Constraints
- No guesses without request-level evidence.
