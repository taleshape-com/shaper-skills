---
name: shaper-dashboard-development
description: Build, validate, preview, and organize Shaper dashboards using DuckDB SQL and Shaper column-name tags (`AS "#tag"`), including embedded dashboards with JWT preset variables.
---

# Shaper Dashboard Development Skill

Use this skill to design, implement, validate, and preview Shaper dashboards. Shaper dashboards are defined as SQL files and run on DuckDB SQL, using **column-name tags** (`AS "#tag.modifier:Name"`) to construct interactive UI elements.

> [!IMPORTANT]
> **Syntax Change — Do NOT use legacy `::TYPE` casts or `BOXPLOT()` in new dashboards.**
> Older Shaper versions (and older examples you may know) used DuckDB custom type casts like `::BARCHART`, `::XAXIS`, `::DROPDOWN`, `::LABEL`, `::SECTION`, and the `BOXPLOT()` macro. That syntax is **deprecated** (planned for removal in v1.0) and has been replaced by column-name tags (`AS "#barchart"`, `AS "#xaxis"`, `AS "#dropdown:var"`, `AS "#label"`, `AS "#section"`, and pre-aggregated `#boxplot` structs). Always write new dashboards using `#tag` syntax — see [Migrating from Deprecated `::TYPE` Syntax](#migrating-from-deprecated-type-syntax) below.

## Workflow

### 1. Prerequisite Check
- Ensure that the environment setup sub-skill (`shaper-setup`) has been successfully run and the configuration file `shaper.json` exists.
- **Authentication**: Shaper CLI commands do not automatically log in the user. Always call `shaper login` before executing other CLI commands (`shaper schema`, `shaper ids`, `shaper validate`, `shaper preview`). Executing `shaper login` prompts the user to open a URL in their browser and confirm authentication (user action required).
- **Authentication Error Handling**: If any CLI command fails to authenticate, execute `shaper login` and instruct the user to complete the browser authentication step before retrying.
- **Instance URL Overwriting**: All Shaper CLI commands accept an optional `--url <URL>` flag to overwrite the instance URL defined in `shaper.json`. If the user specifies that they want to overwrite or target a specific Shaper instance URL, adapt all commands below by passing `--url <URL>`.

### 2. Context Gathering
- **Schema Discovery**: Run the command `shaper schema` (or `shaper schema --url <URL>` / `shaper schema --config-file ...`) to inspect the database schema, tables, and column structures available to query.
- **Style Alignment**: Search the workspace for any existing `*.dashboard.sql` files. Inspect them to understand existing dashboard patterns, styles, common metrics, and tables.
- **Embedding & Scope Clarification**: Embedding is the most common use case for Shaper dashboards. Always clarify whether the dashboard will be embedded into an application and determine which variables will be preset directly in the JWT token (e.g., `tenant_id`, `organization_id`, `user_id`, `role`, `allowed_tenants`). Embedding variables can be a **single string** or a **list of strings**.
  - **PostgreSQL data sources**: When the data lives in an attached PostgreSQL database, prefer **database-enforced tenant isolation** over filtering in dashboard SQL. Shaper automatically propagates JWT variables to PostgreSQL sessions via `SET LOCAL`, enabling Row-Level Security (RLS) policies or reporting views with `current_setting('shaper.<varname>')` to filter rows. This means dashboard SQL can query PostgreSQL tables/views directly without `WHERE` clauses for tenant filtering — PostgreSQL enforces the isolation. See the [PostgreSQL Tenant Isolation docs](https://taleshape.com/shaper/docs/dashboard-embedding/#postgresql-tenant-isolation).
  - **Non-PostgreSQL data sources** (DuckDB tables, S3, Google Sheets, etc.): Use `getvariable()` with `WHERE` clauses to filter data. When a variable is a list of strings, use a SQL `IN` check (e.g., `WHERE tenant_id IN getvariable('allowed_tenants')`).
  - Ensure that all data queries are designed to restrict what users are allowed to see based on these preset variables. In the preview view, the user is able to set these variables in the sidebar to test out what it looks like when embedded.

### 3. Creating a Dashboard
- **File Naming**: Create a file named `<Dashboard Name>.dashboard.sql` (e.g., `Active Users.dashboard.sql`).
- **File Organization**: Dashboard files can be organized into sub-folders. The folder hierarchy is preserved when synced to the production system.
- **Dashboard ID (Mandatory)**: Every dashboard file needs a `-- shaperid:<ID>` header comment at the top of the file.
  - **Recommended — Auto-generate with `shaper ids`**: Immediately after creating the dashboard file (even if it is empty or has a simple skeleton), run:
    ```bash
    shaper ids
    # Or, if overwriting the instance URL:
    shaper ids --url <URL>
    # Or, if using a custom config:
    shaper ids --config-file <PATH_TO_CONFIG>
    ```
    This command inserts a unique header comment in the format `-- shaperid:<ID>` at the top of any file missing one. Do not copy an existing `-- shaperid:` comment from another file.
  - **Alternative — Custom `shaperid`**: Instead of running `shaper ids`, you can manually set a custom value at the top of the file (e.g., `-- shaperid:public-sales-overview`). This is particularly useful when sharing a dashboard publicly and wanting a clean, readable URL. When setting a custom `shaperid`, you **must** ensure the value is **globally unique** so it does not collide with any other dashboard or resource.

### 4. Validation
- **Action**: Before presenting a dashboard or after making any changes to a dashboard file, run the validation tool to check for SQL or execution errors:
  ```bash
  shaper validate path/to/Dashboard.dashboard.sql
  # Or, if overwriting the instance URL:
  shaper validate path/to/Dashboard.dashboard.sql --url <URL>
  # Or, if using a custom config:
  shaper validate path/to/Dashboard.dashboard.sql --config-file <PATH_TO_CONFIG>
  ```

### 5. Previewing (Mandatory After Every Change)
- **Mandatory Action**: Whenever you create a new dashboard or make ANY updates or modifications to an existing dashboard file (e.g. layout adjustments, query fixes, adding metrics, or filter changes), you **MUST** generate a new preview for the user so they can immediately see the updated dashboard.
- Run:
  ```bash
  shaper preview path/to/Dashboard.dashboard.sql
  # Or, if overwriting the instance URL:
  shaper preview path/to/Dashboard.dashboard.sql --url <URL>
  # Or, if using a custom config:
  shaper preview path/to/Dashboard.dashboard.sql --config-file <PATH_TO_CONFIG>
  ```
- **Testing Embedded Variables**: When creating a dashboard for embedding, in the preview view the user is able to set the variables in the sidebar to test out what it looks like when embedded.
- **Rule**: Never end a turn or inform the user that changes are complete without executing `shaper preview` to render a fresh preview for the modified dashboard.

### 6. Git Hygiene & Deployment
- **Deployment constraint**: **Never deploy dashboards directly.** Dashboards are synchronized through the CI/CD pipeline.
- **Action**: Once the changes are verified and previewed, commit the `*.dashboard.sql` files to git so they can be reviewed and deployed automatically.

---

## Best Practices

Follow these guidelines to build clean, maintainable, and high-performing Shaper dashboards:

- **Embedded Dashboard Security**: Embedding into host applications is the primary use case for Shaper dashboards. When embedding, security and data access control rely on variables preset in the JWT token (e.g. `tenant_id` or `allowed_orgs`). Preset embedding variables can be a **single string** or a **list of strings**.
  - **PostgreSQL**: Prefer database-enforced isolation. When RLS policies or reporting views with `current_setting()` are configured in PostgreSQL, Shaper propagates JWT variables automatically — no `getvariable()` or `WHERE` clauses needed in dashboard SQL for PostgreSQL tables.
  - **Other sources**: Access variables with `getvariable('variable_name')` and apply strict filtering in your base queries or temp tables using `=` for single strings or `IN` for lists of strings (`WHERE col IN getvariable('allowed_orgs')`) to ensure users can only access authorized data.
- **Mandatory Re-Preview After Edits**: Every time you modify or update a dashboard file, always run `shaper validate` followed by `shaper preview` to generate a new preview. Never make changes to a dashboard without generating a fresh preview for the user to review.
- **Dashboard Title**: Start your dashboard file with a `#section` query to establish a clear main header/title for the dashboard (optionally pair with `#subtitle` for an explanatory subtitle).
- **Top-Heavy Header Controls**: Keep filter components and global download buttons (CSV/XLSX/JSON/PDF) clustered at the top of the file. This groups interactive components into a cohesive header. Only place interactive controls within individual sections on highly complex dashboards.
- **Performance Optimization via Caching**: Define your filters first, then immediately cache the filtered subset of data into a temporary table using `CREATE TEMPORARY TABLE`. This ensures you only filter the dataset once, boosting query performance and avoiding repetitive `WHERE` clauses in subsequent chart queries.
- **Clear Card Labels & Subtitles**: Precede most charts, metrics, and tables with a `#label` query to explain what the widget shows. Add `#subtitle` to provide additional context or explanation below a section title or a card label.
- **Contextual Tooltips**: Use `#tooltip` to attach an info icon with explanatory tooltips to section headers and card labels. Tooltips keep the UI uncluttered while providing deeper metric definitions, calculation rules, or documentation links on hover or click.
- **Card Drill-Downs and Links**: Use `#link` (same tab) or `#link.newtab` (new tab) on metric cards or charts to enable clickable drill-downs to external tools, documentation, or other dashboards.
- **Rich Markdown Links**: Embed clickable markdown links (`[text](url)` or `[text](url){target="_blank"}`) in subtitles, tooltips, single-value cards, and table cells.
- **Single Records & Key-Value Pairs**: Tables are not auto-pivoted on a single row to avoid unexpected layout shifts when queries happen to return only one row. To display a single record or key-value pairs, return a single `STRUCT`, `MAP`, or `JSON` object (e.g. `SELECT mysubquery FROM (SELECT ...) mysubquery;`).
- **Clean Axis Labels**: Visualizations look significantly cleaner without redundant axis labels. Omit the `:Label` part (e.g. `AS "#xaxis"`, `AS "#barchart"`) when the data type or value is self-evident (e.g. date columns, counts).

---

## Full Dashboard Example

The following example demonstrates a complete, production-ready Shaper dashboard integrating filters, layout sections, caching temp tables, file downloads, metric cards, charts, and tables:

```sql
-- 1. Main Dashboard Header Section
SELECT
  'Shaper Demo Dashboard' AS "#section",
  'Overview of recent user sessions and performance' AS "#subtitle";

-- 2. Header Filters (Interactivity)
SELECT
  min(created_at)::DATE AS "#datepicker.from:start_date",
  max(created_at)::DATE AS "#datepicker.to:end_date",
FROM sessions;

SELECT 'Category' AS "#label";
SELECT category AS "#dropdown.multi:category"
FROM sessions
GROUP BY category
ORDER BY category;

-- 3. Caching filtered data for performance & security
-- Note: 'tenant_id' is preset directly in the JWT when embedding.
-- For PostgreSQL sources, prefer RLS or reporting views instead of getvariable() filtering.
CREATE TEMP TABLE dataset AS (
  SELECT * FROM sessions
    WHERE tenant_id = getvariable('tenant_id')
      AND category IN getvariable('category')
      AND created_at BETWEEN getvariable('start_date') AND getvariable('end_date')
);

-- 4. Utility/Download Actions
SELECT ('sessions-' || today()) AS "#download.csv:CSV";
SELECT * FROM dataset;

SELECT
  ('sessions-dashboard-' || today()) AS "#download.pdf:PDF",
  'xdek0446xo2oijlxlodvpo2g' AS "#id";

-- 5. Primary Metric Cards & Tables
SELECT count(*) AS "Total Sessions"
FROM dataset;

SELECT 'Summary' AS "#label";
SELECT
  category AS "Category",
  count(*) AS "Sessions",
  to_seconds(round(avg(duration))) AS "Avg Duration",
FROM dataset
GROUP BY "Category"
ORDER BY "Sessions" DESC;

SELECT
  'Sessions By Time of Day' AS "#label",
  'Hourly breakdown of user activity' AS "#subtitle";
SELECT
  date_trunc('hour', created_at)::TIME AS "#xaxis:Time of Day",
  count(*) AS "#barchart:Total Sessions",
FROM dataset
GROUP BY ALL
ORDER BY ALL;

-- 6. Secondary Section with Multi-category Visualizations
SELECT '' AS "#section";

SELECT 'Sessions per Week' AS "#label";
SELECT
  date_trunc('week', created_at) AS "#xaxis",
  category AS "#category",
  count(*) AS "#barchart.stacked",
FROM dataset
GROUP BY ALL
ORDER BY ALL;

SELECT 'Average Session Duration per Week' AS "#label";
SELECT
  date_trunc('week', created_at) AS "#xaxis",
  category AS "#category",
  to_seconds(round(avg(duration))) AS "#linechart",
FROM dataset
GROUP BY ALL
ORDER BY ALL;
```

---

## SQL & Dashboard Reference

Each dashboard is a collection of SQL queries separated by `;`. All queries are executed using **DuckDB SQL**.

### Tag Syntax Rules

Shaper reads tags from double-quoted column aliases:

```sql
AS "#<tag>[.<modifier>...][:<name>]"
```

1. **Lowercase and case-sensitive**: Tags and modifiers are strictly lowercase (only names matching `^#[a-z]` without spaces before `:` are treated as tags). Normal headers like `"# Users"`, `"#ID"`, `"#Total"`, or `"#1"` stay literal column names.
2. **Dot-modifiers**: Separate modifiers with `.` in any order (e.g. `AS "#barchart.stacked.percent"` or `AS "#barchart.percent.stacked"`).
3. **Display / variable name**: Separate an optional name with `:` (e.g. `AS "#linechart:Price in Dollar"`). Everything after the first `:` (including whitespace) is preserved verbatim. Omit `:` to leave axis/card labels unnamed.
4. **Controls require a variable name**: Interactive filters (`#dropdown:<var>`, `#dropdown.multi:<var>`, `#datepicker:<var>`, `#datepicker.from:<var>`, `#datepicker.to:<var>`, `#input:<var>`) require `:<var>` after the tag.
5. **Safe auto-casting**: Numeric types (`INT`, `BIGINT`, `DECIMAL`, `FLOAT`, `DOUBLE`) work directly on numeric tags, native `DATE`/`TIMESTAMP`/`TIMESTAMPTZ` work on axes and datepickers, and scalar values (like `INT` or `UUID`) are automatically stringified on string tags (`#dropdown`, `#category`, `#label`, etc.).
6. **Never mix syntaxes on the same column**: Combining a legacy `::TYPE` cast (or `BOXPLOT()`) with a `#tag` alias on the same column (e.g. `val::BARCHART AS "#barchart"`) returns an error. Mixing across different columns or queries in the same dashboard is allowed during incremental migration unless `--no-type-tag-syntax` is enabled.

### Migrating from Deprecated `::TYPE` Syntax

Shaper previously used custom DuckDB `UNION` types via `::TYPE` casts (e.g. `SELECT 'Title'::SECTION;`, `SELECT col::XAXIS AS "Day", count()::BARCHART_STACKED;`, `SELECT cat::DROPDOWN_MULTI AS category;`) and a `BOXPLOT()` aggregate macro.

**Why it changed:** Column-name tags (`AS "#tag"`) are pure standard SQL aliases — they avoid creating custom types/macros in the DuckDB catalog (fixing `USE external_db` and enabling `--no-type-tag-syntax`), avoid `::` operator precedence bugs, and support safe automatic type casting in Shaper.

**Deprecation status:** Legacy `::TYPE` casts and `BOXPLOT()` are **deprecated** and planned for removal in v1.0. They continue to work in parallel unless the server runs with `--no-type-tag-syntax`, so you may still see them in existing workspace dashboards. Always use `#tag` syntax for new dashboards and new queries; when editing an existing legacy dashboard, either migrate it to `#tag` syntax or keep each column in a single syntax (never put both `::TYPE` and `AS "#tag"` on the same column).

#### Translation Rules (Old → New)
1. **Replace `::TYPE` with `AS "#tag"`**: Lowercase the tag name and convert underscore modifiers to dot-modifiers (`::BARCHART_STACKED_PERCENT` → `AS "#barchart.stacked.percent"`).
2. **Move `AS "Label"` or `AS var_name` after `:`**: `expr::TYPE AS "Name"` becomes `expr AS "#tag:Name"` (preserving spaces after `:` verbatim). For filters/controls (`#dropdown`, `#datepicker`, `#input`), `:<var_name>` is required.
3. **Remove unnecessary intermediate casts**: Because `#tag` auto-casts safely in Go, casts like `count(*)::VARCHAR::HINT` or `extract(...)::TEXT::DROPDOWN` simplify to `count(*) AS "#hint"` and `extract(...) AS "#dropdown:month"`.
4. **Replace `BOXPLOT(col)` with a pre-aggregated `STRUCT`**: Return `{min, q1, median, q3, max[, outliers]} AS "#boxplot[:Y-Axis Label]"` using standard DuckDB aggregate functions (`min`, `quantile_cont`, `median`, `max`, `list(...) FILTER (...)`).

#### Quick Translation Table

| Deprecated `::TYPE` Syntax | New `#tag` Syntax |
|---|---|
| `expr::XAXIS [AS "Label"]` / `expr::YAXIS [AS "Label"]` | `expr AS "#xaxis[:Label]"` / `expr AS "#yaxis[:Label]"` |
| `expr::BARCHART` / `::BARCHART_STACKED` / `::BARCHART_PERCENT` | `expr AS "#barchart"` / `"#barchart.stacked"` / `"#barchart.percent"` |
| `expr::BARCHART_STACKED_PERCENT` (or `_PERCENT_STACKED`) | `expr AS "#barchart.stacked.percent"` (modifier order doesn't matter) |
| `expr::LINECHART` / `::LINECHART_PERCENT` | `expr AS "#linechart"` / `expr AS "#linechart.percent"` |
| `expr::BAND_LOWER [AS "L"]` / `::BAND_UPPER [AS "U"]` | `expr AS "#band.lower[:L]"` / `expr AS "#band.upper[:U]"` |
| `expr::SCATTERPLOT` / `::SCATTERPLOT_PERCENT` | `expr AS "#scatterplot"` / `expr AS "#scatterplot.percent"` |
| `expr::PIECHART` / `::PIECHART_PERCENT` | `expr AS "#piechart"` / `expr AS "#piechart.percent"` |
| `expr::DONUTCHART` / `::DONUTCHART_PERCENT` | `expr AS "#donutchart"` / `expr AS "#donutchart.percent"` |
| `expr::CATEGORY` / `expr::COLOR` *(and `::<CHART>_CATEGORY`/`_COLOR`)* | `expr AS "#category"` / `expr AS "#color"` *(or `"#<chart>.category"`/`".color"`)* |
| `BOXPLOT(val [, outlier_info := MAP {...}]) [AS "Label"]` | `{'min': ..., 'q1': ..., 'median': ..., 'q3': ..., 'max': ...[, 'outliers': ...]} AS "#boxplot[:Label]"` |
| `expr::XLINE` / `expr::YLINE` | `expr AS "#xline"` / `expr AS "#yline"` |
| `expr::GAUGE` / `::GAUGE_PERCENT` / `::RANGE` / `::LABELS` / `::COLORS` | `expr AS "#gauge"` / `"#gauge.percent"` / `"#range"` / `"#labels"` / `"#colors"` |
| `expr::PERCENT [AS "Name"]` / `::TREND [AS "Name"]` / `::COMPARE [AS "Name"]` | `expr AS "#percent[:Name]"` / `"#trend[:Name]"` / `"#compare[:Name]"` |
| `expr::TEXT_SMALL` / `::TEXT_MEDIUM` / `::TEXT_LARGE` | `expr AS "#text.small"` / `"#text.medium"` / `"#text.large"` |
| `expr::DROPDOWN AS var` / `::DROPDOWN_MULTI AS var` | `expr AS "#dropdown:var"` / `expr AS "#dropdown.multi:var"` |
| `expr::DATEPICKER AS var` / `::DATEPICKER_FROM AS a` / `::DATEPICKER_TO AS b` | `expr AS "#datepicker:var"` / `"#datepicker.from:a"` / `"#datepicker.to:b"` |
| `expr::INPUT AS var` / `expr::HINT` | `expr AS "#input:var"` / `expr AS "#hint"` |
| `expr::DOWNLOAD_CSV AS "Btn"` *(same for `_XLSX`, `_JSON`, `_PDF`)* | `expr AS "#download.csv[:Btn]"` *(same for `.xlsx`, `.json`, `.pdf`; omitting `:Btn` defaults to `"Download"`)* |
| `'dash_id'::ID` | `'dash_id' AS "#id"` *(must still be a static string literal)* |
| `expr::SECTION` / `::LABEL` / `::SUBTITLE` / `::TOOLTIP` / `::CLASS` | `expr AS "#section"` / `"#label"` / `"#subtitle"` / `"#tooltip"` / `"#class"` |
| `expr::TAB [AS var]` / `''::TAB_END` | `expr AS "#tab[:var]"` / `'' AS "#tab.end"` |
| `expr::LINK` / `expr::LINK_NEWTAB` / `''::PLACEHOLDER` | `expr AS "#link"` / `expr AS "#link.newtab"` / `'' AS "#placeholder"` |
| `expr::HEADER_IMAGE` / `expr::FOOTER_LINK [AS "Text"]` / `expr::CSS` / `expr::RELOAD` | `expr AS "#header.image"` / `"#footer.link[:Text]"` / `"#css"` / `"#reload"` |

---

### Visualizations

#### 1. Tables (Default)
Any query returning multiple columns is rendered as a table. Column headers map to column aliases.
Avoid using tables with many columns in layouts with multiple queries in a section.
- **`#percent`**: Renders a numeric value between 0 and 1 as a percentage (e.g. `col AS "#percent:Margin"`).
- **`#trend`**: Shows a trend arrow up/down (values represent ratio vs baseline, e.g. `1.2` → `+20%`).

##### Examples:
```sql
-- Standard Table
SELECT col0 AS "Date", col1 AS "Type", col2 AS "Amount"
FROM (VALUES
  (DATE '2024-01-01', 'Buy', 100),
  (DATE '2024-01-02', 'Sell', 120)
);

-- Table with Percent and Trend indicators
SELECT
  date::DATE AS "Date",
  value AS "Value",
  (value::DOUBLE / lag(value) OVER (ORDER BY date)) AS "#trend:Trend",
  margin AS "#percent:Margin"
FROM sales;
```

#### 2. Single Record / Key-Value Pairs
To display a single record or a set of key-value pairs (displaying fields vertically rather than a horizontal table row), return a single `STRUCT`, `MAP`, or `JSON` object.
- **Explicit Struct Conversion**: You can explicitly turn a query record into a struct by selecting the subquery alias:
  ```sql
  SELECT mysubquery FROM (SELECT ...) mysubquery;
  ```
- **MAP or JSON Object**: Returning a single `MAP` or `JSON` object also renders as a single record.

##### Examples:
```sql
-- Single Record via Subquery Struct Conversion
SELECT org FROM (
  SELECT
    'Acme Corporation' AS "Organization",
    'Enterprise' AS "Plan",
    42 AS "Seats Used",
    'Active' AS "Status"
) org;

-- Single Record via Struct Literal
SELECT {'Organization': 'Acme Corporation', 'Plan': 'Enterprise', 'Seats Used': 42, 'Status': 'Active'};

-- Single Record via MAP
SELECT MAP {
  'Organization': 'Acme Corporation',
  'Plan': 'Enterprise',
  'Status': 'Active'
};
```

#### 3. Single Value Card
If a query returns exactly 1 row and 1 scalar column (excluding `STRUCT`, `MAP`, or `JSON` objects which render as single records), it is rendered as a single large metric card. Font size is auto-scaled to fit the screen.
- **`#percent`**: Formats the value as a percentage.
- **`#compare`**: Renders a comparison subtitle and trend indicator below the value.
- **`#text.small` / `#text.medium` / `#text.large`**: Overrides automatic font scaling to make cards visually consistent.
- **Left-Alignment Trick**: Ending string values with a newline `\n` forces left alignment even for short text.

##### Examples:
```sql
-- Standard Single Value Card
SELECT 14500 AS "Active Users";

-- Percentage Value with a Comparison Subtitle
SELECT
  0.85 AS "#percent:Conversion Rate",
  0.70 AS "#compare:vs Last Month";

-- Overriding Font Sizes and Left-Aligning Text
SELECT 'Medium Text
' AS "#text.medium:Label";
```

#### 4. Bar Chart
Renders vertical or horizontal bars. Can be grouped or stacked.
- **`#xaxis` / `#yaxis`**: X-axis for vertical charts, Y-axis for horizontal charts (dimensions). Supports strings, dates, timestamps, times, intervals, and numbers.
- **`#barchart`**: The numeric/interval value defining the length of the bar.
- **`#category`**: Groups data into categories and displays a legend. Setting to `NULL` or empty string hides that category from the legend (useful for selective coloring).
- **`#barchart.stacked`**: Stacks categories on top of each other.
- **`#barchart.percent` / `#barchart.stacked.percent`**: Bounds the chart axis to 100% (values should be 0 to 1). Modifier order does not matter.
- **`#color`**: Sets the color for a category or bar (hex/color name). When `#category` is not present, bars can be colored individually. If a uniform color is specified across rows, it applies to the series as a whole.

##### Examples:
```sql
-- Vertical Grouped Bar Chart
SELECT month AS "#xaxis", count AS "#barchart", category AS "#category"
FROM monthly_stats;

-- Horizontal Bar Chart (#yaxis)
SELECT region AS "#yaxis", revenue AS "#barchart"
FROM regional_revenue;

-- Stacked Percent Bar Chart
SELECT month AS "#xaxis", ratio AS "#barchart.stacked.percent", status AS "#category"
FROM project_status;

-- Individual Bar Colors (without #category)
SELECT
  status AS "#xaxis",
  count AS "#barchart",
  CASE status WHEN 'Done' THEN '#6cbc87' WHEN 'Blocked' THEN '#ee5674' ELSE '#ffd26a' END AS "#color"
FROM tasks
GROUP BY status;

-- Custom Category Colors and Hiding Specific Categories from Legend
SELECT
  month AS "#xaxis",
  count AS "#barchart",
  CASE WHEN priority = 'High' THEN 'High' ELSE NULL END AS "#category",
  color AS "#color"
FROM tasks;
```

#### 5. Line Chart
Identical to Bar Charts but represents trends over time. Does not support horizontal `#yaxis` or stacked forms.
- **`#xaxis`**: Dimension/time column (supports `DATE`, `TIMESTAMP`, `TIME`, `INTERVAL`, numbers, or strings).
- **`#linechart` / `#linechart.percent`**: The numeric/interval/percentage value column.
- **`#category`**: Renders multiple lines.
- **`#color`**: Category line colors. When `#category` is not present, a uniform color applies to the line series while distinct row colors color individual points.
- **`#band.lower` / `#band.upper`**: Displays a confidence band for a line. Add `:Label` (e.g. `AS "#band.lower:-1 SD"`) for tooltip labels. Set to `NULL` to hide the band for specific categories/lines.

##### Examples:
```sql
-- Standard Line Chart with uniform series color (without #category)
SELECT date AS "#xaxis", count AS "#linechart", '#19b2ee' AS "#color"
FROM active_users;

-- Line Chart with individual point colors (without #category)
SELECT
  date AS "#xaxis",
  latency AS "#linechart",
  CASE WHEN latency > 500 THEN '#ee5674' ELSE '#19b2ee' END AS "#color"
FROM response_times;

-- Line Chart with categories and custom colors
SELECT date AS "#xaxis", active_users AS "#linechart", tier AS "#category", '#19b2ee' AS "#color"
FROM active_tiers;

-- Line Chart with confidence bands
SELECT
  date AS "#xaxis",
  value AS "#linechart",
  metric AS "#category",
  lower_bound AS "#band.lower:-1 SD",
  upper_bound AS "#band.upper:+1 SD"
FROM performance_metrics;
```

#### 6. Scatter Plot
Visualizes data points plotted on X and Y axes, useful for showing correlations, distributions, and clusters. Supports multiple categories with custom colors.
- **`#xaxis`**: Dimension column (string, date, timestamp, time, interval, or numeric).
- **`#scatterplot`**: The numeric or `INTERVAL` value to plot.
- **`#scatterplot.percent`**: Displays values as percentages (values between 0 and 1, axis bounded to 100%).
- **`#category`**: Groups data points into multiple series with a legend.
- **`#color`**: Assigns custom colors to categories or individual points.
- Hover tooltips automatically show additional columns not used in the plot definition.

##### Examples:
```sql
-- Basic Scatter Plot with time on X-axis
SELECT ts AS "#xaxis", val AS "#scatterplot"
FROM measurements;

-- Scatter Plot with individual point colors (without #category)
SELECT
  ts AS "#xaxis",
  val AS "#scatterplot",
  CASE WHEN val > 15 THEN '#ee5674' ELSE '#19b2ee' END AS "#color"
FROM measurements;

-- Multi-category Scatter Plot with custom colors
SELECT
  ts AS "#xaxis",
  val AS "#scatterplot",
  cat AS "#category",
  color AS "#color"
FROM (VALUES
  (TIMESTAMP '2026-07-09 10:00:00', 10.5, 'Group A', '#19b2ee'),
  (TIMESTAMP '2026-07-09 10:15:00', 15.2, 'Group B', '#ee5674'),
  (TIMESTAMP '2026-07-09 11:00:00', 12.0, 'Group A', '#19b2ee')
) AS t(ts, val, cat, color);

-- Percentage Scatter Plot
SELECT date AS "#xaxis", conversion_rate AS "#scatterplot.percent", segment AS "#category"
FROM daily_metrics;
```

#### 7. Box Plots
Visualizes distributions using a single pre-aggregated `STRUCT` (or `JSON` object) column tagged with `#boxplot`.
- **`#boxplot`** (optional `:Y-Axis Label`): Expects a `STRUCT` with numeric fields `min`, `q1`, `median` (`q2` is accepted as an alias), `q3`, `max`, and an optional `outliers` list.
- **Outliers** (optional `outliers` field inside the struct):
  - Plain numeric list (`list(val) FILTER (WHERE ...)`) for outlier dots without extra tooltip fields.
  - Flat struct list (`list({value: val, Client: client_name}) FILTER (WHERE ...)`) where every field other than `value` is shown in the outlier hover tooltip.
- **Extra tooltip columns**: Because the query uses normal `GROUP BY`, you can include any extra aggregated columns (e.g. `count() AS "Samples"`, `round(avg(revenue), 2) AS "Mean"`) and they appear in the box tooltip automatically.

##### Examples:
```sql
-- Simple Box Plot with extra tooltip column
SELECT
  region AS "#xaxis",
  {
    min: min(revenue),
    q1: quantile_cont(revenue, 0.25),
    median: quantile_cont(revenue, 0.5),
    q3: quantile_cont(revenue, 0.75),
    max: max(revenue)
  } AS "#boxplot:Revenue ($)",
  count(*) AS "Deals"
FROM regional_data
GROUP BY ALL
ORDER BY ALL;

-- Box Plot with 1.5x IQR Outliers & Hover Metadata
WITH stats AS (
  SELECT
    region,
    quantile_cont(revenue, 0.25) AS q1,
    quantile_cont(revenue, 0.5)  AS median,
    quantile_cont(revenue, 0.75) AS q3
  FROM regional_data
  GROUP BY region
)
SELECT
  d.region AS "#xaxis",
  {
    min: min(d.revenue) FILTER (WHERE d.revenue >= s.q1 - 1.5 * (s.q3 - s.q1)),
    q1: first(s.q1),
    median: first(s.median),
    q3: first(s.q3),
    max: max(d.revenue) FILTER (WHERE d.revenue <= s.q3 + 1.5 * (s.q3 - s.q1)),
    outliers: list({value: d.revenue, Client: d.client_name}) FILTER (
      WHERE d.revenue < s.q1 - 1.5 * (s.q3 - s.q1)
         OR d.revenue > s.q3 + 1.5 * (s.q3 - s.q1)
    )
  } AS "#boxplot:Revenue ($)",
  count(*) AS "Deals"
FROM regional_data d
JOIN stats s ON s.region = d.region
GROUP BY d.region
ORDER BY d.region;
```

#### 8. Annotations
Draw mark lines on Bar, Line, Scatter, and Boxplot charts. Place annotation queries *before* the main chart query.
- **`#xline`**: Vertical line on the X-axis.
- **`#yline`**: Horizontal line on the Y-axis.
- **`#label`**: Label displayed next to the line.

##### Examples:
```sql
-- Vertical Annotation Line (#xline) on a Timeline
SELECT TIMESTAMP '2026-11-27' AS "#xline", 'Black Friday' AS "#label";
SELECT date AS "#xaxis", sales AS "#linechart" FROM daily_sales;

-- Horizontal Annotation Line (#yline) as a Threshold
SELECT 85 AS "#yline", 'Target Goal' AS "#label";
SELECT month AS "#xaxis", revenue AS "#barchart" FROM monthly_revenue;
```

#### 9. Gauge
Shows progress towards a goal or status distribution.
- **`#gauge` / `#gauge.percent`**: Renders the progress value.
- **`#range`**: Custom range boundaries as an array of numbers or intervals, e.g. `[0, 50, 100] AS "#range"`.
- **`#colors`**: Segment colors. Must contain **one less** element than `#range`.
- **`#labels`**: Segment labels. Must contain **one less** element than `#range`.

##### Examples:
```sql
-- Standard Gauge with custom Range
SELECT 4 AS "#gauge", [0, 10] AS "#range";

-- Percentage Gauge (Range defaults to 0% - 100%)
SELECT 0.22 AS "#gauge.percent:CPU Usage";

-- Segmented, Colored Status Gauge
SELECT
  78 AS "#gauge",
  [0, 50, 80, 100] AS "#range",
  ['#ee5674', '#ffd26a', '#6cbc87'] AS "#colors",
  ['Poor', 'Fair', 'Excellent'] AS "#labels";
```

#### 10. Pie Chart & Donut Chart
Shows category distributions. Donut charts display the total aggregate sum in the center.
- **`#piechart` / `#donutchart`**: Value column (numeric).
- **`#piechart.percent` / `#donutchart.percent`**: Percentage columns.
- **`#category`**: Category names. Categories `< 5%` are automatically grouped under "Other".
- **`#color`**: Slice colors.

##### Examples:
```sql
-- Pie Chart with custom Colors
SELECT country AS "#category", visitors AS "#piechart", color AS "#color"
FROM visitor_stats;

-- Donut Chart with percentage values
SELECT tier AS "#category", ratio AS "#donutchart.percent:Ratio"
FROM user_tiers;
```

---

### Variables, Interactive Filtering & Embedding

Shaper dashboards use variables to dynamically filter data. All variables are accessed in DuckDB SQL queries using `getvariable('variable_name')` (returned as matching DuckDB types).

#### Variable Sources

1. **JWT Preset Variables (Embedded Dashboards)**: Embedding dashboards into host applications is the primary use case for Shaper dashboards. When embedded, the host application presets variables directly in the JWT payload (e.g. `tenant_id`, `organization_id`, `user_id`, `role`, `allowed_tenants`). These variables are set securely outside the user's control and MUST be used to restrict the data users are allowed to see. In the preview view, the user is able to set these variables in the sidebar to test out what it looks like when embedded.
   - **PostgreSQL with RLS or reporting views**: Shaper automatically propagates JWT variables to PostgreSQL sessions. When RLS policies or reporting views reference `current_setting('shaper.<varname>')`, tenant filtering is enforced by PostgreSQL — no `getvariable()` or `WHERE` clauses needed in dashboard SQL for PostgreSQL tables.
   - **Single String Variable** (non-PostgreSQL sources): When the variable contains a single string value (e.g. `'org_123'`), use standard equality: `WHERE organization_id = getvariable('organization_id')`.
   - **List of Strings Variable** (non-PostgreSQL sources): When the variable contains a list of strings (e.g. `['tenant_a', 'tenant_b']`), use a SQL `IN` check: `WHERE tenant_id IN getvariable('allowed_tenants')`.
2. **Interactive UI Filters**: Components rendered on the dashboard layout (such as `#datepicker:<var>`, `#dropdown:<var>`, or `#input:<var>`) expose variables that end users can manipulate interactively.
3. **Built-in Variables**: `_shaper_render_mode` is automatically provided by Shaper as a read-only variable (`'interactive'` when viewed on screen; `'pdf'`, `'png'`, `'csv'`, `'json'`, or `'xlsx'` during exports).

#### UI Filter Tags

- **`#datepicker:<var>`**: Single date selector. Returns `DATE`.
- **`#datepicker.from:<var>` & `#datepicker.to:<var>`**: Date range selector. Returns two `TIMESTAMP` variables (`00:00:00` and `23:59:59.999999`).
- **`#dropdown:<var>`**: Single-select dropdown menu. Returns `VARCHAR`. Defaults to the first row, or pre-select an existing option with `SET VARIABLE varname = 'val';` before the query, or prepend an extra option with `UNION ALL`.
- **`#dropdown:<var>` with distinct value vs label**: Map distinct labels to dropdown values using `#label`.
- **`#dropdown.multi:<var>`**: Multi-select dropdown. Returns a list of `VARCHAR` elements. Use `IN` to query. Defaults to all options selected; use `SET VARIABLE varname = ['a', 'b'];` before the query to pre-select specific options, or `SET VARIABLE varname = [];` to select nothing by default.
  - Optional **`#hint`**: Displays additional text alongside options (e.g. item count).
- **`#input:<var>`**: Text input field. Returns `VARCHAR` (empty string `''` if empty). Use `SET VARIABLE varname = 'initial';` before the query to set a default value.

##### Examples:

```sql
-- 1. PostgreSQL Tenant Isolation (Automatic — no WHERE clause needed)
-- When PostgreSQL has RLS policies or reporting views using current_setting('shaper.tenant_id'),
-- Shaper propagates JWT variables automatically. Just query the table/view directly:
SELECT order_date, amount, status FROM pgdb.reporting.orders ORDER BY order_date;

-- 2. JWT Preset Variable - Single String (non-PostgreSQL sources)
SELECT * FROM orders WHERE tenant_id = getvariable('tenant_id');

-- 3. JWT Preset Variable - List of Strings (non-PostgreSQL sources)
SELECT * FROM orders WHERE organization_id IN getvariable('allowed_orgs');

-- 4. Date Picker
SELECT today() AS "#datepicker:select_date";
-- Usage: WHERE date = getvariable('select_date')

-- 5. Date Range Picker
SELECT
  (today() - 7) AS "#datepicker.from:from",
  today() AS "#datepicker.to:to";
-- Usage: WHERE date BETWEEN getvariable('from') AND getvariable('to')

-- 6. Dropdown with Custom Default Value (via SET VARIABLE or UNION ALL)
SET VARIABLE selected_cat = 'Electronics';
SELECT category AS "#dropdown:selected_cat"
FROM items GROUP BY category ORDER BY category;

-- Or prepend an "All Categories" option with UNION ALL:
SELECT 'All Categories' AS "#dropdown:selected_cat"
UNION ALL
(SELECT category FROM items GROUP BY category ORDER BY category);
-- Usage: WHERE category = getvariable('selected_cat') OR getvariable('selected_cat') = 'All Categories'

-- 7. Dropdown with distinct label and value (Value is number, Label is month name)
SELECT
  EXTRACT(MONTH FROM range) AS "#dropdown:month",
  strftime(range, '%B') AS "#label"
FROM range(DATE '2024-01-01', DATE '2025-01-01', INTERVAL 1 MONTH);

-- 8. Multi-select Dropdown with Hint (and optional SET VARIABLE default)
-- Optional: SET VARIABLE selected_cats = []; -- nothing selected by default
-- Optional: SET VARIABLE selected_cats = ['Electronics', 'Books']; -- subset selected by default
SELECT
  category AS "#dropdown.multi:selected_cats",
  count(*) AS "#hint"
FROM items GROUP BY category;
-- Usage: WHERE category IN getvariable('selected_cats')

-- 9. Text Input Filter (with optional SET VARIABLE default)
-- Optional: SET VARIABLE search_term = 'initial text';
SELECT 'Search items...' AS "#input:search_term";
-- Usage: WHERE name LIKE '%' || getvariable('search_term') || '%'

-- 10. Combining JWT Security & Interactive UI Filters in Cached Dataset (non-PostgreSQL)
CREATE TEMP TABLE dataset AS (
  SELECT * FROM sessions
  WHERE organization_id IN getvariable('allowed_orgs') -- List of strings in JWT
    AND category IN getvariable('selected_cats')       -- Interactive UI filter
);

-- 11. Combining PostgreSQL Tenant Isolation & Interactive UI Filters
-- PostgreSQL RLS handles tenant filtering automatically; only UI filters need getvariable()
CREATE TEMP TABLE dataset AS (
  SELECT * FROM pgdb.reporting.orders
  WHERE category IN getvariable('selected_cats')       -- Interactive UI filter only
);
```

### Downloads

Render download buttons to trigger data extraction.
- **`#download.csv[:<Button Text>]` / `#download.xlsx[:<Button Text>]` / `#download.json[:<Button Text>]`**: Creates a download button for tabular data. The cell value defines the filename, and the text after `:` defines the button label (omitting `:<Button Text>` falls back to `"Download"`). The next query defines the actual data returned.
- **`#download.pdf[:<Button Text>]`**: Triggers a PDF download of the dashboard layout.
  - **`#id`**: Download a *different* dashboard (using its `shaperid`) instead of the current one. Must be a static string literal (e.g. `'abc123' AS "#id"`); dynamic values such as `getvariable(...)`, column references, or expressions are not allowed (use `WHERE` clauses or `#tab` sections with separate static `#id` queries to conditionally offer different target dashboards). Applied filters are matched across dashboards.

##### Examples:
```sql
-- Tabular Data Downloads (CSV, XLSX, and JSON)
SELECT concat('sales-report-', today()) AS "#download.csv:Export CSV";
SELECT date, amount FROM daily_sales;

SELECT concat('sales-report-', today()) AS "#download.json:Export JSON";
SELECT date, amount FROM daily_sales;

-- PDF Download button targeting a different dashboard ID
SELECT
  'sales-summary' AS "#download.pdf:Download PDF Summary",
  'd7b1b36b-74b8-4c9f-863a-23efbe9ff579' AS "#id";
```

### Layout & Utility Tags

- **`#section`**: Groups subsequent cards/tables. Use `SELECT 'Section Title' AS "#section";`.
  - **Hiding Sections**: If a section query returns no rows (e.g., `WHERE FALSE`), the entire section (including side effects like `CREATE TEMP TABLE`) is hidden and skipped.
  - **Section Subtitles & Tooltips**: Pair with `#subtitle`, `#tooltip`, and `#class` in the same `SELECT`.
- **`#tab[:<var>]`, `#tab.end`**: Organizes multi-view dashboards into tabs where only the active tab's queries and side effects execute.
  - **Variable binding**: `SELECT 'Overview' AS "#tab:view";` binds the tab group to `view` (defaults to `current_tab` when `:<var>` is omitted). Accessible via `getvariable('<var>')`, synced to URL query params (`?view=Overview`), supports `SET VARIABLE` defaults before the tab group, and respects JWT preset overrides. Two separate tab groups sharing the same variable toggle together.
  - **Top-level vs. in-page**: A single root-level tab group extending to the end of the dashboard renders with full-width top-level styling. Closing early with `SELECT NULL AS "#tab.end";` or nesting inside a top-level tab with a different variable name renders as an in-page segmented tab bar (max 1 level of nesting: top-level + in-page).
  - **Companion columns & conditional tabs**: Combine with `#label` (display name separate from value), `#hint` (badge text/count), `#tooltip`, and `#class`. Returning 0 rows (`WHERE`) hides the tab conditionally.
  - **Dynamic multi-row tabs**: A `#tab` query returning multiple rows generates one tab per row sharing the following body until the next `#tab` or `#tab.end`, filtered by `getvariable('<var>')`.
- **`#label`**: Injects headers for cards or filters. Place right before the target card/filter query. Can be paired with `#subtitle`, `#tooltip`, `#class`, and `#link` / `#link.newtab`.
- **`#subtitle`**: Adds extra explanation below a section title or card label. Supports markdown links, bare URLs, and multiline text.
- **`#tooltip`**: Adds an informative tooltip icon next to a section title or card label. Supports hover, click-to-pin, keyboard navigation, markdown links, bare URLs, and multiline text.
- **`#link`, `#link.newtab`**: Turns an entire card container into a clickable navigation link (`#link` same tab, `#link.newtab` opens in a new tab). Can be paired in a `#label` query or selected standalone directly preceding a card.
- **`#class`**: Adds one or more custom CSS classes (comma-separated) to a section or card.
- **`#css`**: Injects dashboard-scoped CSS rules (e.g., theme overrides or custom date formats). Only regular style rules and scopable conditional at-rules (`@media`, `@supports`, `@container`, `@starting-style`) are allowed; document-global at-rules such as `@import`, `@font-face`, `@keyframes`, `@page`, `@property`, and `@layer` are stripped. To load custom external fonts (via `@import` or `@font-face`), define them in global custom CSS (`--css` / `--css-file`) or the embedding host page, then select them per dashboard using `--shaper-font` / `--shaper-display-font`.
- **`#placeholder`**: Injects blank spaces in the grid layout to align cards vertically.
- **`#header.image`**: Sets dashboard logo (URL or base64 data URL) displayed on screens and every page of PDFs.
- **`#footer.link[:<Text>]`**: Displays a footer link on screens and PDFs (URLs or mailto). Set link text after `:` (e.g. `SELECT 'https://example.com/moreinfo' AS "#footer.link:Click for more information";`).
- **`#reload`**: Sets auto-reload interval (`TIMESTAMP`, `DATE`, or `INTERVAL`).

#### Links and Markdown Syntax

Shaper supports clickable links across multiple dashboard elements:
- **Card Containers**: Whole card navigation via `#link` and `#link.newtab`.
- **Subtitles & Tooltips**: Section/card subtitles (`#subtitle`) and tooltips (`#tooltip`).
- **Table Cells**: String/text columns in table queries.
- **Single Values**: Text strings in single-value cards.
- **Footer**: Dashboard footer via `#footer.link`.

Supported link formats:
1. **Markdown Links**: `[Link Text](https://example.com)` (opens in same tab by default).
2. **Extended Attributes**: `[Link Text](https://example.com){target="_blank"}` or `[Link Text](https://example.com){target="_blank" rel="noopener noreferrer"}` to open in a new tab.
3. **Bare URLs**: Plain URLs (e.g., `https://example.com`) are automatically detected and rendered as clickable links.

##### Examples:
```sql
-- 1. Section Header with Subtitle, Tooltip, and Conditional Hiding
SELECT
  'Revenue Metrics' AS "#section",
  'Overview of financial performance' AS "#subtitle",
  'Net revenue after refunds and taxes. See [finance docs](https://example.com/finance).' AS "#tooltip"
WHERE (SELECT sum(revenue) FROM daily_sales) > 0;

-- 2. Section Header with Subtitle, Tooltip, and Custom Classes
SELECT
  'My Section' AS "#section",
  'This is my section' AS "#subtitle",
  'Detailed section explanation' AS "#tooltip",
  'highlight-section' AS "#class";

-- 3. Labeling a Single Value Card with Subtitle, Tooltip, and Custom Classes
SELECT
  'My Label' AS "#label",
  'Explanation for chart' AS "#subtitle",
  'Calculated using 30-day moving average. [Learn more](https://docs.taleshape.com).' AS "#tooltip",
  'featured-card' AS "#class";
SELECT 50000 AS "Target";

-- 4. Clickable Card Link (same tab or new tab)
SELECT
  'User Growth' AS "#label",
  'Click card to view detailed breakdown' AS "#subtitle",
  'https://example.com/reports/growth' AS "#link.newtab";
SELECT 1200 AS "Active Users";

-- 5. Standalone Card Link without Label
SELECT 'https://example.com/reports' AS "#link";
SELECT 1 AS "#xaxis", 20 AS "#barchart";

-- 6. Custom Classes on a Card without Label
SELECT 'highlight-card' AS "#class";
SELECT 25000 AS "Secondary Metric";

-- 7. Injecting a Grid Placeholder to align cards
SELECT 200 AS "This Week";
SELECT '' AS "#placeholder";
SELECT 150 AS "Last Week";

-- 8. Logo Header & Footer Link
SELECT 'https://example.com/logo.png' AS "#header.image";
SELECT 'https://example.com/moreinfo' AS "#footer.link:Click for more information";

-- 9. Auto Reload
SELECT INTERVAL '5 minutes' AS "#reload";

-- 10. Top-Level Tabs with Nested In-Page Tabs, Hints, Tooltips & Dynamic Tabs
SELECT
  'overview' AS "#tab",
  'Overview' AS "#label",
  3 AS "#hint",
  'Summary metrics' AS "#tooltip";
SELECT count(*) AS "Total Sessions" FROM dataset;
  -- Nested in-page tab group (distinct variable name)
  SELECT 'Chart' AS "#tab:breakdown";
  SELECT category AS "#xaxis", count(*) AS "#barchart" FROM dataset GROUP BY category;
  SELECT 'Table' AS "#tab:breakdown";
  SELECT category, count(*) AS sessions FROM dataset GROUP BY category;
  SELECT NULL AS "#tab.end";

-- Dynamic multi-row tabs sharing one body
SELECT category AS "#tab", count(*) AS "#hint"
FROM dataset GROUP BY category ORDER BY category;
SELECT * FROM dataset WHERE category = getvariable('current_tab');
```

#### Custom Date Formatting

Native `DATE` and `TIMESTAMP` columns use browser locale formatting by default. To enforce a deterministic format (and optionally use a different format such as `YYYY-MM-DD` in PDF exports), set `--shaper-date-format` and `--shaper-datetime-format` via `#css` (or global custom CSS):

- Supports standard tokens (`YYYY`, `YY`, `MMMM`, `MMM`, `MM`, `M`, `DD`, `D`, `dddd`, `ddd`, `HH`, `H`, `hh`, `h`, `mm`, `m`, `ss`, `s`, `SSS`, `A`, `a`, `[literal]`) and `strftime` specifiers (`%Y`, `%m`, `%d`, `%H`, `%M`, `%S`, etc.) in UTC.
- If only `--shaper-date-format` is set, `TIMESTAMP` values automatically append `HH:mm:ss` (or `HH:mm` in compact contexts). Set `auto` or `none` to fall back to browser locale formatting.
- Use `@media print` to override the format for PDF exports, and `getvariable('_shaper_render_mode')` (`'interactive'` vs `'pdf'`) when formatting dates directly inside SQL strings with `strftime`.

```sql
-- Custom format on screen (e.g. from a JWT variable), ISO YYYY-MM-DD in PDF exports
SELECT '
  :root {
    --shaper-date-format: "' || getvariable('date_format') || '";
    --shaper-datetime-format: "' || getvariable('date_format') || ' HH:mm";
  }
  @media print {
    :root {
      --shaper-date-format: "YYYY-MM-DD";
      --shaper-datetime-format: "YYYY-MM-DD HH:mm:ss";
    }
  }
' AS "#css";

-- Conditional SQL string formatting using _shaper_render_mode
SELECT strftime(
  created_at,
  CASE WHEN getvariable('_shaper_render_mode') = 'pdf' THEN '%Y-%m-%d' ELSE '%d.%m.%Y' END
) AS "Formatted Date"
FROM events;
```

### Non-SELECT Statements (Metadata & Exploration)

These DuckDB statements do not render UI cards but help organize code or explore schemas during development.

- **`DESCRIBE <table>`**: Returns schema details (columns, types, nullability) as a table.
- **`SUMMARIZE <table>`**: Returns statistics (mean, stddev, range) for columns.
- **`SHOW TABLES` / `SHOW ALL TABLES`**: Lists available tables.
- **`CREATE TEMPORARY TABLE <name> AS (<query>)`**: Caches intermediate results in memory for speed and reuse.
- **`CREATE TEMPORARY VIEW <name> AS (<query>)`**: Creates reusable logic without caching in memory.
- **`SET VARIABLE <name> = <expr>`**: Assigns a variable value for subsequent queries, or sets the default value for a subsequent `#dropdown`, `#dropdown.multi` (e.g. `[]` or `['a', 'b']`), or `#input` filter.

##### Examples:
```sql
-- Cache pre-filtered data for reuse across multiple charts
CREATE TEMP TABLE dataset AS (
  SELECT * FROM sessions
  WHERE created_at BETWEEN getvariable('from') AND getvariable('to')
);

-- Show schema and database tables
DESCRIBE users;
SHOW TABLES;
```
