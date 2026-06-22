# DAX measures

Paste these into Power BI after loading `delimitation_dataset.csv` as a table
named `States`. The dataset is one row per state or union territory, so every
measure aggregates across the rows the visual is filtered to (a region, a
fertility band, or the whole country).

## Core totals

```dax
Total Current Seats  = SUM(States[current_ls_seats])
Total Proposed Seats = SUM(States[proposed_ls_seats])
Net Seat Change      = [Total Proposed Seats] - [Total Current Seats]
Total Population 2011 = SUM(States[pop_2011])
```

## Representation: the heart of the argument

Seats per crore of population is the fairness yardstick. Before delimitation,
seats are frozen on the 1971 census, so a state that grew fast is under
represented today. After delimitation, seats track 2011 population, so this
number converges.

```dax
Pop in Crore = DIVIDE([Total Population 2011], 10000000)

Seats per Crore (Current)  = DIVIDE([Total Current Seats],  [Pop in Crore])
Seats per Crore (Proposed) = DIVIDE([Total Proposed Seats], [Pop in Crore])

Representation Gap = [Seats per Crore (Current)] - [Seats per Crore (Proposed)]
```

## The penalty framing

A state is penalised when it cut fertility (now below the 2.1 replacement rate)
yet loses seats. These measures isolate that group.

```dax
States Below Replacement =
CALCULATE(
    DISTINCTCOUNT(States[state]),
    States[below_replacement] = "Yes"
)

Seats Lost by Below-Replacement States =
CALCULATE(
    [Net Seat Change],
    States[below_replacement] = "Yes",
    States[seat_change] < 0
)

% Seat Change =
DIVIDE([Net Seat Change], [Total Current Seats])
```

## Region comparison helpers

Used by the headline visual that contrasts the Hindi belt with the South.

```dax
Hindi Belt Net Change =
CALCULATE([Net Seat Change], States[region] = "Hindi-belt")

South Net Change =
CALCULATE([Net Seat Change], States[region] = "South")
```

## A measure-driven conditional title

Dynamic titles read well in a portfolio. Bind this to a card or the page title.

```dax
Headline =
VAR Gain = [Hindi Belt Net Change]
VAR Loss = [South Net Change]
RETURN
    "Hindi belt gains " & FORMAT(Gain, "+0") &
    " seats, the South loses " & FORMAT(ABS(Loss), "0")
```
