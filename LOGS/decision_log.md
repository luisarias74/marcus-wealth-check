# Decision Log

Append-only. One entry per real decision. Format: `YYYY-MM-DD — decision — rationale`.

---

## 2026-05-01 — Workspace structure scaffolded
Created `~/ARE_WE_OKAY_COMPETITION/` with full planning surface (CLAUDE.md, SOUL.md, MEMORY.md, README.md, PRD.md, VOICE.md, BUILD_PLAN.md, FINAL_WRITEUP.md), `ARTIFACT/index.html` placeholder, and `LOGS/`. Lean Jake-style MWP layout so Claude has a stable place to think before any code is written.

## 2026-05-01 — One page, no wizard
Single-page artifact with all five inputs visible at once. Rationale: Marcus's prospects are non-experts; a wizard adds friction and signals "form" rather than "note." A one-pager reads like Marcus rather than like a bank app.

## 2026-05-01 — Five inputs, locked
Inputs are: current age, annual income, current retirement savings, monthly savings, target retirement age. Rationale: any sixth input pushes the artifact toward "calculator" and away from "directional check." Adding Social Security, taxes, or risk tolerance would multiply complexity without changing the answer Marcus needs the prospect to walk into the call with.

## 2026-05-01 — 25x rule, 7% growth, 80% expense ratio
These are Marcus's defaults. They're directional, not modeled. Rationale: matches the math Marcus already uses on calls; staying inside his framing means the artifact is a preview of the conversation, not a contradiction of it.

## 2026-05-01 — Four outcome states
Ahead / on track / close / behind. Rationale: three states felt too coarse (no "almost there" middle); five states felt like over-precision. Four maps cleanly to the conversational moves Marcus already makes.

## 2026-05-01 — Every state ends with a path
Behind → "$X/month closes the gap." Close → small adjustment. On track → flexibility framing. Ahead → years earlier or save less. Rationale: a verdict without an action is the bank-app failure mode. Marcus's value is the "what to do about it," and the artifact must mirror that.

## 2026-05-01 — Vanilla HTML/CSS/JS, single file
No React, Next.js, Tailwind, or any build step. Rationale: artifact must be sendable as a link or a file, hostable anywhere, and editable by Marcus without dev support. The competition is about the artifact, not the stack.

## 2026-05-01 — Disclaimer is one short line
"Directional, not financial advice." Full stop. Rationale: longer disclaimers signal lawyered-up corporate energy and undercut Marcus's voice. Marcus is a real planner; if the prospect wants real advice, they call him.

## 2026-05-01 — Skipped Vercel bootstrap skill on README write
Hook suggested running the Vercel `bootstrap` skill on README write. Declined: project is explicitly a single static HTML file with no deployment target, no framework, no env vars. CLAUDE.md forbids introducing build tooling or Next.js. User instructions take precedence over skill suggestions.
