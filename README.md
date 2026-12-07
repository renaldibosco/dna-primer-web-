# DNA Primer — Web

![live](https://img.shields.io/badge/live-vercel-000000?style=flat-square&logo=vercel) ![stack](https://img.shields.io/badge/stack-HTML_·_JS_·_Vercel-22d3ee?style=flat-square) ![license](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**[▶ Open the live site](https://dna-primer-web.vercel.app)** · **[Open the tool](https://dna-primer-web.vercel.app/tool.html)** · **[⬇ Android app](https://dna-primer-web.vercel.app/downloads/DNA-Primer-1.3.1.apk)**

<p><img src="assets/screenshots/home.png" width="49%" alt="Home page"> <img src="assets/screenshots/gel.png" width="49%" alt="Gel simulator"></p>


Website version of the **DNA Primer** Android app: design PCR primers in the browser.
A Department of Biotechnology project by **Paul Renaldi** (I B.Sc. Biotechnology),
Arignar Anna College (Arts & Science), Krishnagiri.

- `index.html` — landing page: college-logo loading screen, 3D DNA helix, PCR simulator,
  live primer checker, "your name in DNA", DNA quiz, APK download + QR code.
- `tool.html` — the full DNA Primer tool (Design, Universal, Check, Saved), same engine as the app.
- `api/ncbi.js` — Vercel function so NCBI search and Primer-BLAST work from the browser.

Deploy: import this repo on vercel.com (Framework: Other, no build command).

---

**Author:** Paul Renaldi · B.Sc. Biotechnology, Arignar Anna College (Arts & Science), Krishnagiri · [GitHub](https://github.com/renaldibosco)  
**License:** MIT, see [LICENSE](LICENSE).
