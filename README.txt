FORBSPACE AVIATION AUTHORITY BENCHMARKING — APP V2.0.0

CONTENTS
- index.html: offline web application
- data.js: generated data snapshot from the audited workbook
- sw.js: service worker and offline cache
- manifest.webmanifest and icons: installable PWA assets

HOW TO RUN
1. Extract the ZIP file.
2. Serve the folder from a local web server or deploy the complete folder to a static HTTPS host.
3. Open index.html. For PWA installation and service-worker offline caching, use HTTPS or localhost.
4. Keep index.html, data.js, the manifest and icons together.

FUNCTIONS
- 26 country profiles
- all 10 weighted pillars for every country
- 90 scored indicators
- 1,700 country evidence-log records in this snapshot
- side-by-side comparison for up to six countries
- country and pillar filters, search, sorting and CSV exports
- indicator-level evidence and source links
- methodology, evidence caps, scoring status and provisional warnings

SCORING QUALIFICATION
The workbook contains 17 assessor-entered indicator scores, all in Kenya. The other 2,323 indicator-country slots receive a provisional calculation floor of 1 so every pillar calculates and all comparisons operate. This is a workbook workflow convention, not an evidence grade or verified maturity rating and must not be published as a definitive ranking. Evidence grades and direct-evidence counts are shown separately from assessor-scored coverage.

WORKBOOK INPUT WORKFLOW
Use the Assessor_Entry sheet in the audited workbook to enter a grade override (optional), a maturity score from 1 to 5 and a written rationale. Scoring_Matrix, Pillar_Score_Engine and Country_Summary calculate from those inputs. Blank assessor scores remain provisional floor values.

SOURCE OF TRUTH
The audited Excel workbook is the source of truth. This app is a static snapshot generated on 11 December 2026. If workbook data or assessor scores change, regenerate data.js and the app before deploying a new version.
