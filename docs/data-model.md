# Data model

Prism works on any data that's shaped as a **STAR schema**: fact tables surrounded by dimension tables. You describe
the schema to Prism once; after that every metric only supplies its calculation, and Prism writes the rest of the
query itself.

## The parts

| Part | What it describes |
|---|---|
| **Data source** | Where a STAR schema lives and how Prism connects to it (read-only). |
| **Fact** | A fact table: one row per thing that happened or was measured, such as one row per team per sprint. |
| **Dimension** | A dimension table that facts join to, such as teams or sprints. One dimension can serve many facts. |
| **Fact–dimension link** | Which dimensions a fact joins to, and on which columns. Prism builds the joins from these. |
| **Focus area** | A dimension as users see it, such as *Time* or *Team hierarchy*. |
| **Focus level** | One column of a dimension that charts can group by, in drill-down order: *Year → Quarter → Month → Sprint*. Each level has a column to sort and group by and a column to show, so "Sprint 26" sorts by its start date. |
| **Metric** | A calculation on one fact, with its display settings. |

Table and column names are entirely up to you: the metadata tells Prism how to use them. New measure columns in a fact
table show up in the metric editor by themselves.

## Metric types

Every metric has a type, which tells Prism how to calculate it. The administrator names the columns (simple column
expressions such as `f.added + f.removed`) and, optionally, a **row condition** applied to every part of the
calculation, so the numerator and denominator always cover the same rows.

| Type | Administrator provides | Prism calculates | Example |
|---|---|---|---|
| **Percentage** | numerator, denominator | sum of numerators ÷ sum of denominators × 100 | Say/Do, scope churn |
| **Ratio** | numerator, denominator | sum of numerators ÷ sum of denominators | WIP per developer, cycle time in days |
| **Average** | value | average per fact row; empty values are ignored, not counted as zero | velocity per team-sprint |
| **Sum** | value | total | points completed; a count is a Sum of `1` with a condition |

A zero denominator gives an empty value (no bar), not an error. The [metric guide](metric-guide.md) covers each field
and has worked examples.

## Rules that keep the numbers right

### Store numerators and denominators, never percentages

A fact row stores a ratio's numerator and denominator as **separate columns**. The percentage is always calculated
from the **sums** of both over the rows being grouped.

Averaging stored percentages gives an average of averages, which is wrong as soon as the rows differ in size. Two
teams in the same month:

| Team | Completed | Committed | Team's Say/Do |
|---|---|---|---|
| A | 9 | 10 | 90 % |
| B | 10 | 40 | 25 % |
| **Both** | **19** | **50** | **38 %** (ratio of sums, correct) vs **57.5 %** (average of 90 % and 25 %, wrong) |

Every drill-down level re-aggregates the same fact rows (team → manager → director → company, sprint → month →
year), and only the ratio of sums gives the right answer at every one of them.

### One row per combination of the lowest levels

A fact's grain is the combination of the lowest level of each of its dimensions: one row per team per sprint, for
example. There are never duplicates.

### Gaps mean "no data", never zero

A team that first appears in sprint 6 has no rows for sprints 1 to 5. Prism never fills missing combinations with
zeros: no bar, no contribution to sums or ratios, skipped by averages. A real zero (the team existed and delivered
nothing) is a stored row of zeros.

## Hierarchies

Organizations rarely have one tidy tree. Prism keeps two for every team:

- **Reporting:** who the team reports to, up through managers and directors.
- **Organizational:** where the team sits in the organization, for example value stream → group → department.

The two don't have to match, and every team sits in both. Each keeps **full history**: when a team moves, the move
takes effect from a date, earlier sprints stay with the team's old place, and any screen can show the hierarchy as of
any day. Nothing is deleted; people, org units and teams are ended with an "inactive from" date.

![The reporting tree](../images/reporting-tree.png)

Each team also keeps its developer and tester counts over time, which metrics such as WIP per developer use.

![A team's page: its counts and where it sits in both hierarchies](../images/team.png)

Hierarchy levels are positions in a tree, not job titles: a director in one reporting line can sit at the same level
as a vice president in another, so levels are named per focus area rather than from a fixed list of titles.

## Where the data lives

- **Prism's database:** metadata, dashboards, users and roles, and the organization (people, org units, teams and both
  hierarchies), because Prism controls their structure.
- **The customer's STAR schema:** all fact data, and the dimension tables built from it. Prism and the STAR schema
  never depend on each other: no foreign keys, views or triggers across them, and Prism's own database changes never
  touch STAR tables.
- An integration service (such as [Jira's](jira-integration.md)) writes the dimension rows it needs, including both
  hierarchies from Prism's organization data, into the customer's STAR schema alongside the facts.
