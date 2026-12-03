# Prism

**Team delivery analytics: delivery metrics your teams can trust, calculated correctly, in your own data.**

Prism gives engineering and agile leaders drill-down, slice-and-dice views of team-based software delivery metrics
such as Say/Do, velocity and velocity variance, scope churn, cycle time, work in progress, estimate quality, and DORA
metrics. You can view any metric from the whole organization down to a single team, and from years down to a single
sprint.

This repository is a public window into Prism. It holds documentation and a demo deck only. **Prism's source code is
private.**

![A Prism dashboard showing one manager's teams: a line chart, a Correlation chart, a pie chart and a bar chart](images/dashboard-teams.png)

## What makes Prism different

- **Metrics are configuration, not code.** Prism reads metrics from metadata. Adding a metric to any
  Prism-compatible STAR schema needs no new screens and no new API endpoints. An administrator defines it in the
  metric editor, with live checking and a preview.
- **Calculated correctly at every level.** Ratios are always the sum of the numerators over the sum of the
  denominators, re-aggregated from the raw rows at every drill-down level, never an average of stored percentages.
  Missing data stays missing; it never becomes a zero.
- **Your data stays in your database.** Prism reads your STAR schema through a read-only connection. Integrations
  such as Jira run as a small service inside your own network.
- **Built for team conversations, not surveillance.** Metrics are team-level. Snapshots with comment threads, shared
  dashboards and Correlation charts are designed for retrospectives and quarterly reviews.

## What it does today

| Area | What you can do |
|---|---|
| **Analyze** | Open a saved dashboard of one, two or four charts. A click on any bar, point or slice filters every chart and drills one level deeper. Switch focus areas (for example from the team hierarchy to time) and keep your filters. |
| **Chart types** | Bar; line (up to four metrics that share a unit); **Correlation** (a Control metric sorted, with a Test metric plotted against it, reversible); pie (how a total splits). |
| **Explore** | Build up to four charts from any data source without saving anything, then save the result as a dashboard if it's worth keeping. |
| **Snapshots** | Keep a read-only copy of the charts exactly as they are now, share it with colleagues, and discuss each chart in its own comment thread. |
| **Sharing** | Share dashboards read-only with colleagues; they see the owner's changes but can't edit. |
| **Metric editor** | Define metrics as Percentage, Ratio, Average or Sum, with an optional row condition, a live preview, and an example library to start from. |
| **Data sources** | Register a STAR schema's fact and dimension tables, focus areas and focus levels, all from the UI. |
| **Organization** | Keep people, org units and teams, with a reporting hierarchy and an organizational hierarchy, each with full history ("as of any day"). |
| **Security** | Multiple enterprises (tenants), roles with per-feature access levels, server-side sessions, an audit log. |

| Explore | A snapshot with comments |
|---|---|
| ![Explore with four charts](images/explore.png) | ![A shared snapshot with a comment thread](images/snapshot.png) |

See the [demo deck (PDF)](Prism_Demo.pdf) for a guided walk-through.

## Coming next: Jira integration

A Jira integration is in progress. A service inside the customer's network reads Jira, computes 14 sprint-level
metrics and writes them to the customer's own database, where Prism reads them. In the first live run against a
simulated Jira team running real sprints, all 14 metrics matched their expected values.
Details: [docs/jira-integration.md](docs/jira-integration.md).

## Documentation

| Document | What it covers |
|---|---|
| [Overview](docs/overview.md) | What Prism is, its key ideas, and how the pieces fit together |
| [Data model](docs/data-model.md) | STAR schemas, facts, dimensions, focus areas and levels, and the rules that keep numbers right |
| [Metric guide](docs/metric-guide.md) | How metrics are defined, with worked examples (the same guide administrators see in Prism) |
| [Jira integration](docs/jira-integration.md) | How the integration works and how each Jira metric is calculated |
| [Design principles](docs/design-principles.md) | The stances behind Prism's design |
| [Roadmap](docs/roadmap.md) | What's done, what's in progress, and what's next |

## Built with

React and TypeScript (Vite, Bootstrap, Chart.js) · Spring Boot (Java 21) · PostgreSQL.

## About

Prism is designed and built by Mike Shoemake ([@mjshoemake](https://github.com/mjshoemake)), a software engineering
leader and agile coach who writes about agile metrics on Medium. For a live demo or questions, contact him through
GitHub.

© Mike Shoemake. All rights reserved. This repository is for information only.
