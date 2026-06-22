# The Delimitation Penalty

This is a Power BI project on a question India will be arguing about for the next
decade: when parliamentary seats get re-allocated by population, the states that
slowed their population growth lose political weight. I built the dataset myself
from public sources, then visualised the trade-off honestly, showing both the
penalty and the fairness argument that cuts the other way.

## The question I set out to answer

Lok Sabha seats have been frozen on the 1971 census since the 1970s, partly so
states would not be punished for succeeding at family planning. The Constitution
(131st Amendment) Bill, 2026 would unfreeze them and re-allocate on current
population. High-fertility states (mostly the Hindi belt) gain seats; states that
fell below the replacement fertility rate (mostly the South) lose them. I wanted
to quantify exactly who wins and who loses, and then check whether the grievance
holds up against the counter-argument.

## What I found

- The South loses 17 seats while the Hindi belt gains 23.
- 32 of 37 states and UTs are now below the 2.1 replacement fertility rate, and
  ten of those below-replacement states lose seats, 24 between them. That is the
  "penalty" in the title.
- The honest counterpoint: the current freeze under-represents fast-growing
  states. Measured as seats per crore of population, the South sits at 5.1 today
  and the Hindi belt at 4.0; after delimitation both converge near 4.45. So the
  reform does not invent an imbalance, it removes one.

The full write-up with all the numbers is in [docs/findings.md](docs/findings.md).

## How I built the dataset

The part of this project I am most willing to defend is the data, because I
compiled it myself and cited every figure. `data/build_dataset.py` produces one
row per state and union territory from:

- Census of India 1971 and 2011 population
- NFHS-4 and NFHS-5 fertility rates
- The current frozen 543-seat allocation
- Proposed seats from the PRS India tracker for the 131st Amendment Bill, with
  the rest computed by proportional allocation

Every value carries its source, and anything I computed rather than took from PRS
is flagged in the `source_proposed` column, so the dataset is auditable rather
than asserted.

## The dashboard

I designed it as a tight report that makes one argument cleanly: a diverging bar
of seat change by state, a scatter of fertility against seat change where the
upward slope is the story in one picture, and a representation view that puts the
counter-argument on screen. The build plan is in
[docs/dashboard_spec.md](docs/dashboard_spec.md) and the measures I wrote are in
[powerbi/dax_measures.md](powerbi/dax_measures.md).

## Repo layout

```
01-delimitation-penalty-powerbi/
├── data/
│   ├── build_dataset.py          # compiles the cited dataset
│   └── delimitation_dataset.csv  # 37 rows, one per state / UT
├── powerbi/
│   └── dax_measures.md           # the measures I use in the report
├── docs/
│   ├── findings.md               # the analysis, with numbers
│   └── dashboard_spec.md         # how the report is laid out
├── screenshots/                  # dashboard images
└── README.md
```

## Reproducing it

1. Rebuild the dataset to verify it: `python data/build_dataset.py`.
2. In Power BI Desktop, load `data/delimitation_dataset.csv` as a table named
   `States`.
3. Add the measures from `powerbi/dax_measures.md` and build the visuals in
   `docs/dashboard_spec.md`.

Built by Naguru Sai Harsha Vardhan.
