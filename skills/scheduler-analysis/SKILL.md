---
name: scheduler-analysis
description: Analyze saved PBJConnect schedules, future coverage, weekend and night shifts, availability conflicts, weekly hours and contract shortages across authorized facilities.
---

1. Check connection_status and resolve facilities with list_facilities. Use only returned organization/facility IDs. Omit facility IDs for the organization.
2. Call scheduler_analysis. Omit dates and quarter for all saved plans, including future plans. For a specific week, send its inclusive Monday-Sunday dates. A work quarter refers to the scheduled dates, not a CMS publication.
3. Follow nextOffset across saved plans before claiming full coverage. For daily details, set includeDaily and follow dailyPagination.nextDayOffset with the facility and quarter. Full-period totals, weekday summaries and priority days are computed before daily pagination.
4. Compare planned, confirmed and tentative schedule hours separately. These are not worked payroll hours or PBJ submissions. Use staffing_analysis for actual recorded hours and census_reconciliation for source differences.
5. Report saved-day coverage, census basis (recorded/projected/carried forecast), targets, open hours, position mix, weekend/night coverage and availability conflict counts. Open positions are gaps against saved targets, not a regulatory conclusion. Partial weeks do not include hours outside the requested range or an adjacent quarter.
6. Use workspace_summary with topics roster/imports/mappings to identify missing availability profiles or inputs. Historical scheduling patterns remain estimates until availability is entered.

Lead with facility, dates and the supported result. Explain missing or unreadable saved plans instead of treating them as empty or zero. The tools cannot see unsaved browser drafts, alter plans, contact staff or expose worker identities, notes or contact information. Interpret suggestions using the returned evidence only; link to Scheduler in the portal for edits.
