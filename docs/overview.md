# Prism overview

## What Prism is

Prism is a metrics and analytics engine for team-based software delivery metrics, with a presentation layer that
works for any metric: Say/Do, velocity and velocity variance, scope churn, cycle time, work in progress, DORA metrics,
and others.

The core idea: **adding a new metric should not require new screens or new API endpoints.** The data lives in a STAR
schema. An administrator describes that schema to Prism once, then defines each metric as a short calculation. From
then on, the same screens and the same API show the metric with full drill-down across every dimension it has.

That forces Prism to be generic. Neither the user interface nor the server knows about "sprints" or "teams" in code.
Both read what to query, and how to group it, from metadata.

## Key ideas

| Idea | Meaning | Example |
|---|---|---|
| **Metric** | A value calculated from fact data. | Say/Do = completed ÷ committed |
| **Fact** | The table a group of metrics is calculated from, plus the dimensions it joins to. Metrics on the same fact can be sliced the same ways. | One row per team per sprint |
| **Focus area** | A dimension you can slice by. | Time, Team hierarchy |
| **Focus level** | One level of a focus area; charts group by it. | Year → Quarter → Month → Sprint |
| **Filter** | A "level = value" condition. Filters combine. | Director = Sarah Williams |
| **Drill-down** | A click on a bar adds it as a filter **and** moves to the next level. | Click "Q4 2025" to see its months |
| **Dashboard** | A saved layout of one, two or four charts that share one set of filters. | |
| **Enterprise** | A client organization (tenant). | |

### How drill-down feels

Drill-down is a multi-dimensional filter. Each click narrows the data and goes one level deeper, so a user can go
from the whole company to one manager's teams in a few clicks. Switching focus area (from the team hierarchy to time,
say) keeps the filters already chosen: "Jennifer Kim's teams, by quarter" is two clicks away.

A click on any chart filters and drills **every** chart on the dashboard, so the whole view changes at once.

![Jennifer Kim's teams by quarter](../images/dashboard-quarters.png)

## The pages

- **Analyze** shows one of your dashboards, with its focus area, focus level and filters in the sidebar.
- **Explore** is the unsaved counterpart: pick a data source, add up to four charts, change each chart's metric and
  type on the chart, and save the result as a dashboard if it's worth keeping.
- **Dashboards** lists your dashboards and the ones shared with you.
- **Snapshots** are read-only copies of what Analyze or Explore showed at a moment, never re-queried. Anyone who has
  a snapshot can share it within the enterprise and comment on it, on the whole snapshot or on one chart.
- **Admin** holds data sources, facts, dimensions and metrics; the Organization screens (people, org units, teams and
  both hierarchies); security (users and roles); and system settings.

## Chart types

Each metric lists the chart types it may be shown as, and its default.

| Type | Shows | Good for |
|---|---|---|
| **Bar** | One metric | Comparing teams, managers or periods |
| **Line** | Up to four metrics that share a unit | Trends, and how related percentages move together |
| **Correlation** | Two metrics: the **Control** metric sorted, the **Test** metric plotted against it on its own axis. Reverse Metrics swaps them. | "Do the teams with the most scope churn have the lowest Say/Do?" |
| **Pie** | One Sum metric | How a total splits across teams or periods |

Points and slices drill down just like bars, and snapshots keep each chart's type.

## Architecture

```mermaid
flowchart LR
    UI["Browser<br/>React UI"] -- "JSON over HTTPS" --> API["Prism server<br/>Spring Boot"]
    API --> META[("Prism database<br/>metadata, users,<br/>organization")]
    API -- "read-only" --> DATA[("Customer's STAR schema<br/>facts and dimensions")]
    SVC["Integration service<br/>(e.g. Jira), in the<br/>customer's network"] --> DATA
    API <-->|"settings, runs"| SVC
```

| Part | Technology |
|---|---|
| User interface | React and TypeScript, Vite, Bootstrap, Chart.js |
| Server | Spring Boot, Java 21 |
| Database | PostgreSQL |

The user interface and the server ship together as one application. Integration services are separate, so a customer
deploys only the ones it needs.

**Two kinds of data.** Prism's own database holds **metadata** (data sources, facts, dimensions, focus levels,
metrics, dashboards), users and roles, and the **organization**: people, org units and teams, with both hierarchies
and their history. **A customer's fact data never lives there.** It stays in the customer's STAR schema, which Prism
reads through a read-only connection. (The demo data is the one exception: it sits in its own schema, and Prism reads
it the same way, through the read-only login.)

## How a chart gets its data

1. The browser sends only identifiers and values: which metric, which focus level, and the filters.
2. The server builds the whole query from metadata: the calculation from the metric's type, and the tables, joins,
   grouping and filters from the STAR schema's description. Filter values are always bound as parameters.
3. The query runs on a **read-only login** that can read only the registered STAR tables, with a time limit. Every
   query is audited.
4. The rows come back as labels and values, and the chart draws them.

Because the browser never sends SQL and the server writes every part of the query itself, a request can't change
what the query does.

## Security, in brief

- Server-side sessions, CSRF protection, an enforced Content-Security-Policy and other security headers.
- **Roles** grant each feature a level of access (none, read, edit, add, delete), checked on every request.
- **Tenant isolation:** the enterprise always comes from the session, never from the request.
- Temporary passwords are random, unique, shown once, and must be changed at first sign-in.
- Logins, user changes and metric queries are audited.

![A role's access levels per feature](../images/roles.png)

## Where to go next

- [Data model](data-model.md): STAR schemas and the rules that keep numbers right
- [Metric guide](metric-guide.md): how metrics are defined
- [Jira integration](jira-integration.md)
- [Design principles](design-principles.md)
- [Roadmap](roadmap.md)
