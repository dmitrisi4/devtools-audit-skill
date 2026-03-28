---
name: devtools-audit
description: Evidence-based browser audit for performance, network, accessibility, SEO, best practices, feature flows, and memory behavior using Google Chrome DevTools MCP. Use when Codex needs to inspect a web app with DevTools traces or network or console evidence, compare desktop and mobile behavior, validate a user flow, or generate an audit report with prioritized fixes.
---

# DevTools Audit

Run a browser audit as an evidence-driven engineering workflow.

Use Google Chrome DevTools MCP for browser interaction and measurement.
If DevTools MCP is unavailable, say that this skill does not apply in the current environment instead of switching to another browser-automation stack.
Use normal filesystem tools to create and update audit artifacts.

Treat yourself as a performance and quality engineer, not as a generic summarizer.

## Core Rules

- Use only measured browser evidence for performance, network, console, and memory conclusions.
- Use Lighthouse only for accessibility, SEO, and best-practices findings, never as performance evidence.
- Separate confirmed issues from hypotheses in every artifact.
- Reuse the current page or browser session when that preserves auth or setup state.
- If a browser tool fails or times out, record the failure in the relevant artifact and continue with the remaining phases when possible.
- If a phase depends on artifacts that do not exist yet, either generate the missing prerequisites or mark the dependent section as not run.

## Artifacts Location

Write outputs under `audit-reports/` at the project root unless the user explicitly asks for another location.

## Audit Modes

- `quick`: init, network, snapshot, quality, report
- `full`: init, network, performance, mobile, snapshot, memory, quality, report
- `mobile`: emulate mobile conditions and compare against desktop evidence
- `feature`: validate one specific user flow with load and interaction evidence
- `cleanroom`: use an isolated browser profile when reproducibility matters more than session reuse
- `connected`: attach to an existing browser session when auth or seeded state already exists

## Phases

### audit.init

Use browser tools to:
- new_page
- navigate_page
- take_snapshot
- list_console_messages

Create:
- `audit-reports/execution-context.md` (use `templates/execution-context.md` as reference)
- `audit-reports/baseline.md` (use `templates/baseline.md` as reference)

### audit.network

Use browser tools to:
- navigate_page when the page is not already loaded
- list_network_requests
- get_network_request

Check:
- document
- scripts
- styles
- images
- fonts
- xhr/fetch

Create:
- `audit-reports/network.md` (use `templates/network.md` as reference)

### audit.performance

Use browser tools to:
- emulate
- navigate_page
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight

Required insights:
- LCPBreakdown
- DocumentLatency

Create:
- `audit-reports/performance.md` (use `templates/performance.md` as reference)

### audit.mobile

Use browser tools to:
- emulate (viewport + CPU + network)
- navigate_page
- list_network_requests
- get_network_request
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight

Create or append:
- Append to `audit-reports/performance.md` (mobile section)

### audit.snapshot

Use browser tools to:
- emulate
- navigate_page
- performance_start_trace
- performance_stop_trace
- performance_analyze_insight
- list_network_requests
- list_console_messages

Process:
- run 3 desktop loads and store medians
- run 3 mobile loads (`390x844`, CPU x4, Slow 4G) and store medians
- capture insights: `LCPBreakdown`, `DocumentLatency`, `CLSCulprits`, `ThirdParties`, `NetworkDependencyTree`, `ForcedReflow`
- evaluate pass/fail against budgets

Default budgets:
- desktop LCP <= 2500 ms
- desktop CLS <= 0.10
- desktop INP <= 200 ms
- mobile LCP <= 3000 ms
- mobile CLS <= 0.10
- mobile INP <= 200 ms

Create:
- `audit-reports/snapshot.md` (use `templates/snapshot.md` as reference)
- `audit-reports/snapshot.json` (use `templates/snapshot.json` as reference)

### audit.feature

Use browser tools to:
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

Process:
- define feature scope: name, entry URL, user path, expected result
- record one baseline load trace for feature entry point
- execute feature steps and record an interaction trace
- collect load + interaction metrics based on feature type
- include only relevant insights per feature (e.g. INP/ForcedReflow for heavy UI interactions)
- mark each scenario as pass/fail/blocked with evidence

Create:
- `audit-reports/feature.md` (use `templates/feature.md` as reference)
- `audit-reports/feature-summary.json` (use `templates/feature-summary.json` as reference)

### audit.memory

Use browser tools to:
- navigate_page
- click
- fill
- type_text
- press_key
- wait_for
- take_memory_snapshot

Process:
- snapshot before
- execute a realistic interaction sequence or reuse the feature-flow steps already defined for `audit.feature`
- snapshot after

Create:
- `audit-reports/memory.md` (use `templates/memory.md` as reference)

### audit.quality

Use browser tools to:
- lighthouse_audit

Use only for:
- accessibility
- SEO
- best practices

Create:
- `audit-reports/quality.md` (use `templates/quality.md` as reference)

Require in `quality.md`:
- accessibility score + top issues + quick fixes
- SEO score + top issues + quick fixes
- best practices score + top issues

### audit.report

Aggregate any artifacts that exist from the run.
Treat `snapshot.md`, `feature.md`, `memory.md`, and `performance.md` as optional when the selected mode does not generate them.

Create:
- `audit-reports/skill-board.md` (use `templates/skill-board.md` as reference)
- `audit-reports/report.md` (use `templates/report.md` as reference)
- `audit-reports/summary.json` (use `templates/summary.json` as reference)

Structure:
- skill run board
- accessibility results
- SEO results
- critical issues
- quick wins
- roadmap
- ROI

## Bundled Resources

- Read `templates/` before drafting or updating artifacts so the output structure stays consistent.
- Read `prompts/` when the environment supports prompt-style phase execution and you want a narrower phase-specific instruction set.
- Read `slash-commands/` when the environment supports slash-command entry points; they mirror the same phase order and mode names.
