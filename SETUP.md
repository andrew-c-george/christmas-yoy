# Christmas YoY: setup runbook

Every step, in order. Roughly 45 minutes. Independent of the live build apart
from sharing the same view layer.

---

## Part 1. GitHub, about 10 minutes

**1.1** Create a new public repo named `christmas-yoy` under
`andrew-c-george`. Public matters: GitHub Pages will not serve a private repo
on a free account.

**1.2** Put these in the root:

```
index.html
christmas-yoy.trex
README.md
SETUP.md
tableau.extensions.1.latest.min.js
```

**1.3** Copy `tableau.extensions.1.latest.min.js` from `yoy-attendance` or from
`christmas-live`. It must sit beside `index.html`, not in a subfolder.

**1.4** Push to `main`.

**1.5** Settings, Pages. Deploy from a branch, `main`, folder `/ (root)`.

**1.6** Open `https://andrew-c-george.github.io/christmas-yoy/index.html`. You
should see **Connecting to the dashboard.** That is correct outside Tableau.

---

## Part 2. Tableau Cloud safe list, about 2 minutes

Settings, Extensions, Dashboard Extension Safe List. Add:

```
https://andrew-c-george.github.io/christmas-yoy/index.html
```

Full data access: **No**. User prompts: **No**.

---

## Part 3. The workbook, about 25 minutes

New workbook. Save as **Christmas Attendance YoY**.

### 3.1 Data source, EXTRACT

Connect to Azure SQL, one data source on
`dbo.Tableau_ChristmasAttendance_YoYFeed`. Name it **Christmas YoY Feed**.

Set the connection to **Extract**, not Live. This board is historical, it does
not need to be live, and an extract keeps it fast. Schedule the refresh
nightly. On the 23rd and 24th, bump it to hourly if anyone wants to watch the
YoY board fill in alongside the live one, then put it back.

All four worksheets read this one data source.

### 3.2 Worksheet `feed_yoy_season`

Name it exactly. Lower case, underscores, case sensitive.

Rows: `SeasonYear`, `KidsSource`

Measure Values on Text, with these and nothing else:

| Measure | Aggregation |
|---|---|
| TotalReported | SUM |
| TotalSameBasis | SUM |
| AdultInPerson | SUM |
| AdultOnline | SUM |
| KidsReported | SUM |
| KidsVolunteers | SUM |
| VolunteersTracked | **MAX** |
| ElementaryAllCampuses | **MAX** |
| IsCutoverYear | **MAX** |

The three MAX ones are flags. Summed, they become counts and the board reads
them as nonsense.

### 3.3 Worksheet `feed_yoy_night`

Rows: `SeasonYear`, `ServiceDate`, `ServiceDayAbbrev`

`ServiceDate` as **Exact Date**, discrete.

Measure Values on Text: `TotalReported` as SUM.

### 3.4 Worksheet `feed_yoy_campus`

Rows: `SeasonYear`, `CampusId`, `CampusName`

Measure Values on Text, all SUM: `TotalReported`, `AdultInPerson`,
`AdultOnline`, `KidsReported`, `KidsVolunteers`.

### 3.5 Worksheet `feed_yoy_service`

Rows: `SeasonYear`, `ServiceDate`, `ServiceDayAbbrev`, `ServiceTime`,
`ServiceName`

`ServiceDate` as **Exact Date**, discrete.

Measure Values on Text, all SUM: `TotalReported`, `AdultInPerson`,
`KidsReported`.

No filters on any of the four. The extension filters for itself.

### 3.6 Dashboard

New dashboard named **Christmas Year Over Year**.

Size: **Fixed size**, 1440 x 1100.

Drag an **Extension** object on. Choose **Access Local Extensions**, select
`christmas-yoy.trex`. Allow it.

Extension zone: **Floating**, Layout:

```
x: 0    y: 0    w: 1440    h: 1100
```

Then drag each of the four feed sheets on, set each to **Floating**, and place
them off canvas:

```
feed_yoy_season    x: -571429   y: 0      w: 400   h: 300
feed_yoy_night     x: -571429   y: 400    w: 400   h: 300
feed_yoy_campus    x: -571429   y: 800    w: 400   h: 300
feed_yoy_service   x: -571429   y: 1200   w: 400   h: 300
```

Untick **Show Title** on all four. Find them in the Layout pane's item
hierarchy on the left if you lose one.

If the board says *"Add worksheets named …"* it is naming the ones whose
spelling does not match.

### 3.7 Phone layout

Device Preview, add a **Phone** layout. Clear what Tableau generates, then add
the extension zone and all four feed sheets.

Phone extension zone, Floating:

```
x: 0    y: 0    w: 375    h: 2400
```

The page reflows below 900px and again below 560px. The ten year chart stays as
ten bars and gets shorter rather than scrolling sideways, which is the right
trade for a glance on a phone.

---

## Part 4. Publish, about 5 minutes

Server, Publish Workbook. Project **Attendance/Capacity**. Name
**Christmas Attendance YoY**.

Data Sources, Edit: **Embedded password**. Schedule the extract refresh
nightly.

Untick **Show sheets as tabs**.

---

## Part 5. Verify, about 5 minutes

Open the published dashboard in a browser.

**5.1** Headline should read **Christmas 2025** with **50,495**, and against
2024, **Up 8.4%**. 2026 has no attendance yet, so the board correctly shows the
last completed season.

**5.2** The ten year chart should show 9 bars, 2017 to 2025, with 2025 dark and
the rest light. Values left to right: 39,201 / 19,059 / 47,998 / 15,550 /
27,670 / 29,341 / 47,423 / 46,568 / 50,495. The 2024 bar carries a **New
basis** label under it.

**5.3** The basis band should show the last 4 years with As counted against
Same basis, and 2024 and 2025 should differ, 46,568 against 47,090 and 50,495
against 50,773.

**5.4** Volunteers should show 4 bars, 2022 to 2025: 785 / 1,325 / 1,123 /
1,282. It must not show zeros for 2017 to 2021. If it does, `VolunteersTracked`
is summed rather than MAX.

**5.5** Online should show 5 bars, 2021 to 2025: 8,499 / 15,084 / 12,232 /
6,399 / 5,267.

**5.6** Night split should show 9 rows. 2018 and 2020 are a single full-width
bar, which is correct, those years had one night.

**5.7** Service by service should show two columns, Tuesday December 23 and
Wednesday December 24, for the 2025 season.

**5.8** Open it in the Tableau mobile app.

---

## After Christmas

Once the 2026 services have run and the extract has refreshed, this board picks
up 2026 by itself. Nothing needs editing. The headline moves to Christmas 2026,
a tenth bar appears, and the campus table switches to 2026 against 2025.

Two things will look dramatic and both are structural rather than real:

Elementary runs at every campus for the first time, so the kids figure rises
sharply. `ElementaryAllCampuses` is set from 2026 and the basis band says so.

Volunteers will rise with it, since more elementary rooms means more people
serving.
