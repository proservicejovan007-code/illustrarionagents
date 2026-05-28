# Stage 6 — Layout Engine

**Status:** Phase 0 — scaffold only. Engine choice deferred to Spike 1 (D4–D6); single-page layout for Spike 2 lands D3 once Spike 1 has a frontrunner.

**What it does:** Renders the book chapter-by-chapter into individual chapter PDFs. Reads page manifests + upscaled images + project config (typography, colors, layouts), produces print-ready chapter PDFs.

**Chapter-by-chapter (not whole-book) rendering is mandatory** — prevents memory blowups on 240-page books.

**Input:**
- All page manifests in a chapter
- Upscaled images for each page (must be `PRINT_READY`)
- Project config (typography, colors, layout templates)

**Output:**
- `STORAGE_ROOT/{brand}/output/{book_id}/chapters/{book_id}_CH{NN}.pdf`
- Page-level status → `LAID_OUT`

**Rendering engine — TBD post-Spike 1:**
Two candidates being prototyped (Spike 1, D4–D6):
- **Puppeteer + Paged.js** (HTML/CSS with proper Paged Media support) — current frontrunner
- **`@react-pdf/renderer`** (React component tree → PDF)

Decision recorded in `/docs/decision-log.md` ADR-001 after Spike 1 completes.

**Page dimensions (bleed-inclusive):**
- 8.5×11 trim → render at **8.625×11.25** inches
- 6×9 trim → render at **6.125×9.25** inches (Phase 2 — Economic/Large Print only)

**How to run it locally:**
```bash
yarn workspace @wildlands/backend run worker:layout
```

**What can go wrong:**

| Symptom | Cause | Fix |
|---|---|---|
| OOM on full book | Rendering all pages in one Puppeteer / RPDFR session | Reset session per chapter (already in design) |
| Font not rendered (square boxes) | Font not registered with renderer | Pre-register Google Fonts at server boot |
| Text overflows page | No continuation logic | Implement overflow handler — auto continuation page with same layout shell |
| Wrong color (washed out) | Missing sRGB color profile | Embed via post-process (Ghostscript or pdf-lib) — see Stage 7 |
| Small-caps look wrong | Faked via CSS, font lacks proper SC | EB Garamond CSS-faked SC accepted for v1 (per ADR) |

**Design notes:**
- Typography specs loaded from project config — never hardcoded.
- Each layout template (1–9) is one component / one CSS file. No shared monoliths.
- Memory freed between chapters (close Puppeteer page or unmount RPDFR doc).
- Layout failures retry once with detailed error log; second failure → human review.
- The layout engine is the single highest-risk component (per spec Risk 1) — Spike 1 must pass before any of this code is written for production.
