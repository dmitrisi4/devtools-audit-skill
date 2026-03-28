# audit.performance

Goal: collect trace-based performance evidence.

## Use only these tools
- emulate
- navigate_page
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight

## Required insights
- LCPBreakdown
- DocumentLatency

## Procedure
1. Set desktop emulation baseline.
2. Reuse the loaded page or navigate to the target URL before tracing.
3. Start trace and execute a realistic page load or reload.
4. Stop trace.
5. Run insights for LCPBreakdown and DocumentLatency.
6. Capture main-thread, rendering, and loading bottlenecks.

## Output
- `audit-reports/performance.md` (use `templates/performance.md`)

## Constraints
- Lighthouse must not be used for performance conclusions.
