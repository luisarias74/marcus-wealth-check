# MEMORY.md — Project State

This is the file Claude reads first. It tells you what is true and what has been decided.

## Current Status

**Phase 1 of `BUILD_PLAN.md` complete:** workspace structure scaffolded.

- Project root: `~/ARE_WE_OKAY_COMPETITION`
- All planning files created and filled.
- `ARTIFACT/index.html` exists as an empty placeholder.
- No artifact code written yet.

## Confirmed Decisions

These are locked. Do not relitigate without an entry in `LOGS/decision_log.md`.

- **One page only.** No wizard, no tabs, no routing.
- **Five inputs only.** Current age, annual income, current retirement savings, monthly savings, target retirement age.
- **25x rule.** Retirement target = estimated annual expenses × 25.
- **80% of annual income** is the default annual-expenses estimate.
- **7% annual growth** assumption for projected savings.
- **Four outcome states:** ahead, on track, close, behind.
- **Every state ends with action.** Behind → "here's what would close the gap." Close → small adjustment. On track → flexibility note. Ahead → opportunity (earlier retirement / lower pressure / more options).
- **Vanilla stack.** Single HTML file. Inline CSS and JS. No dependencies.
- **Disclaimer is one short line:** directional, not financial advice.
- **Design:** cream/paper background, black ink typography, one subtle accent color. Personal note feel, not bank UI.

## Open Items

None blocking. If a question comes up, add it to this section before proceeding.

## Next Action

**Phase 2 of `BUILD_PLAN.md`:** build `ARTIFACT/index.html`.

Specifically:
1. Layout: header, five inputs, single primary action, result panel.
2. Math: implement the calculation per `PRD.md` "Calculations."
3. Copy: pull every string from `VOICE.md`. Do not invent new wording.
4. Design: cream background, serif headline, sans body, one accent.
5. Verify against the test cases in `BUILD_PLAN.md` Phase 3.

## Competition Context

- Weekly Competition #2 — Artifact Sprint.
- Deadline: Saturday May 2, 12:00 PM EST.
- Client: Marcus, financial planner, Denver.
- Use case: Marcus sends this to a prospect before an intro call so they arrive with the basics already understood, saving the first 20 minutes of every call.
