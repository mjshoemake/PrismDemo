# Design principles

The stances behind Prism's design, and why.

## Metrics are configuration

A new metric should never need a new screen, a new endpoint or a new release. Everything specific to a metric (its
calculation, title, unit and scale) lives in metadata, and the screens and the server are generic. The same applies
to data: any STAR schema that follows Prism's few rules can be connected and described from the UI.

## Correct at every level

Delivery metrics are only useful if people trust them, and the most common way to get them wrong is to average
averages. Prism stores numerators and denominators separately and recalculates every ratio from the raw rows at every
drill-down level, so a director's Say/Do is the director's teams' work, not the average of their percentages. Missing
data is never turned into a zero. See the [data model](data-model.md).

## Team metrics, not individual surveillance

Prism measures teams. Its features are built for teams improving together: snapshots with comment threads for
retrospectives, Correlation charts that ask "what moves with what?", shared dashboards for quarterly reviews. Say/Do,
for example, isn't punitive: it's information to learn from.

## Measure what customers experienced

A deployment the pipeline calls successful but that needed a database restore, or failed testing afterwards, is a
failed deployment. And a maintenance window that deploys 50 applications and has to back out because of one has
failed as far as customers are concerned: per-application counting would call three such windows 98 % successful
(3 failures out of 150), while customers saw 0 % (3 out of 3 windows failed).

Prism's deployment metrics are designed to count outcomes from the customer's point of view, and to hold each team
accountable for its own part. A team
whose change was independently deployable or backward compatible stays successful when another team rolls back; a
team forced to roll back because of a dependency it didn't decouple counts the rollback, with the cause recorded so
the retrospective knows what to fix.

## Recovery has two clocks

Mean time to **bypass** is recovery from the customer's point of view: a restart or a quick change that gets them
working again. Mean time to **resolve** means a real, long-term fix is in place. They answer different questions, so
Prism keeps them as different metrics.

## Prism is the summary store

A fact row summarizes an intersection, such as one team in one sprint. Prism doesn't import incident-level or
ticket-level detail; customers keep that in the systems they already use, and Prism keeps what's needed to see
patterns.

## Your data stays yours

Fact data lives in the customer's own database. Prism reads it through a read-only login that can't touch anything
else, and integrations run inside the customer's network. Prism and a customer's STAR schema never depend on each
other.

## History, not deletes

People, org units, teams and integrations are never deleted, only ended from a date. Hierarchy changes take effect
from a date, so past sprints stay where they were and any screen can show the organization as of any day. Where
something genuinely is deleted, it goes completely, "as if you never created it", and the confirmation names
everything that goes with it first.

## Things run themselves

Prism, and the services it runs at customers, should handle as much as possible automatically, with minimal human
supervision and no downtime. Integrations reconcile on every run instead of relying on every change being delivered.

## Separate parts stay separate

Components with different purposes are deployed separately (for example, the Jira integration service is its own
small product), so a customer runs only what it needs and Prism doesn't drift into a monolith.

## Build what's needed, when it's needed

Configurability nobody has asked for isn't built. Each new capability gets its own permission rather than riding on an
unrelated one.
