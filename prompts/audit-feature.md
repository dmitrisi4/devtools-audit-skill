# audit.feature

Goal: validate one specific feature flow with UX and performance evidence.

## Use only these tools
- navigate_page
- take_snapshot
- click
- fill
- type_text
- press_key
- wait_for
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight
- list_network_requests
- get_network_request
- list_console_messages

## Required inputs
- feature name
- entry URL
- scenario steps
- expected results

## Procedure
1. Capture baseline load trace at feature entry URL.
2. Execute feature steps exactly as defined.
3. Capture feature interaction trace.
4. Collect relevant insights by feature type:
   - interaction-heavy: INPBreakdown, ForcedReflow
   - content-heavy: LCPBreakdown, CLSCulprits
   - network-heavy: NetworkDependencyTree, ThirdParties
5. Mark each scenario as pass/fail/blocked with evidence.

## Output
- `audit-reports/feature.md` (use `templates/feature.md`)
- `audit-reports/feature-summary.json` (use `templates/feature-summary.json`)

## Constraints
- If a step cannot be executed, mark blocked and capture the blocker evidence.
