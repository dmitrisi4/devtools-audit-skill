# audit.quality

Goal: evaluate non-performance quality with Lighthouse.

## Use only these tools
- lighthouse_audit

## Allowed scope
- accessibility
- SEO
- best practices

## Procedure
1. Run Lighthouse categories in allowed scope only.
2. Extract Accessibility findings with score, severity, and suggested remediations.
3. Extract SEO findings with score, severity, and suggested remediations.
4. Extract Best Practices findings with score, severity, and suggested remediations.
5. Map each item to severity and implementation effort.

## Output
- `audit-reports/quality.md` (use `templates/quality.md`)

## Constraints
- Do not use Lighthouse as performance evidence.
- Include separate sections for Accessibility, SEO, and Best Practices.
