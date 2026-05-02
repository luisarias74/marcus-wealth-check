# Are We Okay? — Retirement Readiness Check

A one-page interactive artifact for Marcus, a financial planner in Denver. Built for Weekly Competition #2 (Artifact Sprint).

The artifact answers a single question: **"Are we okay?"**

It takes five inputs (age, income, savings, monthly contribution, target retirement age), runs Marcus's 25x rule with a 7% growth assumption, and returns one of four states — ahead, on track, close, or behind — each paired with a concrete next step.

## Project Layout

```
ARE_WE_OKAY_COMPETITION/
├── CLAUDE.md          # operating rules for Claude in this workspace
├── SOUL.md            # personality, anti-slop rules, tone tests
├── MEMORY.md          # current state, confirmed decisions, next action
├── README.md          # this file
├── PRD.md             # product requirements (problem, math, acceptance)
├── VOICE.md           # Marcus voice rules + sample copy per state
├── BUILD_PLAN.md      # five-phase build sequence
├── FINAL_WRITEUP.md   # 100-word competition submission
├── ARTIFACT/
│   └── index.html     # the artifact itself
└── LOGS/
    ├── decision_log.md
    └── change_log.md
```

## Open in VS Code

```bash
code ~/ARE_WE_OKAY_COMPETITION
```

If the `code` command is not on your PATH: open VS Code, then **Cmd+Shift+P → "Shell Command: Install 'code' command in PATH"**, then run the command above.

## View the Artifact

The artifact is a single static HTML file. No build step, no server needed.

**Easiest:**

```bash
open ~/ARE_WE_OKAY_COMPETITION/ARTIFACT/index.html
```

That opens it in your default browser.

**With live reload (optional):**

If you have VS Code's Live Server extension installed, right-click `ARTIFACT/index.html` in the VS Code sidebar and choose **Open with Live Server**.

**Or any local server:**

```bash
cd ~/ARE_WE_OKAY_COMPETITION/ARTIFACT
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Working with Claude Code

Claude reads `CLAUDE.md` automatically when launched in this directory. Before asking Claude to make a change, it will (and you should) read:

1. `MEMORY.md` — what is true now
2. `PRD.md` — what we're building
3. `VOICE.md` — how it should sound
4. `BUILD_PLAN.md` — which phase we're in

Append entries to `LOGS/change_log.md` and `LOGS/decision_log.md` as you go.

## Stack

Vanilla HTML, CSS, JS. One file. No dependencies. No build step. By design.
