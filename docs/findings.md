# Findings

All figures below come from `data/delimitation_dataset.csv`, which is built and
source-cited in `data/build_dataset.py`. Current seats are the frozen 543-seat
allocation; proposed seats follow the explicit numbers in the Constitution
(131st Amendment) Bill, 2026 where PRS India lists them, and proportional
allocation by 2011 population for the rest.

## The headline

Across 37 states and union territories, the redistribution moves seats from
south and east to the Hindi belt.

| Region | Current | Proposed | Change |
|--------|--------:|---------:|-------:|
| Hindi belt | 190 | 213 | +23 |
| West | 76 | 79 | +3 |
| North | 27 | 27 | 0 |
| East | 77 | 75 | −2 |
| Northeast | 25 | 22 | −3 |
| South | 129 | 112 | −17 |

## The penalty

32 of the 37 units have fertility below the 2.1 replacement rate. Ten of those
below-replacement states lose seats, 24 seats between them. In other words, a
large share of the states that did the most to slow population growth are the
ones that lose political weight. That is the "penalty" the title points at: seats
are allocated on population, so the regions that controlled their population are
allocated less of the house.

## The honest counterpoint

A good analyst shows the other side, and this is where the project earns its
credibility. The current freeze is itself unfair: it locks representation to 1971
population, so a fast-growing state today is under represented.

Measured as seats per crore of 2011 population:

- South: 5.14 today, falling to 4.46 after delimitation
- Hindi belt: 3.96 today, rising to 4.44 after delimitation

So delimitation does not invent an imbalance; it removes one, by pulling both
regions toward the same representation per person. The grievance is real and the
correction is also real. The dashboard is built to show both, which is the point
worth defending in an interview: the data supports a fairness argument in each
direction, and the disagreement is about which fairness, equal representation per
person or protection for states that met a national family-planning goal.

## Caveats

- Andhra Pradesh and Telangana are handled as the post-2014 split; 1971
  population is apportioned, and that row is flagged.
- Proposed seats for states without an explicit PRS figure are computed by
  proportional allocation and flagged `computed` in `source_proposed`. They are
  estimates, not official numbers.
- Fertility is NFHS-4 and NFHS-5; seat allocation in reality also folds in
  delimitation rules this dataset simplifies.
