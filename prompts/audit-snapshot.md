# audit.snapshot

Goal: generate repeatable load-performance snapshots and pass/fail status.

## Use only these tools
- emulate
- navigate_page
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight
- list_network_requests
- list_console_messages

## Procedure
1. Reuse the current page or navigate to the target URL before the first run.
2. Run 3 desktop load traces and store median values.
3. Run 3 mobile load traces with `390x844`, CPU x4, Slow 4G and store median values.
4. Analyze insights:
   - LCPBreakdown
   - DocumentLatency
   - CLSCulprits
   - ThirdParties
   - NetworkDependencyTree
   - ForcedReflow
5. Mark each budget check as pass/fail and include evidence references.

## Output
- `audit-reports/snapshot.md` (use `templates/snapshot.md`)
- `audit-reports/snapshot.json` (use `templates/snapshot.json`)

## Constraints
- No single-run conclusions; use median of 3 runs per profile.
