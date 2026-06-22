# Dashboard spec

The build target is a single, tight Power BI report (one or two pages) that
makes one argument cleanly. Resist adding visuals that do not serve it.

## Page 1: The penalty

Top band, four KPI cards:

- Total current seats (543)
- Total proposed seats
- Net change for states below replacement fertility
- Count of states below replacement

Main visual, a diverging bar chart:

- One bar per state, length = `seat_change`, sorted descending
- Colour by `region` (or simply green for gains, red for losses)
- This is the chart that shows the Hindi belt clustered at the top gaining and
  the South clustered at the bottom losing

Supporting visual, a scatter plot:

- X axis = `tfr_nfhs5_2019_21` (recent fertility)
- Y axis = `pct_seat_change`
- The upward slope is the story in one picture: lower fertility, fewer seats.
  Add a trend line.

Slicer: `region`, so a reviewer can isolate the South or the Hindi belt.

## Page 2 (optional): Representation fairness

- Clustered bar: seats per crore, current vs proposed, by region. This is the
  counter argument, that delimitation corrects a real under representation of
  fast-growing states, and an honest dashboard shows both sides.
- A table with the source columns (`source_proposed`) visible, so the numbers
  are auditable.

## Interactions

- Drill through from a region on page 1 to the state detail.
- Cross filter the scatter from the diverging bar.

## Design notes

- Two or three colours, no more. Region colour should be consistent across both
  pages.
- Title the page with the `Headline` measure so it reads as a sentence.
- Keep one decimal on rates, none on seat counts.

## After building

Export two or three screenshots into `screenshots/` and embed them in the
README so the report is visible on GitHub without opening Power BI.
