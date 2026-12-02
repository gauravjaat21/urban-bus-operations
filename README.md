# Optimizing Urban Bus Operations

Data analytics project. Project label: August 2026.

**Status: Phase 1 complete (business understanding). No dataset has been downloaded. No statistics have been calculated.**

This repository will analyse the gap between scheduled urban bus supply (GTFS) and observed passenger demand (ticket validations or stop-level boardings). Later phases will clean a real public extract, measure demand by time and route, compare it with scheduled trips, and publish SQL and a Power BI dashboard. Numbers will be copied from the analysis, not written in advance.

## Business question

Where does weekday passenger demand and the published timetable diverge enough that a scheduler should review frequency?

The output is a ranked list of route and time-band mismatches. It is not a new official timetable. Labour rules, fleet size, and road constraints stay with the agency.

## Locked definitions

These were fixed before any chart, so the result cannot be fitted afterward.

**Weekday peak**

- Morning: 07:00–09:59
- Evening: 16:00–18:59
- Clock times on Saturday and Sunday are not peak

A wider window (evening through 19:59) is a sensitivity check only. “Nearly 50%” means within 5 percentage points of 50%. Any other share is reported as calculated.

**A row needs preprocessing** only when a key field is missing, the business key is duplicated, the timestamp is unusable, the route or stop still fails an exact match after trim and case-folding, or a KPI field would change value if parsed naively. Cosmetic fixes (trim, a clean text integer) are counted separately and cannot support a “90% needed cleaning” claim.

## KPIs

| KPI | Formula | Who acts |
| --- | --- | --- |
| Peak-hour demand share | Weekday boardings inside the locked peak ÷ all boardings | Scheduling |
| Boardings per scheduled trip | Boardings in a route and time band ÷ GTFS trips in that band | Scheduling |
| Top-10 route concentration | Boardings on the 10 busiest routes ÷ all boardings | Planning |
| Direction imbalance | Larger direction ÷ both directions, by route and period | Scheduling |
| Data usability rate | Rows kept ÷ rows read | Analyst, before any KPI is trusted |

Demand is boardings or ticket validations, never boardings plus alightings.

## Planned sources

Nothing below has been measured in this project yet.

| Source | Why it is a candidate | Constraint |
| --- | --- | --- |
| [SUNT, Salvador](https://doi.org/10.17632/85fdtx3kr5.1) (Mar 2024–Mar 2025, CC BY 4.0) | Card validations plus GTFS for one city | About 35 million validations a month. Analysis will use a short dated slice. Validations do not carry a stop name |
| [MBTA bus ridership](https://open-data-massgis.hub.arcgis.com/datasets/8daf4a33925a4df59183f860826d29ee) | Official stop-level averages with GTFS-compatible ids | Averages, not ticket transactions. Use only if SUNT is not practical, and change the wording accordingly |
| [UrbanBus](https://github.com/ableyyyx/UrbanBus) | Transaction-level records and stop names | Unnamed city, 2017–18, no official GTFS, very large |

The project title month is not the service month. The report will name the service dates from the file that is actually used.

## Phases

| Phase | State |
| --- | --- |
| 1. Business understanding | Done. See [docs/01-business-understanding.md](docs/01-business-understanding.md) |
| 2. Data collection | Not started |
| 3. Cleaning and integration | Not started |
| 4. Exploratory analysis | Not started |
| 5. Business insights | Not started |
| 6. SQL | Not started |
| 7. Power BI | Not started |
| 8. Final report | Not started |

## Tools

Python (pandas, NumPy, matplotlib, seaborn), Jupyter, MySQL, and Power BI. Excel only as a pivot check of a KPI already computed in the notebook.

## What this project will not claim

- A percentage that was not calculated from the downloaded file
- That cleaning itself improved bus operations
- Wait time, crowding, or on-time performance, unless the chosen files contain those fields
- An optimal new schedule
