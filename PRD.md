# PRD.md — Are We Okay? Retirement Readiness Check

## Problem

Marcus, a financial planner in Denver, spends the first 20 minutes of every intro call walking prospects through the same retirement math. Most prospects arrive blank: they have never compared their savings against a target, and they have no idea whether they are on track.

Marcus wants to send a single artifact ahead of the call. The prospect runs their numbers in two minutes and arrives understanding the basics, so the call can start on the second 20 minutes — strategy, tradeoffs, real conversation — instead of the first 20 minutes of catch-up math.

## Audience

- **Primary:** Prospects Marcus is about to meet with. Adults aged ~28–60 with some retirement savings and an income, but no fluency in financial planning.
- **Secondary:** Marcus himself, who will demo the artifact in calls and on his site.

The artifact is not for sophisticated investors or DIY personal-finance enthusiasts. It is for the person who has been meaning to "figure out retirement" for years.

## Inputs

Exactly five. No more.

| Input | Type | Notes |
|---|---|---|
| Current age | integer, 18–80 | The prospect's age today. |
| Annual income (gross) | currency, USD | Used to estimate annual expenses. |
| Current retirement savings | currency, USD | All retirement-style accounts combined (401k, IRA, brokerage earmarked for retirement). One number. |
| Monthly savings | currency, USD | What they put toward retirement each month, total across vehicles. |
| Target retirement age | integer, must be > current age, ≤ 80 | When they want to stop working. |

All five visible at once. No wizard. No "next" button.

## Calculations

**Estimated annual expenses in retirement**
```
expenses = annualIncome * 0.80
```

**Retirement target (25x rule)**
```
target = expenses * 25
```

**Years until retirement**
```
years = targetRetirementAge - currentAge
```

**Projected savings at retirement**

Compound the current savings annually at 7%, plus the monthly contributions compounded monthly at the same nominal annual rate.

```
r_annual = 0.07
r_monthly = 0.07 / 12

futureCurrent = currentSavings * (1 + r_annual)^years

n = years * 12
// Future value of an ordinary annuity (monthly contributions)
futureContribs = monthlySavings * (((1 + r_monthly)^n - 1) / r_monthly)

projected = futureCurrent + futureContribs
```

**Gap or surplus**
```
delta = projected - target          // negative = gap, positive = surplus
deltaPct = delta / target           // signed
```

**State**
```
if (deltaPct >= 0.10)        state = "ahead"
else if (deltaPct >= -0.05)  state = "on track"
else if (deltaPct >= -0.20)  state = "close"
else                         state = "behind"
```

**If behind or close — required additional monthly contribution**

Solve the annuity formula for the monthly contribution that makes `projected == target`, holding everything else constant.

```
shortfall = target - futureCurrent
neededMonthly = shortfall * r_monthly / ((1 + r_monthly)^n - 1)
extraPerMonth = max(0, neededMonthly - monthlySavings)
```

**If ahead — opportunity framing**

Surface one of:
- Years they could retire earlier (solve `years` for `projected == target` with the same contribution).
- How much less per month they could save and still hit the target.
- Headroom: how much over target they're projected to land.

Pick the one that feels most useful. Default: years earlier.

## Output States

Each state shows:

1. **The status word.** ahead / on track / close / behind. One word.
2. **The headline.** A single sentence in Marcus's voice. (See `VOICE.md`.)
3. **The numbers.** Target, projected, gap or surplus. Three lines. Plain.
4. **The path.** What the user can do.
   - Behind: "About $X/month more would close the gap."
   - Close: "Roughly $X/month more lands you on target."
   - On track: "If you keep this up, here's the flexibility you've built in."
   - Ahead: "You could retire about Y years earlier, or save $X/month less."
5. **One-line disclaimer.** "Directional, not financial advice."

## Acceptance Criteria

The artifact ships when all of the following are true:

- [ ] Single HTML file at `ARTIFACT/index.html`. Inline CSS and JS. No external dependencies (one optional Google Fonts call is OK).
- [ ] All five inputs visible on a single page. No wizard.
- [ ] Inputs validate: numbers only, target retirement age > current age, all values ≥ 0.
- [ ] Math matches the formulas above.
- [ ] All four output states render correctly with the correct copy from `VOICE.md`.
- [ ] Behind/close states show a real "extra per month" number.
- [ ] Ahead state shows a real "years earlier" or "save less per month" number.
- [ ] Result panel updates without a full page reload.
- [ ] Cream/paper background, black ink, one subtle accent. Reads like a note, not a bank app.
- [ ] Loads in under one second on a normal connection.
- [ ] Works on iPhone Safari and desktop Chrome at minimum.
- [ ] Disclaimer present, one short line, not buried.
- [ ] No fear-based copy. No fake positivity. No emoji.

## Disclaimer

> Directional, not financial advice.

That is the entire disclaimer. Do not extend it. Do not add lawyerly hedging. Marcus is a real planner; if a prospect wants real advice, they can talk to him.

## Non-Goals

Explicitly out of scope:

- Social Security estimation
- Tax assumptions or tax-advantaged account modeling
- Inflation toggles
- Spouse / dual-income modeling
- Risk tolerance questionnaires
- Monte Carlo simulation
- Account aggregation, Plaid, or any data import
- Account creation, login, or saved sessions
- Charts and graphs
- PDF export
- Email capture or lead-gen forms
