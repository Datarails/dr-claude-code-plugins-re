---
name: dr-query
description: Query Datarails Finance OS tables with filters. Fetch specific records or page through rows for investigation. The filter API supports value-list AND advanced operators — comparisons, ranges, text matching, null checks, and date ranges all work.
user-invocable: true
argument-hint: "<table or alias> [filter_expression] [--sample] [--limit N]"
---

# Datarails Data Query

Query Finance OS tables — fetch records by filter, sample rows, or page through
data. The filter API supports both value-list and advanced (comparison / range /
text / null / date-range) operators, so most questions can be answered with a
single `get_data_by_*` operation call.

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

If any tool call fails with an authentication or connection error, guide
the user to connect via the Connectors UI ("+" → Connectors → Datarails →
Connect).

### Step 2: Resolve the table and its fields

`execute_operation(name="list_data_models", params={})` to find the table by
name or alias. **Prefer the alias path** when the table has an alias:
`execute_operation(name="list_aliased_fields", params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true})`
gives friendly field names and you query with the `get_data_by_alias` operation.
Otherwise `execute_operation(name="get_fields_by_id", params={"id": "<table_id>"})`
gives numeric field ids and you query with the `get_data_by_id` operation
(`field_ids` and `filters_array` are field-id based). Always select only the
columns you need (`field_ids` / `field_names`, comma-separated text) — raw
tables can be hundreds of columns wide in some orgs.

> **Alias coverage is per field, not per table.** A table having an alias does *not* mean its fields are aliased — real orgs often expose only a handful of aliased fields (e.g. ~5 of ~185 on a mapped financials table), and the load-bearing fields (`amount`, `scenario`, account groups, dates) are frequently *not* among them. Treat the alias/by-id choice **per field**: the `get_fields_by_id` operation (`params={"id": "<table_id>"}`) returns every field with its numeric `id` and its `alias` (empty if none). Address a field by alias (via the `*_by_alias` operations) when it has one, else by numeric `id` (via the `*_by_id` operations). By-id always works — never abandon the query because the aliased set is thin.

> **Aggregations and distinct values return in one call.** `start_aggregation_by_id`/`_by_alias` and `start_distinct_values_by_id`/`_by_alias` are long-running operations: `execute_operation` waits up to ~20 s and returns the result itself. If it answers `{"status": "running", "resume_token": "<t>"}`, call the same operation again with `params={"resume_token": "<t>"}` only — it is not an error, and large jobs may need several re-calls. An `invalid_params` error naming the token means start again without it. Distinct values have no `limit` parameter — trim the list client-side if needed.

### Step 3: Pick the right operation

- **Sample / quick look** → the `get_data_by_alias` / `get_data_by_id` operation
  with a small `limit` (e.g. 20) and no filters.
- **Filtered records** → `get_data_by_alias` / `get_data_by_id` with
  `filters_array` (≤1000 rows/page; use `offset` to page; pass
  `"include_total_count": false` after page 1).
- **Totals / grouped** → `start_aggregation_by_alias`
  (`params={"alias": "<alias>", "body": {"dimensions": ["<field alias>"…], "metrics": [{"field": "<field alias>", "agg": "SUM"}], "filters": [{"name": "<field alias>", "values": […]}]}}`)
  / `start_aggregation_by_id`
  (`params={"id": "<table_id>", "body": {"dimensions": [<field_id>…], "metrics": [{"field_id": <id>, "agg": "SUM"}], "filters": [{"field_id": <id>, "values": […]}]}}`)
  — no row cap; one call returns the result (on `status: running`, re-call with
  `{"resume_token": …}`). Use this when you want a sum/count rather than
  individual rows.

### Step 4: Execute and Present

Format results as a readable table. Highlight any notable patterns. If a result
is empty, say so plainly (it may be a too-narrow filter, not missing data). If a
response carries `"truncated": true`, the returned rows are an incomplete
prefix — never present the prefix as complete, and **never sum it** (summing a
truncated prefix silently under-counts). For a grand total, read
`metadata.totals` beside the rows (`{"data": [...], "metadata": {"totals": {...}}}`;
a file answer, `"delivery": "file"`, carries them in top-level `totals`) — it is
computed across all groups, not just the returned prefix, so truncation does
not affect it, and it is **exact for every aggregation type**, AVG and
COUNT_UNIQUE included, so read an AVG total there directly. A field may still
be aggregated at most once per request (one aggregation per field per call).
`metadata.totals` is absent on dimension-less aggregations (the single row IS
the total), and with no matching group `data` may hold one grand-total row and
no `metadata.totals`. Narrow the query per
the `guidance` (more filters / fewer columns / lower limit+offset paging) and
re-fetch **only when the rows themselves are needed** beyond the cap — with one
exception: a truncated response **without** `metadata.totals` cannot answer a
grand-total request from its prefix. Narrow or chunk by dimension until
complete and sum those rows; never total the prefix.

## Arguments

| Argument | Description |
|----------|-------------|
| `<table or alias>` | Required — the table id or alias to query |
| `[filter]` | Filter expression (see syntax below) |
| `--sample` | Fetch a small unfiltered page (default 20 rows) |
| `--limit N` | Limit results (max 1000 per page; use offset to page further) |

## Filter syntax

A filter is a list of per-field objects — passed as `filters_array` to the
`get_data_by_*` operations (a list is accepted) and as `body.filters` to the
`start_aggregation_by_*` operations. Address the field by **alias** (`name`)
for the by-alias operations, or by numeric **field id** (`field_id`) for the by-id
operations. Filter values are strings (numbers are converted for you; booleans
and nulls are refused — read the field's distinct values and pass the exact
string). Two forms:

**Value list** — match any of the listed values (set membership / IN):
```json
{"name": "payment_status", "values": ["Paid", "Pending"]}
```
Set `"is_excluded": true` to exclude the listed values (NOT IN).

**Advanced** — a condition tree for comparisons, ranges, text matching, and null:
```json
{"name": "amount", "values": {"type": "advanced", "val": [
    {"condition": "gte", "value": "1000"},
    {"condition": "lt",  "value": "5000", "operator": "and"}
]}}
```

Each `val` entry is `{condition, value, operator?}`:
- **condition**: `equals`, `dn_equals` (does not equal), `contains`,
  `dn_contains`, `bw` (begins with), `ew` (ends with), `gt`, `gte`, `lt`, `lte`,
  `in`, `range` (exclusive between), `total_range` (inclusive between), `is null`.
- **value**: a string for scalar conditions; a list of strings for `in`; a
  two-item `[from, to]` list for `range`/`total_range`. Numbers and dates are
  passed as strings (dates as epoch seconds, e.g. `"1750000000"`); the backend
  casts per field. For `is null`, set `value` to `""`.
- **operator**: how this condition chains with the previous one — `and` (default)
  or `or` to start an alternative branch.

`is_excluded` applies to value lists only, not advanced filters.

### Common patterns (all natively supported now)

- **Numeric range:** advanced `total_range` on the amount field, e.g.
  `{"condition": "total_range", "value": ["1000", "5000"]}`.
- **Comparison:** advanced `gt`/`gte`/`lt`/`lte` (e.g. amount over 100000).
- **Substring match:** advanced `contains` / `bw` / `ew` (e.g. account name
  contains "adj"). No need to pre-fetch distinct values.
- **Null check:** advanced `is null` (with `value: ""`).
- **Date range:** advanced `total_range` on the date field with epoch-second
  strings — date filters are accepted (no longer rejected as epoch ints). You can
  still add the date as an aggregation dimension and filter client-side if you
  prefer.

## Example Interactions

(Illustrative — `financials` and the field names below stand in for whatever
alias and field aliases Step 2 discovered in your org; your org's names and
values will differ.)

**User: "/dr-query financials --sample"**
```
📋 Sample: financials (20 rows)

| account_code | amount    | reporting_date | department |
|--------------|-----------|----------------|------------|
| 4000-100     | 12,500.00 | 2024-01-15     | Sales      |
| 5100-200     | -3,200.00 | 2024-01-14     | Operations |
...
```

**User: "/dr-query financials department = 'Sales'"**
```
execute_operation(name="get_data_by_alias", params={"alias": "financials",
  "field_names": "account_code,amount,department",
  "filters_array": [{"name": "department", "values": ["Sales"]}], "limit": 100})
```

**User: "/dr-query financials amount > 100000"**
```
execute_operation(name="get_data_by_alias", params={"alias": "financials",
  "field_names": "account_code,amount,department",
  "filters_array": [{"name": "amount", "values": {"type": "advanced",
    "val": [{"condition": "gt", "value": "100000"}]}}], "limit": 100})
```

## Limits

| Method | Max Rows | Use Case |
|--------|----------|----------|
| `get_data_by_alias` / `get_data_by_id` | 1000/page (use `offset`) | Row-level records, samples, filtered queries |
| `start_aggregation_by_alias` / `start_aggregation_by_id` (one call; `resume_token` if still running) | none | Totals, grouped breakdowns (no row cap) |

## Tips

- Start with a small unfiltered page to learn the data shape and field names.
- If you need a total rather than rows, use the aggregation operations — no row cap.
- If you need more than a few hundred rows of raw data, that's usually a signal
  you want aggregation, not extraction.

## Related Skills

- `/dr-tables` — discover tables / fields and aggregate totals (no row cap).
- `/dr-anomalies` — find issues to investigate (computes findings client-side
  from baseline aggregates).
- `/dr-profile` — field-level statistics.
