# DevTools Audit Skill v2

Evidence-based performance audit using Chrome DevTools MCP.

## Setup

```bash
npx -y chrome-devtools-mcp@latest
```

Optional:

```bash
--isolated=true
--headless
--autoConnect
```

## Commands

- audit.quick
- audit.init
- audit.network
- audit.performance
- audit.mobile
- audit.snapshot
- audit.feature
- audit.memory
- audit.quality
- audit.report
- audit.full

`audit.quality` explicitly includes:
- accessibility analysis
- SEO analysis
- best practices analysis

## Modes

- cleanroom -> reproducible results
- connected -> existing session (auth apps)
- feature -> test a specific feature flow with performance measurements

## Output (saved in `audit-reports/`)

- execution-context.md
- baseline.md
- network.md
- performance.md
- snapshot.md
- snapshot.json
- feature.md
- feature-summary.json
- memory.md
- quality.md
- skill-board.md
- report.md
- summary.json
