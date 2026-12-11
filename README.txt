FORBSPACE AVIATION AUTHORITY BENCHMARKING — APP V2.3.0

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
- 26 countries, all 10 weighted pillars per country
- 90 active scored indicators, with country-level evidence and assessment status
- 17 retained human-reviewed scores plus 2323 preliminary evidence-screening estimates, covering every country-indicator slot
- side-by-side comparison for up to six countries
- country and pillar filters, search, sorting and CSV exports
- indicator-level rationale, evidence grade, evidence log and source links
- methodology, evidence caps, assessment status and provisional warnings

SCORING QUALIFICATION
The workbook retains 17 existing Kenya assessor scores and fills the other 2323 slots with preliminary screening estimates derived from that country-indicator's direct evidence grade and source sufficiency. These estimates are provisional inputs for operational side-by-side comparison, not validated maturity ratings or definitive rankings. Each has a rationale and Pending assessor review status in Assessor_Entry. Grade X means no usable direct evidence was found in the reviewed log; it is distinct from maturity score.

WORKBOOK INPUT WORKFLOW
Use the Assessor_Entry sheet in the workbook. Enter an optional grade override, maturity score 1–5, and written rationale; the formula-driven scoring matrix, pillar engine and country summary then recalculate. Unreviewed estimates remain provisional. The Audit_Checks sheet contains live completeness checks. Open/save in Excel or a compatible spreadsheet app to recalculate formulas.

SOURCE OF TRUTH
The audited Excel workbook is the source of truth. This app is an offline snapshot generated on 11 December 2026. If workbook data or assessor scores change, regenerate data.js and redeploy the app bundle.
