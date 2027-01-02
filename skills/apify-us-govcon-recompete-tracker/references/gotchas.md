# Cost Guardrails & Troubleshooting (`apify-us-govcon-recompete-tracker`)

## Cost Traps to Avoid

1. **Running `enrichDetails: true` on a broad unverified query:**
   - Base `result-item` is `$0.0015` per record (`$1.50 / 1,000`), and `enrichDetails: true` adds `$0.0015` per enriched record (`$3.00 / 1,000` combined) plus extra per-award HTTP calls to USASpending or Grants.gov.
   - Always test filters with `maxItems: 20` and `enrichDetails: false` first, then run `enrichDetails: true` only on the validated agency/NAICS/expiration slice.
2. **Leaving `maxItems` high on broad Federal Register `NOTICE` sweeps:**
   - Daily Federal Register notices can exceed hundreds of routine announcements. Keep `documentTypes` restricted to `["RULE", "PRORULE"]` and set `significantOnly: true` or `openForCommentOnly: true` unless the user explicitly asks for all agency notices.
3. **Budget enforcement:**
   - Both Actors check Apify's `eventChargeLimitReached` response and stop cleanly without overspending your run budget cap.

## Common Failure Modes & Fixes

| Symptom | Cause | Fix |
|---|---|---|
| `0` or very few rows from USASpending recompete search | Omitting `startDate` limits the query to awards with activity in the last 30 days, missing older multi-year contracts ending soon | Set an explicit early `startDate` (for example `"2025-01-01"`) alongside `expiringWithinMonths` |
| `0` rows or missing open proposals from `federal-register-rules-monitor` | Passed an acronym (`"EPA"`, `"FAA"`) instead of an official slug, or omitted `startDate` so the Actor only checked the last 7 days | Use official hyphenated slugs (`"environmental-protection-agency"`, `"federal-aviation-administration"`) and set `startDate` 30 to 90 days back |
| Grants.gov returns `posted` or `forecasted` rows with a past `closeDate` | Upstream Grants.gov notices can keep active status labels after the deadline passes (for example `2025-11-26`) | Compare `details.closeDate` against the current date and drop or flag past dates before delivering the shortlist |
| `details.numberOfOffersReceived` is `null` even with `enrichDetails: true` | `enrichDetails` defaults to `false`, and even when `true`, IDVs, task orders, and some FPDS records do not populate bid counts | Confirm the shortlist fits your NAICS/agency scope, re-run with `"enrichDetails": true` and a capped `maxItems`, and treat remaining `null` values as unknown rather than "few bidders" |
| `details.subcontractingPlanDescription` is `null` | `enrichDetails` defaults to `false` to save cost and runtime | Confirm the shortlist fits your NAICS/agency scope, then re-run with `"enrichDetails": true` and a capped `maxItems` |
| Grants.gov notices ignore `states` or `naicsCodes` | Grants.gov opportunities are indexed by agency, CFDA, status, and keyword rather than NAICS or state of performance | Run `mode: "grants_gov_opportunities"` with `agencies`, `keywords`, and `grantsStatuses` separately from `mode: "usaspending_contracts"` |
| `recordId` duplicates across scheduled weekly runs | Same expiring contract or open grant appears in consecutive windows | Deduplicate downstream using the deterministic `recordId` (`usaspending:...`, `grantsgov:...`, `fr:...`) |
| Upstream `.gov` API temporary `503` or timeout | Federal APIs occasionally throttle or pause during maintenance windows | Re-run with a smaller `maxItems` (`25–50`) and narrower date window rather than looping rapidly |
