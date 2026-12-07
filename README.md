# DNA Primer — Web

Website version of the **DNA Primer** Android app: design PCR primers in the browser.
A Department of Biotechnology project by **Paul Renaldi** (I B.Sc. Biotechnology),
Arignar Anna College (Arts & Science), Krishnagiri.

- `index.html` — landing page: college-logo loading screen, 3D DNA helix, PCR simulator,
  live primer checker, "your name in DNA", DNA quiz, APK download + QR code.
- `tool.html` — the full DNA Primer tool (Design, Universal, Check, Saved), same engine as the app.
- `api/ncbi.js` — Vercel function so NCBI search and Primer-BLAST work from the browser.

Deploy: import this repo on vercel.com (Framework: Other, no build command).
