---
name: dr-tables
description: List and explore Datarails Finance OS tables — discover what data is available and view one table's SCHEMA (fields, types, distinct values of a field) to understand its structure. For per-field STATISTICS (ranges, percentiles, null rates, cardinality) use the profile skill. Works with or without an open workbook — in Excel, "list my Datarails tables/models/fields" still routes HERE via the MCP connector (the Excel bridge's agent.list_functions lists workbook widgets, not org tables).
user-invocable: true
argument-hint: "[table_id] [--schema] [--field <field_name>]"
---

# Datarails Table Discovery

Explore Finance OS tables - list available tables, view schemas, and understand data structure.

## Calling Datarails — discovery mode

This organization reaches Datarails through two tools: `search_operations` and
`execute_operation` (plus `get_workflow_guide` and `get_connector_status`, which
you call directly). Match tools by bare name; the server prefix varies by
surface. Every step below names an **operation**: run it as
`execute_operation(name="<operation>", params={...})` with the params shown.
The params are the operation's `input_schema` keys, not the old tool
arguments — table id is `id`, SDK request bodies go in `body`. If a call
answers `invalid_params`, fix it from the `input_schema` in the error and retry
once; if you need an operation not named here, find it with
`search_operations("<plain words>")`.

- **Aggregations and distinct values return their result in the same call.**
  `start_aggregation_by_*` / `start_distinct_values_by_*` wait up to ~20 s. If
  the answer is `{"status": "running", "resume_token": …}`, call the same
  operation again with `params={"resume_token": "<token>"}` only. There is no
  handle and no `get_*_result_*` step.
- **Read the answer's own keys.** Rows are in `data`; aggregation grand totals
  are in `metadata.totals` (exact for every aggregation type); a file answer
  (`"delivery": "file"`) has the CSV link in `file` and totals in `totals`. A
  `truncated: true` answer is an incomplete prefix — never total it.
- **Business metrics:** always send `aggregation_period` (the operation
  defaults to `day`). A `semantic_layer_not_enabled` error means fall back to
  table aggregation.
- **Filter values are strings**; dates filter only with the advanced
  `total_range` form, epoch seconds as strings.

## Workflow

### Step 1: Verify Authentication

If any Datarails tool call fails with an authentication or connection error, tell the user to click the **"+"** button next to the prompt, select **Connectors**, find **Datarails**, and click **Connect**. Then STOP.

### Step 2: Handle Request

**List all tables (no arguments):**
- Run `execute_operation(name="list_data_models", params={})`
- Each entry carries both a numeric `id` and an `alias` (empty when the table has
  no business alias) — note both, they drive which schema/field operations to use next
- Present tables in a formatted list with IDs, aliases, and names
- Group by category if available

**View specific table (with table_id):**
- If the table has an alias, run
  `execute_operation(name="list_aliased_fields", params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true})`
  (business-friendly field aliases); otherwise run
  `execute_operation(name="get_fields_by_id", params={"id": "<table_id>"})` (capture each field's numeric `id`)
- For a quick data overview, run `profile_numeric_fields` (SUM/AVG/MIN/MAX/COUNT per
  numeric field) and `profile_categorical_fields` (distinct count + 10 sample values per
  field). Call each as the listed tool if the connector lists it; else
  `execute_operation(name="profile_numeric_fields", params={"id": <table_id int>})` and
  `execute_operation(name="profile_categorical_fields", params={"id": <table_id int>, "fields": [...]})`.
  Answers: numeric `{"fields": {<field>: {"SUM", "AVG", "MIN", "MAX", "COUNT"}}}`;
  categorical `{<field>: {"distinct_count", "sample_values"}}`.
  For the categorical profile **always pass an explicit `fields` list of business dimensions taken
  from the schema just fetched** (account-hierarchy levels, scenario, entity/department-like,
  dates); called bare it profiles upload/mapping metadata columns, not business
  data. It caps at **5 fields per call and silently drops the rest** — an explicit
  list longer than 5 is still truncated, so batch into calls of ≤5 and merge the results
  before presenting them as the table's overview
- Present schema in a readable table format

> **Alias coverage is per field, not per table.** A table having an alias does *not* mean its fields are aliased — real orgs often expose only a handful of aliased fields (e.g. ~5 of ~185 on a mapped financials table), and the load-bearing fields (`amount`, `scenario`, account groups, dates) are frequently *not* among them. Treat the alias/by-id choice **per field**: the `get_fields_by_id` operation (`params={"id": "<table_id>"}`) returns every field with its numeric `id` and its `alias` (empty if none). Address a field by alias (via the `*_by_alias` operations) when it has one, else by numeric `id` (via the `*_by_id` operations). By-id always works — never abandon the query because the aliased set is thin.

> **Aggregations and distinct values return in one call.** `start_aggregation_by_id`/`_by_alias` and `start_distinct_values_by_id`/`_by_alias` are long-running operations: `execute_operation` waits up to ~20 s and returns the result itself. If it answers `{"status": "running", "resume_token": "<t>"}`, call the same operation again with `params={"resume_token": "<t>"}` only — it is not an error, and large jobs may need several re-calls. An `invalid_params` error naming the token means start again without it. Distinct values have no `limit` parameter — trim the list client-side if needed.

**Explore field values (with --field):**
- Run `execute_operation(name="start_distinct_values_by_alias", params={"alias": "<alias>", "field_alias": "<field alias>"})`
  (aliased field) or
  `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})`
  (by-id fallback; both ids as strings)
- On `status: running`, re-call with `{"resume_token": …}` (see above); trim the
  value list client-side if it is long
- Show unique values with counts
- Useful for understanding categorical data
- If a distinct-values call errors, fall back to sampling rows and dedupe client-side
- On `"truncated": true` in any data response, the returned rows are an
  incomplete prefix — never present the prefix as complete or sum it for a
  total. Aggregation responses carry exact grand totals in `metadata.totals`
  (computed across all groups, not just the returned prefix, so it survives
  truncation; exact for every aggregation type, AVG and COUNT_UNIQUE included;
  a file answer carries them in top-level `totals`) — read the
  total there; if a truncated aggregation lacks `metadata.totals`,
  narrow or chunk until complete rather than totaling the prefix;
  narrow the query per the `guidance` (more filters / fewer
  columns / lower limit+offset paging) and re-fetch only when the rows
  themselves are needed

## Arguments

| Argument | Description |
|----------|-------------|
| (none) | List all available tables |
| `<table_id>` | Show schema and summary for specific table |
| `--schema` | Show detailed schema (columns, types, constraints) |
| `--field <name>` | Show distinct values for a specific field |

## Example Interactions

(Illustrative — table ids, names, and values below are invented;
your org's tables and fields will differ.)

**User: "/dr-tables"**
```
📊 Finance OS Tables

| ID     | Name                    | Alias      |
|--------|-------------------------|------------|
| 999901 | GL Transactions         | financials |
| 999902 | Budget Data             | —          |
| 999903 | Vendor Master           | —          |
...
```

**User: "/dr-tables 999901"**
```
📋 Table: GL Transactions (ID: 999901)

Fields: 24 (from the schema call — row counts are not available from any tool; never invent one)

Schema:
| Column          | Type      | Nullable | Description          |
|-----------------|-----------|----------|----------------------|
| transaction_id  | INTEGER   | No       | Primary key          |
| account_code    | VARCHAR   | No       | GL account number    |
| amount          | DECIMAL   | No       | Transaction amount   |
| posting_date    | DATE      | No       | Date posted          |
...
```

**User: "/dr-tables 999901 --field account_code"**
```
🔍 Distinct Values: account_code (Table 999901)

Found 156 unique values:

| Value      | Count  | % of Total |
|------------|--------|------------|
| 4000-100   | 12,543 | 10.0%      |
| 4000-200   | 8,291  | 6.6%       |
| 5100-300   | 7,892  | 6.3%       |
...
```

## Tips

- Use this skill first when starting analysis to understand available data
- Table IDs (and aliases) are needed for other skills like `/dr-profile` and `/dr-anomalies`
- Check distinct values to understand categorical field cardinality
- The numeric/categorical field profiles give a quick data quality overview
## Related Skills

- Connect via Connectors UI
- `/dr-profile` - Deep profiling of numeric and categorical fields
- `/dr-anomalies` - Detect data quality issues
- `/dr-query` - Query specific records
