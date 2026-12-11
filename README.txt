FORBSPACE AVIATION AUTHORITY BENCHMARKING — APP V2.4.0

CONTENTS
- index.html: offline web application
- data.js: generated data snapshot from the audited workbook
- sw.js: service worker and offline cache
- manifest.webmanifest and icons: installable PWA assets
- ../FORBSPACE_Aviation_Benchmarking_Audited.xlsx: source workbook, distributed separately

HOW TO RUN
1. Extract the app ZIP.
2. Serve the folder from localhost or deploy the complete folder to a static HTTPS host.
3. Open index.html. For PWA installation/offline caching, use HTTPS or localhost.
4. Keep index.html, data.js, manifest, icons and sw.js together.

FUNCTIONS
- 26 countries, all 10 weighted pillars and all 90 indicators scored for every country
- side-by-side comparison for up to six countries: pillar level, then indicator by indicator with evidence grade, score tier, gap and difference from a benchmark country (CSV export)
- country and pillar filters, search, sorting and CSV exports
- indicator-level rationale, evidence grade, evidence log and source links
- methodology, evidence caps, assessment status and provisional warnings

SCORING (v2.4)
17 Kenya scores are assessor-reviewed. All other slots carry a provisional anchor-based estimate: 123 tied to an indicator-specific ICAO country fact, 2,200 from a pillar proxy built from ICAO country-level facts (ICAO AFI-DGCA/10 WP/04, mid-2024; Egypt from an ICAO MID figure). Evidence grade X stays flagged and such estimates are held to 2-3. These are comparison aids, not validated ratings.

WORKBOOK
Source of truth: FORBSPACE_Aviation_Benchmarking_Audited_v2_4.xlsx. Sheets to know: Compare_Countries (live comparison), Audit_Checks (17 tests), Audit_Findings, Method_Control (parameters), Anchor_Data, Estimate_Engine, Indicator_Results, Kenya_Guide_Alignment. After changing scores or parameters, recalculate, confirm Audit_Checks reads ALL PASS, then regenerate data.js.
