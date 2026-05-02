# BUILD_PLAN.md — Five-Phase Build

One phase at a time. Each phase has acceptance criteria. Do not start the next phase until the current one passes.

---

## Phase 1 — Folder + Memory ✅ COMPLETE

Set up the workspace so Claude has a stable place to think.

**Tasks**
- Create `~/ARE_WE_OKAY_COMPETITION/`.
- Create subfolders: `ARTIFACT/`, `LOGS/`.
- Create planning files: `CLAUDE.md`, `SOUL.md`, `MEMORY.md`, `README.md`, `PRD.md`, `VOICE.md`, `BUILD_PLAN.md`, `FINAL_WRITEUP.md`.
- Seed `LOGS/decision_log.md` and `LOGS/change_log.md`.
- Stub `ARTIFACT/index.html` with a placeholder comment.

**Acceptance**
- All files exist.
- `MEMORY.md` reflects current state.
- Workspace opens cleanly in VS Code.

---

## Phase 2 — Build Artifact

Implement `ARTIFACT/index.html`. Single file. Vanilla.

**Tasks**

1. **Skeleton**
   - One HTML document.
   - Inline `<style>` and `<script>`.
   - Optional: one Google Fonts link (a serif for the headline, a clean sans for body). If unsure, system fonts are fine.

2. **Layout**
   - Header: "Are we okay?" as the page title in a serif. One subtitle line in Marcus voice.
   - Inputs panel: five fields, all visible, labeled in plain English. Currency fields show a `$` prefix; age fields show "years" suffix.
   - Single primary action button: "Run the numbers." (Or no button — recompute live as inputs change. Pick one. Live recompute is fine.)
   - Result panel: hidden until valid inputs exist; appears below.

3. **Math**
   - Implement the formulas in `PRD.md` exactly.
   - Round display values per `VOICE.md` rule 5.

4. **States**
   - Branch on the `state` value to render the correct copy block from `VOICE.md`.
   - Substitute numbers via simple string templating.

5. **Design**
   - Background: cream / off-white (e.g. `#f6f1e7` range — pick one and stick with it).
   - Text: near-black (`#1a1a1a` or `#111`).
   - Accent: one subtle color for the status word and key numbers (e.g. a muted ink-blue, deep green, or burnt orange — pick one).
   - Type: serif headline, sans body. Generous line-height. No drop shadows. No gradients.
   - Layout: single column, max ~640px wide, centered. Mobile-first.

6. **Polish**
   - Inputs: numeric input mode, sensible min/max.
   - Empty / invalid state: result panel does not render until all five fields are valid.
   - Disclaimer line at the bottom of the result panel.
   - One small "How this is calculated" disclosure (a `<details>` element is enough). Plain language.

**Acceptance**
- All criteria in `PRD.md` "Acceptance Criteria" pass.
- All four output states render with the correct copy from `VOICE.md`.
- File loads with no console errors.

---

## Phase 3 — Test Cases

Run these by hand. Note results in `LOGS/change_log.md`.

| # | Inputs | Expected State | Notes |
|---|---|---|---|
| 1 | age 30, income $80k, savings $20k, monthly $500, target 65 | on track or ahead | Standard "decent saver" baseline. |
| 2 | age 30, income $80k, savings $1k, monthly $100, target 65 | behind | Should produce a real "extra/month" number. |
| 3 | age 50, income $120k, savings $50k, monthly $500, target 65 | behind | Late starter, big gap. Path should still feel solvable, not scolding. |
| 4 | age 35, income $150k, savings $200k, monthly $2,000, target 60 | ahead | Should offer "retire X years earlier" or "save less" framing. |
| 5 | age 40, income $100k, savings $150k, monthly $1,000, target 65 | on track or close | Boundary case — confirm the threshold logic reads right. |
| 6 | age 28, income $60k, savings $5k, monthly $300, target 67 | close or behind | Young, thin savings, long runway. |
| 7 | age 65, income $90k, savings $1.2M, monthly $0, target 67 | ahead | Already-retired-ish profile. |
| 8 | age 30, income $80k, target 25 (invalid) | input error | Target must be > current age — should not compute. |
| 9 | age "abc", others valid | input error | Non-numeric input handled gracefully. |
| 10 | All fields empty | no result rendered | Empty state should be quiet, not error-loud. |

**Acceptance**
- 1–7 produce sensible numbers and copy.
- 8–10 fail gracefully without breaking the page.
- The status word and headline always match the underlying numbers (no "behind" with a positive surplus, etc.).
- Read each result aloud and pass the tone test from `VOICE.md`.

---

## Phase 4 — Polish

Only after Phase 3 passes.

**Tasks**
- Tighten typography: line lengths under ~72 chars at desktop width, comfortable line-height (1.5–1.65).
- Add a subtle hover/focus state to inputs (border color shifts to accent).
- Confirm tab order is sensible.
- Confirm the page reads well at 320px (iPhone SE) up through 1440px.
- Confirm keyboard-only use works: every input reachable, button activatable.
- Confirm contrast: black ink on cream meets WCAG AA at body size.
- Confirm reduced-motion: no animation that would bother a user with `prefers-reduced-motion`.
- Add a `<title>` and a single `<meta name="description">` so the file has a real identity if Marcus ever hosts it.
- Optional `localStorage` of the last entry so refresh doesn't wipe the form.

**Acceptance**
- Looks intentional, not template.
- No layout shift between empty and populated result states.
- Passes a quick read-through with Marcus's voice in mind — no sterile bank phrasing slipped in.

---

## Phase 5 — Final Writeup

**Tasks**
- Update `MEMORY.md` "Current Status" to "shipped."
- Finalize `FINAL_WRITEUP.md` (the 100-word competition submission). Read it out loud. Trim until it's tight.
- Confirm `LOGS/decision_log.md` and `LOGS/change_log.md` are current.
- Confirm `ARTIFACT/index.html` opens cleanly with `open ~/ARE_WE_OKAY_COMPETITION/ARTIFACT/index.html`.

**Acceptance**
- Submission is ≤ 100 words and sounds like Marcus, not like a pitch deck.
- All files reflect the shipped state.
- Submitted before Saturday May 2, 12:00 PM EST.
