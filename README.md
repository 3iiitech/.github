# .github
3iiitech/Organization

## Billing usage report schema

[`billing-reports.schema.json`](billing-reports.schema.json) defines the normalized
record shape for GitHub's summarized usage, detailed usage, and AI usage reports.
Each record should include `report_type` so consumers can select the matching
schema variant.
