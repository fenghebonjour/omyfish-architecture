# The chatbot said "6 walleye" on a day walleye was closed

**Area:** AI · Python · FastAPI
**Question it answers:** where should an LLM *not* be used?

## What happened

On 2026-11-22, the Regs & Tips demo was asked "walleye limit in zone 8". It answered "6 walleye per day". That's right for most lakes in zone 8, but wrong on the St. Lawrence and its connected waters, where most Montréal anglers fish: there, keeping walleye was **illegal that day** (fall closure, Nov 1 – Dec 19). An angler who followed the answer could be fined.

## The data was right; the design wasn't

The official tables were already in our snapshot. Every failure was in how they were picked and handed to the LLM:

| | Cause |
|---|---|
| B | The question named only the zone. The "this water may differ" warning existed only in the LLM's context, and the LLM shortened it to "always double-check". |
| C | "St. Lawrence" never matched the official title "Saint-Laurent". |
| D | The LLM got the open periods only, with no date and no rule that a gap between periods means closed. It had to infer "closed today" on its own. |
| E | Located by position, the river was missed: its exception has one coordinate, about 40 km from Montréal. |
| F | A named water also got the zone's rule, so the LLM saw two limits for the same water. |

Each cause got its own regression test before it was fixed.

## The decision

**Rules questions are answered by code, not by the LLM.** Even after fixing B–F, with the correct, grouped facts in its context, the LLM still dropped the closure in **about 2 of 8 live runs** and answered just "6 walleye". A rule that's right 75% of the time isn't a rule.

So:
- A pure function computes *open*, *closed* (and the day it reopens), *no fishing* or *unknown* for a species, a water and a day. "Today" is a parameter, so every case is testable with a fixed date.
- A question about limits, seasons or legality gets a card written by code. The LLM still answers tackle and technique questions, with the same facts in its context.
- When the data can't answer, the result is **unknown**, never a guess.

```python
def status_on(rules: list, species: str, day: date, zone_rules: Optional[list] = None) -> Status:
    """`rules` is one table (the zone's or one exception's); `zone_rules` is the zone
    table that its "same as the zone" rows refer to (None for the zone table itself)."""
    rows = rules_for_species(rules, species)
    current = next((r for r in rows if r.start and r.start <= day <= r.end), None)
    if current:
        limits = _limits(current, species, day, zone_rules)
        if limits is None:
            return Status(UNKNOWN)
        state = NO_FISHING if limits.catch_limit.lower().startswith("fishing prohibited") else OPEN
        return Status(state, current.end, limits)
    # … otherwise closed, with the day it reopens
```

Reading the official tables correctly took more work than the code: an exception's table *replaces* the zone's, never merges with it; a day no row covers is closed; "same as the zone" borrows the zone's limit but never its dates. About 25 separate official exceptions hide behind the everyday name "the St. Lawrence".

## Limits

- The engine is only as good as the snapshot. Rules change every season, and each new snapshot has to be checked again.
- Some questions (possession across waters, for example) aren't in our data. The answer is "unknown" until it's checked against the official text.

## What it shows

Generating an answer is cheap; being accountable for it isn't. The LLM is a writer here, not a source.
