Aviation Benchmarking: installable app
=======================================
Files: index.html (the app), manifest.webmanifest, sw.js (offline support), icons/.

Quickest use: open index.html in any browser. It works on its own with no internet.

To install it as an app (home-screen icon, own window, works offline):
1. Put this whole folder on any HTTPS web host (GitHub Pages, Netlify, Cloudflare Pages, your own server).
2. Open the address on your phone or computer.
3. Android or Chrome/Edge: tap "Install app" in the app header (or the browser menu > Install). iPhone: Share > Add to Home Screen.
Installing needs HTTPS (or localhost). Opening the file directly cannot be installed.

To update the data: re-run the build from the workbook, replace index.html, and raise the version in sw.js (const V='bm-v1' to 'bm-v2') so installed copies refresh.
Data: Benchmark_Complete_Comparison.xlsx, built 2026-12-07.
