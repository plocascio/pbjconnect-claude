---
name: workspace-operations
description: Review PBJConnect Hours Imports, roster and job-mapping coverage, manual/vendor posting states, source freshness, data connections and permitted team access summaries.
---

Check connection_status, then resolve organization/facility IDs with list_facilities. Call workspace_summary with only the needed topics: imports, roster, mappings, vendor, connections, access or sources. Omit facility IDs for the organization; follow nextOffset before claiming complete coverage. Quarter filters apply to imports and vendor work. Roster, mapping rules, availability profiles and connection settings show current saved metadata, not historical settings.

Keep original SQL/file source rows separate from prepared/posted payroll. Vendor draft allocations, submitted allocations and posted hours can overlap; do not add them together. Mapping-rule counts do not prove every imported value is mapped. A connection being online does not prove all sources were retrieved. Missing data is unknown. Respect bounded group/record coverage and explicit omissions. Team role counts are available only when the account is allowed to inspect them.

Use the specialized tools for each analysis page: analyze_portfolio for Overview/history; staffing_analysis for recorded staffing and PBJ job mix; quality_measures for Quality; health_inspections for surveys/citations; facility_ownership and cms_source_history for Additional data; scheduler_analysis for saved future plans; staffing_forecast for saved star scenarios; census_reconciliation for Patient census; review_quarter for pre-submission checks and reporting_actions for recorded export/action states. Return source/publication/work dates and coverage.

These are read-only aggregate tools. They do not fetch private files, return employees/residents, reveal SQL settings or credentials, create invitations, run procedures, submit to CMS or modify schedules. Never infer omitted identities or use a current organization membership as evidence of historical ownership.
