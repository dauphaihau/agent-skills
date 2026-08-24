# Result Examples

## Example Result

Workflow: Bulk user import

Common patterns:
- Pre-import validation with row-by-row errors before commit
- Partial success import instead of all-or-nothing failure
- Downloadable error report for failed rows
- Mapping UI for columns when CSV headers do not match
- Post-import summary with created, skipped, and failed counts
- Audit trail showing who imported what and when

Why products use these patterns:
- They reduce admin frustration during large imports
- They shorten recovery time when data is messy
- They make the system feel safe and controllable

Tradeoffs:
- Partial success adds complexity to job tracking and reporting
- Column mapping increases implementation scope
- Detailed summaries require stronger import state management

Fit for this product:
- High priority: pre-import validation, row-level errors, post-import summary
- Medium priority: downloadable error report
- Lower priority unless enterprise-heavy: audit trail, column mapping

Recommendation:
- Move from single-pass success/fail behavior to a staged import flow:
  - validate
  - show row-level issues
  - confirm import
  - present summary and retry path
