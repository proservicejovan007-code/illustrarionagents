# Stage 2 — Scene & Page Planner

**Status:** Phase 0 — scaffold only. A minimal Spike 2 implementation (deterministic, single layout) lands D2–D3; full 9-layout logic lands in Phase 2.

**What it does:** For each page manifest, picks the layout template (1–9) and assembles the complete image generation prompt by combining the master style block, layout shell, illustration subject, annotations, and warnings.

**Input:**
- One page manifest (`{book_id}_P{NNN}.json`)
- Project config (typography, brand, master_style_block reference)
- Active brand's master style block text

**Output:**
- `image_prompt` field added to page manifest
- `layout_template` confirmed/locked on page manifest
- DB job enqueued in BullMQ `image-generation` queue
- Returns: `{ page_id, layout_template, prompt_char_count, queued: true }`

**Layout selection decision tree:**
```
is_danger_page == true             → LAYOUT_4_DANGER_WARNING
page_type == 'CHAPTER_OPENER'      → LAYOUT_5_CHAPTER_OPENER
page_type == 'BACK_MATTER_TABLE'   → LAYOUT_6_BACK_MATTER
page_type == 'TECHNICAL_DIAGRAM'   → LAYOUT_9_DIAGNOSTIC_DIAGRAM
page_type == 'TRACK_OR_HABITAT'    → LAYOUT_7_SCATTERED_VIGNETTES
page_type == 'TREE_OR_TALL_PLANT'  → LAYOUT_8_MARGIN_ILLUSTRATION
word_count < 200                   → LAYOUT_3_ILLUSTRATION_DOMINANT
word_count > 400                   → LAYOUT_2_TEXT_HEAVY
else                               → LAYOUT_1_STANDARD
```

**How to run it locally:**
```bash
curl -X POST http://localhost:8001/api/projects/{id}/plan \
  -H "Authorization: Bearer $TOKEN"
```

**What can go wrong:**

| Symptom | Cause | Fix |
|---|---|---|
| Prompt > 4000 chars | gpt-image-1 prompt cap | Truncate annotations; log warning; never silently drop subject |
| Wrong layout picked | Edge case in decision tree | Add manual override per page via API |
| Missing zone icons | Brand config missing zone definitions | Fail loudly — block the page until config updated |

**Design notes:**
- Claude is NOT used at this stage in v1 — pure deterministic logic over manifest data.
- Future: Claude could be added as a layout judge for edge cases, but only with structured output and human override.
- The full image prompt is logged at INFO level for auditability.
