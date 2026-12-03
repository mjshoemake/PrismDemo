# Metric guide

> This is the guide Prism shows administrators inside the app, published here as it is. The examples use Prism's demo
> data.

This guide is for administrators who add and edit metrics. It explains what a Prism metric is, every field on the
metric page, how to write expressions, how to read the preview, and which mistakes to avoid. Worked examples
follow, then the **example library**: real metrics you can start from on the Add metric page.

You don't have to read it all. If you're adding your first metric, read **How a metric works** and **Your first
metric, step by step**. After that, use **Fields** and **Writing expressions** as a reference.

## How a metric works

A metric belongs to one **fact**: a table with one row per thing that happened or was measured, such as one row
per team per sprint, one row per deployment or one row per branch. That is the fact's **grain**. Every metric of a
fact is calculated from the same rows.

You don't write the query. You tell Prism:

- which **type** of calculation it is (Percentage, Ratio, Average or Sum);
- which **columns** to add up (the numerator and denominator, or one value);
- optionally, which **rows** to include (the row condition);
- how to **show** the result (title, unit, decimals, y-axis).

Prism writes the SQL. For each bar on a chart (a year, a team, a sprint…) it takes the fact rows that belong to the
bar and calculates from them **again, from the raw rows**. That is why a metric gives the right answer at every
drill-down level: a director's number is never an average of the managers' numbers.

The bars come from **focus levels** (Year, Quarter, Team, Manager…), which you set up on the fact's dimensions.
A metric doesn't choose them: the same metric can be viewed by any focus level of its fact's dimensions.

### Aliases

Every table has a short **alias**, set on the fact and dimension pages, for example `smf` for a sprint fact or `sd`
for a sprint dimension. Expressions name a column with its table's alias: `smf.story_points_completed`. The column
list on the metric page shows each table with its alias; click a column to insert it.

Most expressions use only the fact's columns. A dimension's columns are useful in a row condition, such as "only
completed sprints" (`sd.is_completed`) or "only one department" (`td.level_2_name = 'Platform'`).

## Your first metric, step by step

1. Open **Metrics → Data Sources**, edit the data source, and click **Configure** on the fact. The fact must have
   at least one dimension with focus levels; the preview needs one.
2. At the bottom of the fact page, in **Metrics**, click **Add metric**.
3. Click **Start from an example** and pick a metric close to what you want. Examples marked **Fits this fact**
   use only columns this fact has. Others show which columns are missing: they still show how to set the metric up.
4. Adjust the **numerator** and **denominator** (or the **value**) to your columns. Watch the **Preview**: it
   recalculates on real data about half a second after each change.
5. Read any **warnings** under the preview. They point at the most common design mistakes.
6. Give the metric a **name** and a **chart title**, and leave the status at **Draft** while you try it out.
7. Click **Add metric**. It's added to the fact's list. Open it again to set the status to **Released** when it's
   right.

## Fields

### Name

How administrators find the metric in lists and dashboard pickers, for example *Say/Do Ratio*. Up to 40
characters, and **unique across Prism** (in any case): two facts can't both have a metric called *Velocity*. If two
facts measure similar things, name them apart: *Velocity (story points)*, *Velocity (stories)*.

### Status

- **Draft**: work in progress, for administrators to try on real data.
- **Released**: ready for everyone.
- **Disabled**: hidden from every picker. Nothing is deleted, and it can be turned on again.

Status is **saved but not applied yet**: until user roles exist, every metric is shown everywhere whatever its
status. Use it now to record your intent. Changes to a Released metric go live as soon as you save.

### Type

How Prism calculates the metric from the rows of each bar:

| Type | You give | Prism calculates | Default y-axis | Typical use |
|---|---|---|---|---|
| **Percentage** | numerator, denominator | SUM(numerator) ÷ SUM(denominator) × 100 | 0–100 | Say/Do ratio, change failure rate |
| **Ratio** | numerator, denominator | SUM(numerator) ÷ SUM(denominator) | fit to data | points per story, items in progress per person |
| **Average** | value | the average of the value over the rows | fit to data | velocity per team-sprint, WIP from daily snapshots |
| **Sum** | value | SUM(value) | fit to data | points added mid-sprint, number of deployments |

There is no Count type: **a count is a Sum of `1`**, usually with a row condition. See **Choosing the type** for
help deciding.

### Numerator and denominator

For **Percentage** and **Ratio**. Each is a column expression; Prism adds up each one over the bar's rows and then
divides. Write only the column expression: `smf.committed_story_points_completed`, not
`SUM(smf.committed_story_points_completed)`. Prism adds the SUM.

When the denominator adds up to zero for a bar, that bar is **empty** (no value), not an error and not zero.

The numerator should normally count **part of what the denominator counts**: completed *of* committed, failed
deployments *of* all deployments. If it can be larger, a percentage can go over 100, and the preview warns you.

### Value

For **Average** and **Sum**: one column expression. An Average skips rows where the value is empty (NULL); it
doesn't count them as zero. A Sum adds nothing for them.

### Row condition

Optional: only rows where this is **true** are used. It applies to **every part** of the calculation, so the
numerator and denominator always cover the same rows. Examples:

- `df.environment = 'production'`: only production deployments.
- `sd.is_completed`: only completed sprints (a dimension column).
- `bf.merged_at IS NOT NULL AND bf.branch_kind = 'feature'`: only merged feature branches.

A condition must be true or false for each row. `smf.total_stories` on its own isn't a condition;
`smf.total_stories > 0` is.

### Chart title

The heading of the metric's charts on dashboards and in Analysis. Up to 60 characters. It can say more than the
name, for example *Velocity (3-sprint average)*.

### Unit

Optional, up to 20 characters, shown with values and on the y-axis: `%`, `points`, `deployments`, `per person`.

### Decimal places

How many decimals values are rounded to, 0 to 6. Two suits most percentages and ratios; counts usually want 0.

### Y-axis

The default scale for the metric's charts. Each dashboard chart can override it.

- **The type's default**: 0–100 for a Percentage, fit to the data for the other types.
- **0–100**: for percentages and scores out of 100.
- **Fit to data**: the axis follows the values.
- **Fixed minimum / maximum**: give a minimum, a maximum or both. The axis runs exactly from the minimum to the
  maximum, in the preview and on every chart that uses the metric's default. A value above the maximum is drawn up to
  the maximum with a striped top; a value below the minimum is a short striped stub. Hovering a bar always shows its
  real value, and the preview warns you when values fall outside the range.

## Writing expressions

Expressions are short calculations on the columns of one fact row. Prism **reads every expression** before it
saves it or runs the preview, and refuses anything not on the list below. That keeps metrics safe: an expression
can't reach other tables or change data.

### What you can use

| You can write | Example |
|---|---|
| A column, with its table's alias | `smf.story_points_completed` |
| Numbers, text in single quotes, TRUE, FALSE, NULL | `1`, `2.5`, `'Done'` |
| Arithmetic | `smf.added + smf.removed`, `smf.hours / 8` |
| Comparisons | `=`, `<>`, `<`, `<=`, `>`, `>=` |
| AND, OR, NOT | `sd.is_completed AND smf.total_stories > 0` |
| Empty checks | `smf.estimate IS NULL`, `IS NOT NULL` |
| A list of values | `smf.status IN ('Done', 'Closed')` |
| A range | `smf.points BETWEEN 1 AND 8` |
| Choices | `CASE WHEN df.caused_failure THEN 1 ELSE 0 END` |
| Conversions | `smf.points::numeric`, `CAST(smf.points AS numeric)` |
| Functions | `COALESCE`, `NULLIF`, `GREATEST`, `LEAST`, `ABS`, `ROUND`, `FLOOR`, `CEIL`, `SIGN` |

### What isn't allowed, and why

- **SUM, AVG, COUNT, MIN, MAX**: the type already adds the SUM or AVG. Write `smf.points`, not `SUM(smf.points)`.
- **Subqueries and other tables**: a metric uses its fact and the fact's dimensions only.
- **Other functions**, such as text or date functions or the server's date (`current_date`).
- **Joining text** with `||`, window functions, `;`, comments, `$` quoting and backslashes.

If you need something that isn't allowed, it usually belongs in the fact table: add a column to the table that loads
it (for example a ready-made `branch_hours` instead of a date calculation).

### Common patterns

| You want | Type | Numerator / value | Denominator | Row condition |
|---|---|---|---|---|
| Share of rows that meet a test | Percentage | `CASE WHEN … THEN 1 ELSE 0 END` | `1` | (optional) |
| Number of rows | Sum | `1` | | what to count |
| Total of a column | Sum | `smf.points` | | |
| Difference of two columns | Sum | `smf.added - smf.removed` | | |
| Share of one column in another | Percentage | `smf.completed` | `smf.committed` | |
| Divide by the larger of two | Percentage | `smf.added + smf.removed` | `GREATEST(smf.committed, smf.completed)` | |
| Treat empty as zero | any | `COALESCE(smf.points, 0)` | | |
| Typical value per row | Average | `smf.story_points_completed` | | |

### Messages under a field

The page checks your expressions as you type and marks problems under the field:

- **unknown column … (did you mean …?)**: a typing mistake, or a column the table doesn't have. Pick it from the
  column list.
- **write columns with their table's alias**: write `smf.points`, not `points`.
- **unknown alias**: use one of the aliases in the column list.
- **isn't an allowed function** / **Prism adds the SUM or AVG itself**: see **What isn't allowed**.
- **the expression doesn't read as one complete expression**: usually a missing operator or value, such as
  `smf.a smf.b` or `smf.a +`.

## The preview

The preview calculates your **unsaved** metric on real data, grouped by the focus level you choose (**By**), and
draws it as a chart. It runs on the data source's read-only connection, so it can't change anything, and it
recalculates about half a second after each change.

- **View SQL** shows the complete query Prism runs, including the tables it joins.
- **Details** (under an error) shows the database's own message.
- At most 100 bars are shown.

### Warnings

Warnings don't stop you saving. They point at the most common mistakes:

| Warning | What to check |
|---|---|
| Some values are over 100% | The numerator should count part of what the denominator counts. |
| Every value is empty | The denominator is zero everywhere, or the row condition matches no rows. |
| Some bars are empty | Those bars have a zero denominator or no value. Often fine (a team with no deployments). |
| The query returned no rows | The fact table is empty, or no fact row joins the focus level's dimension. |
| Looks like a stored percentage or ratio | See **Stored percentages** under Pitfalls. |
| An average of a ratio | Use a Percentage or Ratio of the two counts instead. |
| The numerator and denominator are the same | The result is always 100 % (or 1). |
| Values above the fixed scale's maximum | Raise the y-axis maximum, or check the calculation. |
| Values below the fixed scale's minimum | Lower the y-axis minimum, or check the calculation. |

### Errors when the query runs

| Message | What to do |
|---|---|
| A division by zero inside an expression | Wrap the divisor in `NULLIF(x, 0)`, or use the Percentage or Ratio type, which handles a zero denominator. |
| A value has the wrong type for this operation | A text column used as a number. Check the column's type in the list, or convert with `CAST(… AS numeric)`. |
| The row condition must be true or false | Compare the column: `smf.total_stories > 0`, not `smf.total_stories`. |
| A text value can't be read as a number or date | Compare text columns with text in quotes, numbers with numbers. |
| A column … no longer exists | The table changed. Reload the page to see its current columns. |

## Choosing the type

Ask what question the chart answers:

- **"What share of … ?"** → **Percentage**: numerator = the rows or amount that count, denominator = all of them.
- **"How many A per B?"** → **Ratio**.
- **"What's a typical value per row?"** → **Average**, only when the value is a real per-row measure, such as a
  team's velocity in one sprint. Never an average of a percentage.
- **"How many or how much in total?"** → **Sum**: of a column, or of `1` with a condition for a count.

**Rates beat counts.** "Reduce failed deployments" usually means the failure **rate** (failed ÷ all deployments).
Chasing the count makes teams deploy less, which makes each change bigger and riskier.

**Snapshots are averaged, not summed.** When a fact has one row per team per day as a snapshot (WIP, open
branches), adding the days up means nothing. Use an Average.

## Pitfalls

### Stored percentages

Never calculate from a column that already holds a percentage or ratio (`pass_rate`, `say_do_pct`). Prism must add
up the **counts** and then divide. Otherwise the result is wrong at every level above the one it was stored at:

| Team | Completed | Committed | Team % |
|---|---|---|---|
| A | 9 | 10 | 90 % |
| B | 10 | 40 | 25 % |
| **Both** | **19** | **50** | **38 %**, not 57.5 % (the average of 90 % and 25 %) |

If the fact only has a stored percentage, add the two counts it came from to the fact table.

### Grain

Every metric of a fact uses the fact's rows. A per-sprint fact can't answer per-story questions, and a
per-deployment fact can't give velocity. If the metric needs another grain, it needs another fact.

### Empty is not zero

A team with no rows for a sprint (it didn't exist yet) has **no value**, not zero: it adds nothing to a sum, an
Average skips it, and a Percentage with a zero denominator draws no bar. Use `COALESCE(x, 0)` only when an empty
value really means zero.

### Gaming

Most metrics can be improved without improving the work: under-committing raises Say/Do, deploying less lowers
failures. Pair a metric with the one that would show the gaming (Say/Do with commitment strength, change failure
rate with deployment frequency), and treat metrics as questions, not targets.

## Worked examples

These use the demo sprint fact (`smf`, one row per team per sprint) and a deployment fact (`df`, one row per
deployment). On your own data, the column names will differ.

### Say/Do ratio: a Percentage

*How reliably does a team finish what it committed to?*

- **Type**: Percentage
- **Numerator**: `smf.committed_story_points_completed`: committed points that were completed.
- **Denominator**: `smf.committed_story_points`: points committed at sprint start.
- **Unit**: `%`, **decimals** 2, **y-axis**: the type's default (0–100).

Use only the *committed* work that was completed, not everything completed: work added mid-sprint belongs in scope
churn. Two teams at 9 of 10 and 10 of 40 give 38 % together, because Prism adds the points up before dividing.

### Velocity: an Average

*How many points does a team typically complete per sprint?*

- **Type**: Average
- **Value**: `smf.story_points_completed`
- **Unit**: `points`, **decimals** 1

Each fact row is one team-sprint, so the average is "per team per sprint". At the director level it's the average
team-sprint, not the department's total; for a total, make a second metric of type Sum.

### Scope churn: a Percentage with GREATEST

*How much did the sprint's scope change?*

- **Type**: Percentage
- **Numerator**: `smf.story_points_added_during_sprint + smf.story_points_removed_during_sprint`
- **Denominator**: `GREATEST(smf.committed_story_points, smf.story_points_completed)`

`GREATEST` keeps the denominator sensible when a team completes more than it committed.

### Change failure rate: a Percentage of rows

*What share of production deployments caused a failure?* (DORA)

- **Type**: Percentage
- **Numerator**: `CASE WHEN df.caused_failure THEN 1 ELSE 0 END`: 1 for a failed deployment.
- **Denominator**: `1`: every deployment counts once.
- **Row condition**: `df.environment = 'production'`

This is the pattern for **any share of rows**: 1 for the rows that count, over 1 for all rows, and the condition
for which rows are in at all.

### Deployment frequency: a count

*How many production deployments did a team make?* (DORA)

- **Type**: Sum
- **Value**: `1`
- **Row condition**: `df.environment = 'production'`
- **Unit**: `deployments`, **decimals** 0

A Sum of `1` counts the rows that pass the condition, per bar: per team, per month, and so on.

## Example library

Every metric below is also offered by **Start from an example** on the Add metric page, with its table alias changed
to your fact's. The same list is used by the Prism Advisor.
