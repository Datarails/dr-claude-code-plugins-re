---
name: dr-profile
description: Profile Datarails Finance OS table fields — how is a field distributed? Per-field statistics over the table's whole history — ranges, approximate percentiles, null rates, cardinality interpretation, and range-outlier flags — no severity ranking, no period scope. The MCP tools return baseline aggregates (SUM/AVG/MIN/MAX/COUNT for numeric, distinct-value samples for categorical); this skill derives the statistics client-side. For severity-ranked data-quality findings scoped to the latest fiscal year, use the anomalies skill.
user-invocable: true
argument-hint: "<table_id> [--numeric] [--categorical] [--field <field_name>]"
---

# Datarails Table Profiling

Field-level statistics for Finance OS tables. The MCP profile tools are
thin — they return only the basic aggregates listed below. Everything
richer (percentiles, std dev, outlier flags, null rates, cardinality
interpretation) is computed by this skill, not the tool. State the
provenance of every number you present.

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

## Tool reality check

`profile_numeric_fields` / `profile_categorical_fields`: call the listed tool
if the connector lists it; else run it through `execute_operation` with
`params={"id": <table_id int>, "fields"?: ["<name or alias>"…]}`.

| Operation | What it returns |
|---|---|
| `profile_numeric_fields` | `SUM, AVG, MIN, MAX, COUNT` per numeric field. Through `execute_operation` the answer is labeled: `{"fields": {<field>: {"SUM", "AVG", "MIN", "MAX", "COUNT"}}}`. A listed companion tool may still relay the backend-native `DR_Values`/`col_keys`/`row_keys` layout with **no aggregator label attached to individual values** (see the reading rule in Step 2) |
| `profile_categorical_fields` | `{<field>: {"distinct_count", "sample_values"}}` — distinct count + 10 sample values per field (capped at 5 fields per call — pass an explicit `fields` list; **without one it defaults to upload/mapping metadata columns, not business dimensions**) |
| `start_aggregation_by_alias` / `…_by_id` (one call; `resume_token` if still running) | grouped totals; the only path to per-value frequencies and null counts |
| `start_distinct_values_by_alias` / `…_by_id` (one call; `resume_token` if still running; no `limit` — trim client-side) | the full distinct-value list for one field |

What the operations do NOT return: median, std dev, variance, percentiles,
mode, distribution shape, outlier flags, per-value frequency for
categorical fields, null counts. The skill derives these.

## Workflow

### Step 1: Verify Authentication

If any tool call fails with an authentication or connection error, guide
the user to connect via the Connectors UI ("+" → Connectors → Datarails →
Connect).

> **Aggregations and distinct values return in one call.** `start_aggregation_by_id`/`_by_alias` and `start_distinct_values_by_id`/`_by_alias` are long-running operations: `execute_operation` waits up to ~20 s and returns the result itself. If it answers `{"status": "running", "resume_token": "<t>"}`, call the same operation again with `params={"resume_token": "<t>"}` only — it is not an error, and large jobs may need several re-calls. An `invalid_params` error naming the token means start again without it. Call shapes:
> - `execute_operation(name="start_aggregation_by_alias", params={"alias": "<alias>", "body": {"dimensions": ["<field alias>"…], "metrics": [{"field": "<field alias>", "agg": "COUNT"}], "filters": [{"name": "<field alias>", "values": […]}]}})`
> - `execute_operation(name="start_aggregation_by_id", params={"id": "<table_id>", "body": {"dimensions": [<field_id>…], "metrics": [{"field_id": <id>, "agg": "COUNT"}], "filters": [{"field_id": <id>, "values": […]}]}})`
> - `execute_operation(name="start_distinct_values_by_alias", params={"alias": "<alias>", "field_alias": "<field alias>"})` / `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})` (ids as strings; no `limit`)

> **Truncated results.** Any data tool may return `{"data": [...], "truncated": true, "total_rows": N, "returned_rows": M, "guidance": "..."}` when the result exceeds the response size limit (~50 KB). The `data` prefix is **incomplete** — never compute totals, shares, or trends from it, and never present it as the full result. On aggregations `metadata.totals` is **unaffected by truncation** (computed across all groups, not just the returned prefix; a file answer carries them in top-level `totals`) — read grand totals from it instead of re-fetching. Narrow the query (fewer dimensions, more filters, fewer selected columns — or a business metric for a named KPI) and re-fetch **only when the rows themselves are needed** beyond the cap; with `metadata.totals` present, a grand total never requires a re-fetch or chunking by dimension — it is exact for every aggregation type, AVG and COUNT_UNIQUE included, so an AVG total is read directly (still one aggregation per field per call). A truncated response **without** `metadata.totals` cannot answer a grand-total question from its prefix: fall back to narrowing or chunking by dimension until the responses are complete, then sum those rows. Never total the prefix.

### Step 2: Resolve the table, then gather baseline aggregates

**If you already identified this table and its fields earlier in THIS
conversation, reuse them.** Discovery is cheap but not free.

1. Resolve the table. If you were handed a name/alias rather than a numeric
   id, run `execute_operation(name="list_data_models", params={})` first — each
   entry carries **both** the numeric `id` (for the by-id operations) and the
   `alias` (for the by-alias operations; empty when a table has no alias).
   **Prefer the alias path when an alias exists.**
2. Field schema. If the table has an alias,
   `execute_operation(name="list_aliased_fields", params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true})`
   (business-friendly aliases); otherwise
   `execute_operation(name="get_fields_by_id", params={"id": "<table_id>"})`
   (capture each field's numeric `id` — the by-id operations address fields by id).
3. `profile_numeric_fields` — the listed tool if present, else
   `execute_operation(name="profile_numeric_fields", params={"id": <table_id int>})`
   — per-field SUM/AVG/MIN/MAX/COUNT.

   **Reading the profiling response.** Through `execute_operation` the answer
   is labeled — `{"fields": {<field>: {"SUM", "AVG", "MIN", "MAX", "COUNT"}}}` —
   so read each statistic by its key. If instead (listed companion tool) the
   response is not a labeled per-field dict, it arrives in the backend-native aggregate layout
   (`DR_Values` / `col_keys` / `row_keys` arrays), with values possibly
   duplicated per stat and **no aggregator label attached to individual
   values**. Inspect the keys and map every value to its statistic via
   those keys before labeling anything. NEVER present a number as
   MIN/MAX/AVG/COUNT without confirming which key it belongs to —
   mislabeling here (e.g. calling a MAX an AVG) silently corrupts every
   downstream derivation. If the mapping is ambiguous, cross-check ONE
   field with a direct `start_aggregation_by_alias` / `…_by_id` operation
   (one call; `resume_token` if still running) — MIN and MAX in two separate calls (one
   aggregation per field per call) — and use that to anchor the
   interpretation before deriving outliers or ranges from it.

4. `profile_categorical_fields` — the listed tool if present, else
   `execute_operation(name="profile_categorical_fields", params={"id": <table_id int>, "fields": [...]})`.
   The answer is `{<field>: {"distinct_count", "sample_values"}}`. **Always pass an
   explicit `fields` list of business dimensions chosen from the field
   schema discovered in item 2** (account-hierarchy levels, scenario,
   entity/department-like fields, dates). Called without `fields`, the
   operation defaults to the table's upload/mapping **metadata** columns
   (tab/label/user/mapper-style bookkeeping fields) — profiling those
   tells the user nothing about their data. Never call it bare. The operation
   also silently drops fields beyond 5 per call. Use this to get distinct
   counts and sample values (10 per field).
5. For per-value frequency or null counts: the `start_aggregation_by_alias`
   (or `…_by_id`) operation grouping by the field (`body.dimensions`) with
   `COUNT` as the metric — one call; `resume_token` if still running.
6. For the full distinct-value list of a single field:
   `execute_operation(name="start_distinct_values_by_alias", params={"alias": "<alias>", "field_alias": "<field_alias>"})`
   (or `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})`)
   — one call; `resume_token` if still running; no `limit`, trim client-side.
   If a distinct call errors, fall back to sampling rows via the
   `get_data_by_alias` / `get_data_by_id` operation (small `limit`, project
   just that field with `field_names` / `field_ids`) and dedupe.

> **Alias coverage is per field, not per table.** A table having an alias does *not* mean its fields are aliased — real orgs often expose only a handful of aliased fields (e.g. ~5 of ~185 on a mapped financials table), and the load-bearing fields (`amount`, `scenario`, account groups, dates) are frequently *not* among them. Treat the alias/by-id choice **per field**: the `get_fields_by_id` operation (`params={"id": "<table_id>"}`) returns every field with its numeric `id` and its `alias` (empty if none). Address a field by alias (via the `*_by_alias` operations) when it has one, else by numeric `id` (via the `*_by_id` operations). By-id always works — never abandon the query because the aliased set is thin.

### Step 3: Derive richer stats client-side

**Range / outlier flags (numeric)**
- From the `profile_numeric_fields` call you have `MIN, MAX, AVG, COUNT` —
  **each read by its key** (labeled `{"fields": …}` answer) or mapped via the
  response keys (the reading rule in Step 2). Do not derive bands from an unmapped or ambiguous value.
- Approximate spread = `MAX - MIN`; flag values beyond
  `[AVG - spread, AVG + spread]` as out-of-band candidates. This is a
  coarse substitute for `|z| > 3` — true std dev is not available.
- **These are table-level data statistics, not financial figures.** The
  whole-history scan deliberately mixes all dates and all scenarios — it
  profiles the *data* (distribution, nulls, cardinality), and truncating the
  window would hide exactly the out-of-range values a profile exists to
  surface. Never present a profiled SUM/AVG as a P&L number (the reporting skills'
  period-scoping rule applies to financial reporting, and this output is
  labeled accordingly); when the user wants a business-meaningful statistic,
  re-run the aggregation with an explicit scenario + date-range filter and
  label that window.
- **These bands are computed over the table's WHOLE history (no period
  scope).** `/dr-anomalies` computes the same band scoped to the latest
  complete fiscal year, so the two will report different counts — label
  the window in the output.
- **Pooling scenarios widens the bands — say so, and offer to split.** On a
  table carrying plan and actuals rows together, `MAX - MIN` spans both, so
  the band is wider than any single scenario's and a real actuals outlier can
  fall inside it. State which scenarios the profile pooled (discover them via
  distinct values of the scenario-like field — never assume a name exists),
  and when the numbers matter, re-run per scenario by adding the scenario
  field as a grouping dimension or filtering to one value.
- To surface the specific flagged rows you can filter directly:
  `execute_operation(name="get_data_by_alias", params={"alias": "<alias>",
  "field_names": "a,b", "filters_array": [{"name": "<amount_alias>",
  "values": {"type": "advanced", "val": [{"condition": "gt", "value":
  "<upper_band>"}]}}]})` (or the by-id twin with `field_ids` and `field_id`
  filters, or an `or`-chained `lt` for the low tail). Advanced comparison
  filters are supported.
- For tighter bounds, run the `start_aggregation_by_alias` (or `…_by_id`)
  operation with the numeric field bucketed into deciles or sign×magnitude
  buckets (one call; `resume_token` if still running); the
  per-bucket row counts give a usable distribution shape.

**Percentiles (numeric)**
- Not returned by the profile operation. Approximate via the
  `start_aggregation_by_alias` (or `…_by_id`) operation with a sign×magnitude
  bucketing of the numeric field (one call; `resume_token` if still running);
  cumulative row counts across buckets give approximate P25/P50/P75/P95.
- If the user needs exact percentiles, say so honestly: the only way is to
  pull every value (`get_data_by_alias` / `get_data_by_id` operation, paging
  at ≤1000 rows/page), which is rarely the whole table.

**Null counts and rates**
- The `start_aggregation_by_alias` (or `…_by_id`) operation with the field
  as a dimension (one call; `resume_token` if still running) —
  surfaces the null/blank bucket alongside named values; divide its COUNT by
  the total to get the rate. (Or filter directly with an advanced `is null`
  condition.)

**Per-value frequencies (categorical)**
- `profile_categorical_fields` returns a sample of values but no
  counts. Get counts via the `start_aggregation_by_alias` (or `…_by_id`)
  operation grouped by the field (one call; `resume_token` if still running).

**Cardinality interpretation**
- Compute `distinct_count / total_rows`. Conventional bands:
  `< 0.001` very low, `< 0.05` low, `< 0.5` medium, `≥ 0.5` high.
  High cardinality on a column that should be a key (or that should
  be a dimension table) is worth flagging.

### Step 4: Present results

When showing derived statistics, annotate which tool call sourced the
inputs. Always be honest about which numbers are exact (returned by the
tool) versus approximated (computed by this skill from bucketed
aggregates).

## Arguments

| Argument | Description |
|----------|-------------|
| `<table_id>` | Required — the table to profile |
| `--numeric` | Profile only numeric fields |
| `--categorical` | Profile only categorical fields |
| `--field <name>` | Profile a specific field in depth |
| `--fields <a,b,c>` | Profile specific fields (comma-separated) |

## Example Interactions

(Illustrative — table ids, field names, and figures below are invented;
your org's tables, fields, and values will differ. Stat annotations like
`(tool: MIN, MAX)` are legitimate when read from the labeled
`{"fields": …}` answer, or after key-mapping a `DR_Values`/`col_keys`/`row_keys`
response per the reading rule in Step 2.)

**User: "/dr-profile 999901"**

The narrative below is the target presentation. Annotate every line with
its source so the user can re-derive it.

```
📊 Profile: GL Transactions (ID: 999901)

═══════════════════════════════════════════════════
📈 NUMERIC FIELDS (8 columns)  (from profile_numeric_fields)
═══════════════════════════════════════════════════

amount
├── Range: -1,250,000 to 8,750,000     (tool: MIN, MAX)
├── Mean: 45,231                        (tool: AVG)
├── Count: 125,432                      (tool: COUNT)
├── Null rate: derived from start_aggregation_by_alias
│   (body.dimensions=[amount], count null bucket / total) → 0%
├── Range-band outliers: 127 values outside [AVG±spread]
│   (skill heuristic, not z-score; std dev unavailable)
└── Decile bucketing: see start_aggregation_by_alias (amount, deciles)
    for an approximate distribution.

quantity
├── Range: 0 to 10,000                  (tool)
├── Mean: 125                           (tool)
├── Null rate: 0.98% (derived from aggregate)
└── Distribution: see start_aggregation_by_alias for buckets.

═══════════════════════════════════════════════════
📋 CATEGORICAL FIELDS (5 of 16 — tool caps at 5)
═══════════════════════════════════════════════════

account_code  (156 distinct, from profile_categorical_fields)
├── Sample values: 4000-100, 4000-200, 5100-300, ...
├── Frequencies: derived from start_aggregation_by_alias
│   Top: 4000-100 (10.0%), 4000-200 (6.6%), 5100-300 (6.3%)
└── Cardinality: 156 / 125,432 = 0.12% → LOW (skill interpretation)

department  (12 distinct)
├── Top: Sales (35%), Marketing (22%), Operations (18%)
├── Null rate: 0.71% (derived from aggregate)
└── Cardinality: VERY LOW (12 / 125,432 = 0.01%)

vendor_id  (45,231 distinct → HIGH CARDINALITY ⚠️)
├── Cardinality: 36% — likely a key or dimension reference.
├── Null rate: 1.87% (derived)
└── Recommendation (skill): consider whether vendor_id should be
    joined against a vendor master.

Note: profile_categorical_fields only returns 5 fields per call.
The remaining 11 categorical fields were not profiled in this run —
re-invoke with --fields a,b,c to cover them.
```

**User: "/dr-profile 999901 --numeric"**

```
📈 Numeric Profile: GL Transactions

Source: profile_numeric_fields(id=999901) for MIN/MAX/AVG/COUNT;
        start_aggregation_by_alias per field for null rates and
        decile distributions.

| Field     | Min    | Max     | Mean    | Count   | Null %  | Out-of-band |
|-----------|--------|---------|---------|---------|---------|-------------|
| amount    | -1.25M | 8.75M   | 45,231  | 125,432 | 0%      | 127 (skill) |
| quantity  | 0      | 10,000  | 125     | 124,198 | 0.98%   | 23 (skill)  |
| unit_cost | 0.01   | 15,000  | 89.50   | 125,432 | 0%      | 45 (skill)  |

"Out-of-band" uses the range heuristic, not std dev. For tighter
bounds on a specific field run /dr-profile 999901 --field <name>.
```

**User: "/dr-profile 999901 --field amount"**

```
📊 Field Profile: amount (GL Transactions)

Source: profile_numeric_fields(id=999901) +
        start_aggregation_by_alias (alias=<alias>,
        body.dimensions=[amount-bucket], COUNT)

Type: DECIMAL                          (schema)
Tool-provided stats:
├── Count: 125,432
├── Min: -1,250,000
├── Max: 8,750,000
├── Mean (AVG): 45,231.45
└── Sum: 5,672,541,330.00

Skill-derived (from bucketed aggregate):
├── Null rate: 0%
├── Approximate percentiles (sign × magnitude buckets):
│   P25 ≈ 5,000   P50 ≈ 12,500   P75 ≈ 35,000   P95 ≈ 250,000
├── Distribution: right-skewed (small values dominant, long
│   positive tail).
└── Range-band outliers: 127 values outside [AVG ± (MAX-MIN)].
    115 above, 12 below. This is a coarser flag than a true
    z-score test because std dev is not returned by the API.

💡 Recommendation: Investigate the 127 flagged transactions.
   Workflow:
   1. Fetch the flagged rows directly with an advanced comparison
      filter: execute_operation(name="get_data_by_alias", params={"alias":
      "<alias>", "field_names": "a,b", "filters_array": [{"name":
      "<amount_alias>", "values": {"type": "advanced", "val": [{"condition":
      "gt", "value": "<upper_band>"}]}}]}) (or the by-id twin; or-chain a
      `lt` for the low tail).
   2. Or bucket the field via start_aggregation_by_alias (group by
      sign and order-of-magnitude) to surface specific values, then hand
      them to /dr-query for deeper investigation.
```

## Data Quality Indicators

| Symbol | Meaning |
|--------|---------|
| ⚠️ | Potential issue requiring attention |
| ❌ | Data quality problem detected |
| ✅ | Field looks healthy |
| 📊 | Statistical insight (skill-derived) |

## Tips

- Profile before running `/dr-anomalies` so you understand the baseline.
- A high null rate (>5%) usually points to a data-collection problem.
- High cardinality on a non-key column may indicate a missing
  dimension table.
- "Out-of-band" flags from this skill are heuristic — verify against
  business rules before treating them as errors.
- Be explicit when answering: "MIN was returned by the tool;
  P25 is approximated from a bucketed aggregate."
- Never label a profiling number MIN/MAX/AVG/COUNT until you've read it
  by its key; when unsure, anchor with one aggregation cross-check
  (the `start_aggregation_by_*` operation; MIN and MAX in separate calls).
- Never call `profile_categorical_fields` without `fields` — the bare
  call profiles upload/mapping metadata columns, not business data.

## Related Skills

- `/dr-tables` — discover available tables and run the `start_aggregation_by_alias` operation
- `/dr-anomalies` — same client-side computation pattern, focused on
  data-quality findings
- `/dr-query` — fetch specific rows once you know the IDs
