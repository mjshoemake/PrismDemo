# Roadmap

*Where Prism stands. No dates: this is the order of work, not a schedule.*

## Done

- **Metrics engine:** metrics defined in metadata (Percentage, Ratio, Average, Sum, with row conditions); the server
  writes every query, including its joins, from the STAR schema's description.
- **Data source administration:** data sources, facts, dimensions, focus areas and levels, and a metric editor with
  live checking, a preview and an example library, all in the UI.
- **Analyze and dashboards:** saved dashboards of one, two or four charts with dashboard-wide drill-down; each
  user's last position is kept between sign-ins.
- **Chart types:** bar, line, Correlation (with Reverse Metrics) and pie.
- **Explore:** unsaved charts on any data source, with "Save as dashboard".
- **Snapshots** with sharing and comment threads, and **shared dashboards**.
- **Organization:** people, org units and teams, with a reporting and an organizational hierarchy, both with history.
- **Security:** enterprises (tenants), roles with per-feature access levels, server-side sessions, CSRF protection,
  session timeout, security headers, read-only and time-limited metric queries, an audit log.

## In progress

- **Jira integration** ([details](jira-integration.md)): the 14 metric calculations are built and verified against a
  simulated Jira team; next are the screens for setting up a Jira data source, then the service that runs at the
  customer.
- **Prism Advisor:** an AI assistant (an MCP server) that helps choose metrics, draft them, and review a STAR schema
  before it's connected to Prism. A first version exists.

## Next

- Dashboard tabs.
- A setup assistant for describing a new database to Prism.
- Prism staff joining a customer's enterprise to help, which its administrators can remove or block.
- The home page (Analyze, Explore or Dashboards) as a user preference.

## Later

- More integrations, starting with Active Directory to keep the people hierarchy up to date.
- Maintenance windows: record each window's outcome and cause in Prism, for window-level success rates.
- A community library of metrics and lessons, shared on a give-to-get basis, never sharing anyone's data.
- "What drives this?": rank which team behaviors move with an outcome, within teams and over time.
- A Percentile metric type (medians and p90s calculated correctly at every level).
- A monitoring and alerting round: uptime and service-health dashboards for Prism and its services.
