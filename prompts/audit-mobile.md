# audit.mobile

Goal: validate performance under mobile constraints.

## Use only these tools
- emulate (viewport + CPU + network)
- navigate_page
- list_network_requests
- get_network_request
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight

## Procedure
1. Apply mobile viewport emulation.
2. Apply CPU throttling and slower network profile.
3. Reuse the loaded page or navigate to the target URL before tracing.
4. Repeat network and performance collection.
5. Compare desktop vs mobile gaps.
6. Append mobile findings to `audit-reports/performance.md`.

## Output
- append mobile section to `audit-reports/performance.md`

## Constraints
- All conclusions must map to mobile run evidence.
