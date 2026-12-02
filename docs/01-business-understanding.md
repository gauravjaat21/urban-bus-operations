# Phase 1 — Business understanding

Status: complete as a scope document. No data has been profiled.

## Problem

A bus timetable is supply: trips, routes, and times the agency promised. Ticket validations or boardings are demand: when people actually travelled, and on which route.

If many people board while the next trip is far away, frequency is too low. If trips run often and almost nobody boards, frequency is too high. The first wastes passenger time. The second wastes driver hours, fuel, and vehicles.

This project describes and ranks that gap. A planner still applies labour rules, fleet size, and road constraints. The recommendation is where to review frequency first, not a replacement timetable.

The label “August 2026” is the project label. It is not the month of operations. The service period will be the period inside the downloaded public file.

## Stakeholders

| Stakeholder | Decision this analysis can support |
| --- | --- |
| Scheduling / planning | Where weekday frequency looks too high or too low |
| Operations control | Which hours and routes concentrate demand |
| Finance | Which routes and hours produce fare activity, if a fare field exists |
| Passengers | They feel the result. They are not the dashboard user |

## Objectives

1. Measure demand by hour, day type, route, and stop from observed boardings or validations.
2. Measure scheduled supply from GTFS: trips and headways by route and time of day.
3. Compare demand with supply and flag routes that look over-served or under-served.
4. Leave one analysis-ready table, the quality checks behind it, and a dashboard a planner can filter.

## Questions

1. How is demand spread across hour, weekday versus weekend, route, and stop?
2. With the peak window below, what share of boardings falls inside it?
3. Which routes and stops account for most of the demand?
4. Where is scheduled frequency high while demand is low, and the reverse?
5. What fraction of raw rows needed a meaningful fix, under the definition below?

## Definitions locked before analysis

### Weekday peak

- Morning: 07:00–09:59
- Evening: 16:00–18:59
- The same clock times on Saturday and Sunday are not peak

Headway is the gap between consecutive scheduled trips on the same route and direction, computed from GTFS, not assumed.

Sensitivity check, reported separately: evening peak extended to 19:59. If a share near 50% appears only in the wider window, that is the finding.

“Nearly 50%” means the calculated share is within 5 percentage points of 50%. Otherwise the resume and the report use the calculated share.

Demand counts boardings or validations. Adding alightings would count the same trip twice.

### Preprocessing

A row requires preprocessing if any of these is true:

- A key field is missing: event time, route, or stop where that field is supposed to exist
- The business key is duplicated
- The timestamp cannot be parsed, or it falls outside the stated service dates
- After trim and consistent casing, the route or stop still does not match the reference exactly
- A numeric KPI field is stored so that a naive parse changes the value

Trim and clean text-to-integer casts are a separate cosmetic fix rate. They are not part of the strict rate. The strict rate is the only figure that can be compared with the claim “over 90% of raw data required preprocessing.” If the strict rate is not over 90%, the report and the resume say the calculated rate.

## KPIs

| KPI | Formula | Decision |
| --- | --- | --- |
| Peak-hour demand share | Boardings inside the locked weekday peak ÷ all boardings | Whether resources concentrate in those hours |
| Boardings per scheduled trip | Boardings on a route in a time band ÷ GTFS trips in that band | High: possible under-supply. Low: possible over-supply |
| Top-10 route concentration | Boardings on the 10 busiest routes ÷ all boardings | Whether a few routes need disproportionate attention |
| Direction imbalance | Larger direction’s boardings ÷ both directions | Whether one direction needs more trips |
| Data usability rate | Rows kept in the analysis table ÷ rows read | Whether the conclusion rests on most of the file |

## Data the later phases need

Ticketing or boarding data answers what passengers did. One row should be a validation or a stop boarding, with a time and a route. Stop and fare are useful when the file has them. Any card id must already be anonymised by the publisher.

GTFS answers what was scheduled (`agency`, `routes`, `trips`, `stop_times`, `stops`, `calendar`). GTFS does not record how many people boarded.

Candidate public sources, not yet downloaded:

- SUNT, Salvador, Brazil, March 2024–March 2025, dataset licence CC BY 4.0, DOI [10.17632/85fdtx3kr5.1](https://doi.org/10.17632/85fdtx3kr5.1). About 35 million automatic fare collection records per month, plus GTFS. Preferred, limited to a short slice. Fare records in that release identify route, time, vehicle, direction, and fare. They do not name the stop. Stop-level files in the same release are estimated by the dataset authors and will be described that way.
- MBTA bus ridership by trip, season, route, and stop (averages through Fall 2025), GTFS-compatible. Fallback if a SUNT slice is not practical. Those rows are not ticket sales.
- UrbanBus transaction file (unnamed Asian city, 2017–18). Not preferred: no official GTFS, city cannot be named, and the volume is far beyond a single-machine project unless heavily subset.

No public Indian city pair of ticket transactions and GTFS was selected. None will be simulated.

## Deliverables still ahead

- Data dictionary and this quality definition (this document is the quality definition)
- Notebook that cleans, joins, and explores only downloaded files
- Analysis-ready table and a quality report with calculated percentages
- SQL on that table: aggregation, joins, `CASE`, CTEs, window functions
- Power BI dashboard tied to the KPIs above
- Final report whose figures match the notebook

## Out of scope

- Invented percentages or a city that is not in the file
- Claiming that data cleaning improved operations
- Wait time, crowding, or punctuality without arrival or load fields
- Publishing an “optimal” schedule

## Interview check

Answers worth being able to give from this document alone:

- The decision that should change is where planners review frequency, not the timetable itself.
- Peak hours were fixed first so the share cannot be tuned to 50%.
- Boardings per scheduled trip compares demand with supply. Total passengers on one route does not say whether the trips already run often enough.
- GTFS is the promise. Tickets are the behaviour. Either file alone cannot show a mismatch.
- A 96% cosmetic fix rate and an 18% strict rate means the resume may say 18%, with the definition. It may not say 96% or 90%.
