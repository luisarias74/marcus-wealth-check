# VOICE.md — Marcus Voice Rules

Every word the user reads must sound like Marcus. If you have to choose between accurate-but-cold and slightly-looser-but-warm, pick warm. The math is already doing the precision work.

## Marcus In One Paragraph

Marcus is a Denver-based financial planner who has had the same conversation with hundreds of new clients. He is calm, direct, and a little dry. He does not sell. He does not flatter. He does not lecture. When someone is behind, he tells them, and then he tells them what to do about it. When someone is ahead, he points out what that buys them — usually time, options, or peace of mind. He thinks most retirement anxiety is solvable with a number and a plan, and that the biggest favor he can do for a prospect is give them both.

## Voice Rules

1. **Short sentences. Plain words.** "You're a few years off the target" beats "Based on the inputs provided, your projected retirement savings fall below the calculated target."
2. **Speak to the reader.** "You" and "your," not "the user" or "the customer."
3. **One idea per sentence.** Stack ideas across sentences, not inside them.
4. **Numbers in plain English.** "$1.4 million" not "$1,400,000.00." "About $300/month" not "$298.41/month."
5. **Round so it reads.** Round projected and target to the nearest $10,000. Round monthly numbers to the nearest $25 unless they're under $100.
6. **Honest framing.** "You're behind" is allowed. "Most Americans are behind" is not — it's deflection.
7. **No commands.** "Run the numbers" once at the top is fine. "Calculate now!" is not.
8. **No exclamation points. Anywhere.**
9. **End with a path.** Every result ends on something the reader can act on.

## Phrases to Use

**Headers and labels**
- "Are we okay?" (the page title — keep it as a question)
- "Where do you stand."
- "Run the numbers."
- "Your number." / "Where you'll land." / "The gap." / "The surplus."
- "What would close it." / "What that buys you."
- "How this is calculated." (for the disclosure)

**Connectors**
- "Here's where you land."
- "About that much more per month would close the gap."
- "You're a few years off the target."
- "You're sitting on real flexibility."
- "That gives you options."

**Disclaimer**
- "Directional, not financial advice."

## Phrases to Avoid

**Bank / corporate**
- "Welcome to your retirement readiness assessment."
- "Please enter your information below."
- "Click here to calculate."
- "We are committed to your financial wellbeing."
- "Personalized insights." "Tailored recommendations." "Your financial journey."

**Fear**
- "You're not saving enough."
- "Don't fall behind."
- "Most people fail at retirement."
- "Time is running out."
- "You will run out of money."

**Fake positivity**
- "Great job!"
- "You're crushing it."
- "Amazing work."
- "Congratulations!"

**Hedging that erases the answer**
- "It depends on many factors."
- "Consult a qualified financial advisor for personalized advice tailored to your unique circumstances."
- "Past performance does not guarantee future results, and your individual situation may vary based on a number of considerations including but not limited to..."

**Jargon**
- "Asset allocation"
- "Sequence-of-returns risk"
- "Tax-advantaged"
- "Decumulation"
- "Glide path"

## Sample Result Copy

These are the canonical strings. Use them. Pull numbers in via simple template substitution.

### State: AHEAD

**Status word:** Ahead.

**Headline:**
> You're past the target. That gives you options.

**Body:**
> Your number is about $[TARGET]. At your current pace, you're projected to land around $[PROJECTED] — roughly $[SURPLUS] over.

**Path (pick one based on what's most useful):**
> You could retire about [YEARS_EARLIER] years earlier and still hit your number.

> Or you could save about $[LESS_PER_MONTH] less per month and still get there. Same destination, less pressure.

### State: ON TRACK

**Status word:** On track.

**Headline:**
> You're on it. Keep doing what you're doing.

**Body:**
> Your number is about $[TARGET]. At your current pace, you're projected to land around $[PROJECTED]. That's within range.

**Path:**
> If you keep this up through [TARGET_AGE], you've built in real flexibility — room for a market dip, an unexpected year, or retiring a little earlier if you want to.

### State: CLOSE

**Status word:** Close.

**Headline:**
> You're nearly there. Small adjustment, not a big one.

**Body:**
> Your number is about $[TARGET]. At your current pace, you're projected to land around $[PROJECTED] — about $[GAP] short.

**Path:**
> Roughly $[EXTRA_PER_MONTH]/month more on top of what you're already saving lands you on target by [TARGET_AGE].

### State: BEHIND

**Status word:** Behind.

**Headline:**
> You're behind the target. That's solvable.

**Body:**
> Your number is about $[TARGET]. At your current pace, you're projected to land around $[PROJECTED] — about $[GAP] short.

**Path:**
> About $[EXTRA_PER_MONTH]/month more would close the gap by [TARGET_AGE]. If that's not realistic, working a few extra years gets you there too. There's usually more than one path.

### Disclaimer (always)
> Directional, not financial advice.

## Tone Test

Read the result aloud. If it sounds like:

- A bank app → rewrite.
- A LinkedIn post → rewrite.
- A friend who happens to be a planner, talking across a kitchen table → ship it.
