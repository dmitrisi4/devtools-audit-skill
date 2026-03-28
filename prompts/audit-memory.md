# audit.memory

Goal: detect memory growth and leak indicators.

## Use only these tools
- navigate_page
- click
- fill
- type_text
- press_key
- wait_for
- take_memory_snapshot

## Procedure
1. Capture snapshot before interactions.
2. Execute realistic user interactions with the browser tools above, or reuse the already-defined `audit.feature` flow when it exists.
3. Capture snapshot after interactions.
4. Compare retained objects and suspect growth areas.

## Output
- `audit-reports/memory.md` (use `templates/memory.md`)

## Constraints
- Separate confirmed retention from hypotheses.
