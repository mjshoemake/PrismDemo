# Jira integration

*Status: in progress. The calculations are built and verified; the screens for setting up an integration are being
designed.*

## How it works

![How the Jira integration works](../images/jira-integration.svg)

- **A small service runs inside the customer's network.** It reads Jira (Cloud, or on-prem later) through Jira's
  REST API, using a dedicated Jira account whose token never leaves the customer.
- **It writes STAR tables into the customer's own database:** a team dimension, a sprint dimension, and one fact row
  per team per completed sprint. It creates the tables itself and only ever adds to their structure.
- **Prism never writes to that database.** It sends the service its settings and run requests, receives a report of
  each run, and reads the finished tables through a read-only login, exactly as it reads any other data source.
- **Prism keeps the organization.** People, org units, teams and both hierarchies are maintained in Prism; the
  service copies them into the team dimension, with history, so drill-down follows the organization as it changes.
- **One Jira integration is a data source in Prism.** An enterprise can have several, for example to cover every team
  across more than one Jira instance. Each has a name, which keeps its generated metrics apart from the others'.

## Teams, boards and sprints

- A board isn't necessarily a team. Each team has exactly **one primary Jira board**, mapped by an administrator.
  Boards that aren't mapped are ignored.
- **Only completed sprints** reach Prism. Active sprints are numbered when they start but loaded only once they close.
- Sprint dates come from the **start date** (the start is intentional; end dates drift). Sprint names are generated
  from a convention the administrator picks, such as "Sprint 7 2026" or "Sprint 132", so sprints line up across teams.
- **The first load is each team's most recent completed sprint** only, with no historical backfill: organizations
  and reporting lines shift over months and years, and older data would show inconsistencies.

## The metrics

Fourteen metrics, all calculated per team per sprint and re-aggregated correctly at every drill-down level. An
administrator ticks which ones to make available; the data behind all of them is always loaded.

| Metric | Type | Calculation |
|---|---|---|
| **Say/Do** | Percentage | committed items completed ÷ items committed |
| Say/Do (points) | Percentage | committed points completed ÷ points committed |
| **Scope Churn** | Percentage | (items added + items removed during the sprint) ÷ the larger of items committed and items completed |
| Scope Churn (points) | Percentage | the same, in points |
| **Velocity** | Average | points completed per team-sprint |
| Current Avg Velocity | Ratio | points completed in this sprint and the previous two ÷ the number of those sprints |
| Previous Avg Velocity | Ratio | the average of the previous three sprints, this one excluded |
| **Velocity Variance** | Percentage | how far this sprint's points landed from the previous average, as a share of that average |
| **Average Cycle Time** | Ratio | days from first In Progress to final Done ÷ items completed |
| **Story WIP per Developer** | Ratio | story-level items in progress at each day's end, summed ÷ developer-days |
| Sub-task WIP per Member | Ratio | sub-tasks in progress at each day's end, summed ÷ team-member-days |
| Story WIP per Team | Ratio | story-level items in progress at each day's end, summed ÷ sprint days |
| **Estimate Changed** | Percentage | items whose estimate changed during the sprint ÷ all items in the sprint |
| **% Estimated** | Percentage | items with an estimate ÷ all items in the sprint |

"Items" means story-level work: stories, bugs, tasks and the customer's own story-level types, not sub-tasks or
epics. Epics and features will get their own fact later.

## The definitions behind them

**Committed and done, with no grace window.** Committed means in the sprint when it starts; done means in a
Done-category status when it ends. Items dragged in a few seconds after the start count as added. Say/Do isn't
punitive: it's information to learn from, and needing a grace window is itself a sign of something to improve.

**Say/Do and Scope Churn count items, not points.** An item without an estimate would otherwise not count at all.
The point-based versions are kept as separate metrics for customers who want them.

**Carry-over isn't a removal.** Moving unfinished work to the next sprint when a sprint closes doesn't count as scope
removed.

**WIP asks one question:** do people drive work to Done before starting more? Ideally that's one item per developer
in progress. Each issue type has one configured In Progress status; items in other statuses, such as In Review or
In Test, aren't WIP (they still count toward cycle time). WIP is a daily stock, so it's recorded as end-of-day
readings summed over the sprint and divided by people × days, which rolls up correctly: a team of four developers at
1.5 per developer and a team of two at 1.0 give their manager a people-weighted 1.33, not 1.25.

**Velocity variance needs a past.** It compares the latest sprint with the team's previous average. A team's first
sprint has no previous average, so it has no variance at all, rather than a misleading 0 %. The averaging window is
fixed once data exists, because changing it would mix rows with different meanings.

**Cycle time** runs from an item's first move into any In Progress-category status to its last move into a Done
status, in calendar days, so a reopened item counts once.

## How it was verified

A simulator drives a real Jira Cloud site: two simulated teams run scripted sprints over several weeks (commitments,
mid-sprint additions and removals, re-estimates, work moving through statuses). For every sprint it also computes the
**expected** value of every metric independently. In the first live run, the integration's prototype loaded the first
completed sprint and **all 14 metrics matched** the expected values.
