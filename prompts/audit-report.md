# audit.report

Goal: generate final consolidated audit report.

## Inputs
- `audit-reports/execution-context.md`
- `audit-reports/baseline.md`
- `audit-reports/network.md`
- `audit-reports/performance.md` (optional)
- `audit-reports/snapshot.md` (optional)
- `audit-reports/feature.md` (optional)
- `audit-reports/memory.md` (optional)
- `audit-reports/quality.md` (optional)

## Procedure
1. Build and fill `audit-reports/skill-board.md` first.
2. Merge confirmed findings from all available phases.
3. Include Accessibility, SEO, and Best Practices results from `audit-reports/quality.md` when that file exists.
4. Group issues by severity and business impact.
5. Produce prioritized quick wins and roadmap.
6. Estimate ROI and implementation complexity.
7. Fill `audit-reports/summary.json` counters from confirmed findings, including `quality.*` fields when available.

## Output
- `audit-reports/skill-board.md` (use `templates/skill-board.md`)
- `audit-reports/report.md` (use `templates/report.md`)
- `audit-reports/summary.json` (use `templates/summary.json`)

## Constraints
- Clearly separate confirmed vs hypothesis.
