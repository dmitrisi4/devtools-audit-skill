# audit.init

Goal: collect initial runtime evidence and baseline state.

## Use only these tools
- new_page
- navigate_page
- take_snapshot
- list_console_messages

## Procedure
1. Open a fresh page and navigate to target URL.
2. Capture a DOM snapshot.
3. Read all console messages.
4. Record environment details in `audit-reports/execution-context.md`.
5. Record initial findings in `audit-reports/baseline.md`.

## Output
- `audit-reports/execution-context.md` (use `templates/execution-context.md`)
- `audit-reports/baseline.md` (use `templates/baseline.md`)

## Constraints
- Use real DevTools evidence only.
- Keep assumptions separate as hypotheses.
