# christmas-yoy

Christmas service attendance year over year for Southeast Christian Church, as
a Tableau dashboard extension. Hosted on GitHub Pages, read by a .trex in the
**Christmas Attendance YoY** workbook.

Built to the Student Vitals pattern: off-canvas crosstab feed worksheets, one
full-canvas extension zone, summary data API only, no `<permissions>` block.

`SETUP.md` is the step by step. This file is the reference.

---

## Repo contents

| File | What it is |
|---|---|
| `index.html` | The whole extension. Markup, styles and script in one file. |
| `christmas-yoy.trex` | The manifest. Add this to the dashboard in Tableau Desktop. |
| `SETUP.md` | Setup runbook. |
| `tableau.extensions.1.latest.min.js` | **Not in this repo. Copy it in.** |

## Required worksheets

All four on the same dashboard as the extension, floating, off canvas at
**x = -571429**. Names are matched exactly and are case sensitive. All four
read `Tableau_ChristmasAttendance_YoYFeed`.

### `feed_yoy_season`

Rows: `SeasonYear`, `KidsSource`

Measures: `TotalReported`, `TotalSameBasis`, `AdultInPerson`, `AdultOnline`,
`KidsReported`, `KidsVolunteers` as SUM. `VolunteersTracked`,
`ElementaryAllCampuses`, `IsCutoverYear` as **MAX**.

Drives the headline, the ten year chart, the basis band, and both small charts.

### `feed_yoy_night`

Rows: `SeasonYear`, `ServiceDate`, `ServiceDayAbbrev`. Measure:
`TotalReported`.

### `feed_yoy_campus`

Rows: `SeasonYear`, `CampusId`, `CampusName`. Measures: `TotalReported`,
`AdultInPerson`, `AdultOnline`, `KidsReported`, `KidsVolunteers`.

### `feed_yoy_service`

Rows: `SeasonYear`, `ServiceDate`, `ServiceDayAbbrev`, `ServiceTime`,
`ServiceName`. Measures: `TotalReported`, `AdultInPerson`, `KidsReported`.

## Extract, not live

This board is historical. An extract on a nightly refresh is right, and keeps
it fast. The live board is the one that needs a live connection.

## What the board shows, and the three breaks it states

**Ten Christmases** is `TotalReported`, each year counted the way that year was
actually counted. The latest season is dark, the rest light.

**The cutover.** Kids were counted by hand at the door through 2023 and from
check-in records from 2024. The 2024 bar carries a "New basis" label and the
charcoal band below spells it out. `TotalSameBasis` is the hand count for every
year, which is the only like-for-like series across the whole decade, and both
sit side by side in the band.

**Volunteers** have their own chart and are never inside the kids figure. They
are people who checked in at a kids door to serve. Volunteer check-in begins in
2022, so the series starts there rather than drawing five zeros. The view this
replaces folded them into the kids number, which is where the old dashboard's
roughly 40 percent inflation came from. 2025 published 3,495 kids; 2,214 were
children and 1,282 were volunteers.

**Online** has its own chart too, 2021 onward. It has never been inside the
published Christmas figure, and the workbook this replaces discarded it
silently rather than reporting it. Worth looking at: it peaked at 15,084 in
2022 and has fallen by two thirds since.

**Elementary at every campus from 2026** is flagged by
`ElementaryAllCampuses`, and the basis band adds a sentence when it is set.
Elementary check-in ran at 5 of 13 campuses through 2025. From 2026 it runs at
all 13, so the kids figure rises for a structural reason.

## A property, not a bug

The historical series is inherited from how services were named in Rock, and
that has not been consistent. 2019 counted the regular weekend of December 21
and 22 because those services were Dec-named that year; 2018 did not, because
its pre-Christmas Sunday was not. It only matters if someone compares those two
years closely. From 2024 onward every Dec-named service is on the 23rd or 24th,
so it does not recur.
