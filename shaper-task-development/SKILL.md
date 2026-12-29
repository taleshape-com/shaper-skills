---
name: shaper-task-development
description: Create, schedule, update, and manage startup and background tasks using DuckDB SQL.
---

# Shaper Task Development Skill

Use this skill to design, implement, schedule, and maintain Shaper tasks. Unlike dashboards which are restricted to read-only SQL queries, tasks allow you to execute write operations and run SQL scripts automatically on a schedule or on system startup.

---

## Workflow

### 1. Prerequisite Check
- Ensure that the environment setup sub-skill (`shaper-setup`) has been successfully run and the configuration file `shaper.json` exists.
- **Authentication**: Shaper CLI commands do not automatically log in the user. Always call `shaper login` before executing other CLI commands (`shaper schema`, `shaper ids`). Executing `shaper login` prompts the user to open a URL in their browser and confirm authentication (user action required).
- **Authentication Error Handling**: If any CLI command fails to authenticate, execute `shaper login` and instruct the user to complete the browser authentication step before retrying.
- **Instance URL Overwriting**: All Shaper CLI commands accept an optional `--url <URL>` flag to overwrite the instance URL defined in `shaper.json`. If the user specifies that they want to overwrite or target a specific Shaper instance URL, adapt all commands below by passing `--url <URL>`.

### 2. Schema Exploration
- Before writing or updating a task, run the schema discovery command to understand the available tables, columns, and database objects:
  ```bash
  shaper schema
  # Or, if overwriting the instance URL:
  shaper schema --url <URL>
  # Or, if using a custom config file:
  shaper schema --config-file <PATH_TO_CONFIG>
  ```

### 3. Task File Creation & Naming
- **File Naming**: Task files must end with the suffix `.task.sql` (e.g., `sync_orders.task.sql`).
- **File Location**: Organize tasks within sub-folders. The folder hierarchy is preserved when synced to Shaper.
- **Task ID (Mandatory)**: Every task file needs a `-- shaperid:<ID>` header comment at the top of the file.
  - **Recommended — Auto-generate with `shaper ids`**: Immediately after creating the task file, run:
    ```bash
    shaper ids
    # Or, if overwriting the instance URL:
    shaper ids --url <URL>
    # Or, if using a custom config:
    shaper ids --config-file <PATH_TO_CONFIG>
    ```
    This command automatically inserts a unique header comment in the format `-- shaperid:<ID>` at the top of any file missing one. Do not copy an existing `-- shaperid:` comment from another file.
  - **Alternative — Custom `shaperid`**: Instead of running `shaper ids`, you can manually set a custom value at the top of the file (e.g., `-- shaperid:sync-orders`). When setting a custom `shaperid`, you **must** ensure the value is **globally unique** so it does not collide with any other task or resource. (Custom IDs are especially useful on dashboards when sharing them publicly and wanting a clean, readable URL.)

### 4. Previews & Validation
> [!WARNING]
> Because tasks can perform modifications and write operations to the database, they cannot be previewed or validated via the CLI. The `shaper preview` and `shaper validate` commands **cannot** be used for tasks.

### 5. Verification & Testing
- To ensure task correctness before deploying:
  1. Review the SQL query structure and commands carefully.
  2. Ask the user to run the task manually via the Shaper UI using the **"Run"** button to check for execution errors.
  3. Commit and push the task file to Git to deploy it through the CI/CD pipeline.

---

## Task Types and Execution Modes

> [!IMPORTANT]
> **Syntax Change — Legacy `::SCHEDULE` is Deprecated.**
> Older Shaper tasks (and older examples you may know) defined schedules using the DuckDB custom type cast `::SCHEDULE` (e.g. `SELECT 'init'::SCHEDULE;` or `SELECT INTERVAL '5 minutes'::SCHEDULE;`). That syntax is **deprecated** (planned for removal in v1.0 and disabled when `--no-type-tag-syntax` is set) and has been replaced by the column-name alias `AS "#schedule"`.
>
> **How it translates (Old → New):**
> - `SELECT 'init'::SCHEDULE;` → `SELECT 'init' AS "#schedule";`
> - `SELECT INTERVAL '5 minutes'::SCHEDULE;` → `SELECT INTERVAL '5 minutes' AS "#schedule";`
> - `SELECT (today() + INTERVAL '25h')::SCHEDULE;` → `SELECT today() + INTERVAL '25h' AS "#schedule";` *(no parentheses needed around `+`)*
> - Legacy `::SCHEDULE_ALL` is deprecated and has no `#schedule.all` replacement.
>
> Always use `AS "#schedule"` for new tasks, and **never combine `::SCHEDULE` and `AS "#schedule"` on the same column** (doing so returns an error).

### Init Tasks (Startup Tasks)
Init tasks run automatically on system startup to perform initialization routines or build initial views.

> [!TIP]
> To configure credentials, secrets, or attach external databases, recommend using an `init.sql` file (executed automatically by Shaper on startup) to keep setup logic right in your Docker image.

#### Syntax
To make a task run on startup, include a query returning `'init'` tagged with `#schedule`:
```sql
SELECT 'init' AS "#schedule";
```

#### Initialization Rules
- **Execution Order**: Multiple init-tasks run in alphabetical order. Top-level tasks run before tasks inside sub-folders.

---

### Scheduled Tasks (Background Cron Jobs)
Scheduled tasks run automatically in the background at specified intervals or timestamps.

#### Syntax
The first SQL statement of the task defines the schedule by returning a single `INTERVAL` or `TIMESTAMP` tagged with `#schedule`.

#### Examples
- **Every 5 minutes**:
  ```sql
  SELECT INTERVAL '5 minutes' AS "#schedule";
  ```
- **Every day at 1:00 AM**:
  ```sql
  SELECT today() + INTERVAL '25h' AS "#schedule";
  ```
- **Every week on Monday at 1:00 AM**:
  ```sql
  SELECT date_trunc('week', now()) + INTERVAL '7days 1h' AS "#schedule";
  ```

### Non-Scheduled / Manual Tasks
- Skip the `#schedule` statement at the top. The task will only execute when triggered manually via the "Run" button in the Shaper UI.

---

## Common Use Cases & SQL Examples

### 1. Database Attachments & Secrets (`init.sql`)
The recommended way to attach external databases (such as Postgres or DuckLake) and configure credentials is by adding them to the project's `init.sql` file rather than using tasks. Shaper automatically runs `init.sql` on startup.

> [!TIP]
> Advise the user to define secrets using environment variables in `init.sql` rather than hardcoding credentials into task files.

#### Postgres Attachment Example (in `init.sql`)
Instruct the user to add the secret and attachment to `init.sql`:
```sql
CREATE OR REPLACE SECRET pg_secret (
  TYPE POSTGRES,
  HOST '${PG_HOST}',
  PORT 5432,
  DATABASE '${PG_DATABASE}',
  USER '${PG_USER}',
  PASSWORD '${PG_PASSWORD}'
);

-- Attach the database
ATTACH '' AS my_postgres (TYPE POSTGRES, SECRET pg_secret, READ_ONLY);
```

#### DuckLake Attachment Example (in `init.sql`)
Instruct the user to add the secret and attachment to `init.sql`:
```sql
CREATE OR REPLACE SECRET dl_secret (
  TYPE DUCKLAKE,
  METADATA_PATH 'ducklake:postgres:dbname=${LAKE_DB} host=${LAKE_HOST} user=${LAKE_USER} password=${LAKE_PASSWORD}'
);

ATTACH 'ducklake:dl_secret' AS my_ducklake;
```

Once attached via `init.sql`, tasks and dashboards can immediately query and write to `my_postgres` or `my_ducklake`.

---

### 2. Extension Installations
DuckDB core extensions are loaded automatically. Community extensions (such as `http_client`) can be installed and loaded in `init.sql` or within an init task:

```sql
SELECT 'init' AS "#schedule";

-- Install and load the HTTP client community extension
INSTALL http_client FROM community;
LOAD http_client;
```

---

### 3. Reusable Views with Comments
Use init tasks to create database views and add explanatory metadata comments for documentation and schema auto-discovery.

```sql
SELECT 'init' AS "#schedule";

-- Create the view
CREATE OR REPLACE VIEW active_users AS
SELECT
  user_id,
  email,
  last_login
FROM my_postgres.users
WHERE is_active = true;

-- Add comments for documentation
COMMENT ON VIEW active_users IS 'List of active users synchronized from Postgres';
COMMENT ON COLUMN active_users.user_id IS 'Primary key of the user';
COMMENT ON COLUMN active_users.email IS 'User primary email address';
```

---

### 4. Data Loading, Transformation, and Cleanup
Use scheduled tasks to load, transform, and clean up datasets.
> [!TIP]
> Avoid storing data in Shaper's internal DuckDB. Store and transform data directly in external storage systems, such as **DuckLake**.

```sql
SELECT INTERVAL '1 hour' AS "#schedule";

-- Perform transformations on external system
INSERT INTO my_ducklake.sales_summaries
SELECT
  date_trunc('day', order_date) AS sales_date,
  sum(amount) AS daily_amount
FROM my_postgres.orders
WHERE order_date >= today() - INTERVAL '1 day'
GROUP BY sales_date;
```

---

### 5. Task Automation (Egress and Webhooks)
Use scheduled tasks to export files to S3, synchronize data to transactional databases, or call external API endpoints using the `http_client` extension.

```sql
-- Run every Monday at 1:00 AM
SELECT date_trunc('week', now()) + INTERVAL '7days 1h' AS "#schedule";

-- 1. Automate backing up a table to S3
COPY (SELECT * FROM active_users) TO 's3://my-backups/users/active_users.csv' (FORMAT CSV, HEADER);

-- 2. Call external webhook notifying completion
SELECT http_post('https://api.example.com/v1/webhooks/sync-done', '{"event": "weekly_sync_completed"}');
```
