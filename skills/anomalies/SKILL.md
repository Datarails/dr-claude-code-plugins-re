---
name: dr-anomalies
description: Detect data anomalies in one Datarails Finance OS table and answer IN CHAT — severity-ranked outliers, duplicates, missing/null rates, rare values — scoped to the latest complete fiscal year. Writes no file (use the anomalies-report skill for an Excel workbook; use the profile skill for unscoped whole-history statistics). The MCP profiling and aggregation tools return baseline aggregates only (raw rows come from the separate get_data_by_* calls); this skill computes the findings client-side.
user-invocable: true
argument-hint: "<table_id> [--severity critical|high|medium|low] [--type <anomaly_type>]"
---

# Datarails Anomaly Detection

Find data quality issues in Finance OS tables. The MCP server's
profile tools are deliberately thin — they return baseline
aggregates and nothing more. **This skill computes the actual findings
(outliers, severity, duplicate counts, null rates) by post-processing
those aggregates.** Be explicit about which numbers came from the tool
versus which the skill derived.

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

Before designing the analysis, read what each tool actually returns:

| Tool | What it returns | What it does NOT compute |
|---|---|---|
| `profile_numeric_fields` (listed tool if present, else operation) | `{"fields": {<field>: {"SUM", "AVG", "MIN", "MAX", "COUNT"}}}` — one labelled stat object per numeric field | median, std dev, percentiles, outlier flags, null counts |
| `profile_categorical_fields` (listed tool if present, else operation) | `{<field>: {"distinct_count", "sample_values"}}` — distinct count + 10 sample values per field (≤5 fields a call; **bare calls default to upload/mapping metadata columns — always pass `fields`**) | per-value frequency, null counts, uniqueness ratio |
| `start_aggregation_by_id` / `…_by_alias` operation (one call; resume_token if still running) | grouped totals in `data`, grand totals in `metadata.totals`, no row limit | anything not expressible as GROUP BY + aggregation |
| `get_data_by_id` / `…_by_alias` operation | raw rows (≤1000/page) in `data`, with value-list **and** advanced filters (`filters_array`) | — |

For severity, percentiles, std dev, z-scores, and most named anomaly
categories below — the skill computes them, not the tool. There is no
server-side anomaly tool; everything is derived here.

## Workflow

### Step 1: Verify Authentication

If any tool call fails with an authentication or connection error, guide
the user to connect via the Connectors UI ("+" → Connectors → Datarails →
Connect).

### Step 2: Gather baseline aggregates

1. `execute_operation(name="get_fields_by_id", params={"id": "<table_id>"})`
   — field ids, names, types. (If you only have a name/alias, resolve the
   table via the `list_data_models` operation first:
   `execute_operation(name="list_data_models", params={"name": "<name>"})`.)

> **Aggregations and distinct values — one call each.** Run `execute_operation(name="start_aggregation_by_id", params={"id": "<table_id>", "body": {"dimensions": [<field_id>…], "metrics": [{"field_id": <id>, "agg": "COUNT"}], "filters": [{"field_id": <id>, "values": […]}]}})` (alias form: `name="start_aggregation_by_alias"`, `params={"alias": "<alias>", "body": {"dimensions": ["<field alias>"…], "metrics": [{"field": "<field alias>", "agg": "COUNT"}], "filters": [{"name": "<field alias>", "values": […]}]}}`) and `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})` (alias form: `name="start_distinct_values_by_alias"`, `params={"alias": "<alias>", "field_alias": "<field alias>"}`). The operation waits up to ~20 s and returns the result itself. If it answers `{"status": "running", "resume_token": "<t>"}`, call the **same** operation again with `params={"resume_token": "<t>"}` only — not an error; large jobs may need several re-calls. An `invalid_params` error naming the token means start again without it. Distinct values take no `limit`; trim the returned list client-side if you need fewer.

> **Data-scope discovery — run before any aggregate (reuse anything already discovered this conversation).**
> 1. **Scenario domain.** Pull distinct values of the scenario field (the `start_distinct_values_by_alias`/`_by_id` operation — one call, resume_token if still running) — never assume a scenario name exists (`Budget` frequently doesn't; many orgs carry only `{Actuals, Forecast}`). For budget/plan questions, if no budget-like scenario exists, look for a planning-version-like field (alias/name matching `/plan|version|cycle|budget/i`) and use its versions as the plan side; if neither exists, say so and offer a comparison across the scenarios that do exist.
> 2. **Account grain.** Pull distinct values of each account-hierarchy level field (L0/L1/L2-like). Use the level whose values partition P&L flows into revenue/COGS/opex-like buckets — on many orgs the top level is the balance-sheet equation (ASSET/LIABILITY/EQUITY/INCOME) and P&L line items live one level deeper. For P&L work, scope to P&L flows and exclude balance-sheet buckets; never present asset/liability/equity totals as revenue or expenses.
> 3. **Period scope.** Discover the date field's range (distinct values of the reporting-month field, or MIN and MAX in two separate calls — one aggregation per field per call). Default every P&L question to the latest complete fiscal year (or trailing 12 closed months) — never an unscoped all-time total: financials tables are multi-year cumulative and mix balance-sheet stock with P&L flow. **Label every output with the period + scenario it covers.**
> 4. **Reading GROUP BY responses.** Each response returns **exactly one row per requested group** — no subtotal rows and no grand-total row mixed into the `data` list; grand totals arrive in `metadata.totals` beside the rows (`{"data": [...], "metadata": {"totals": {...}}}`), computed across **all** groups, not just the returned prefix. (A file answer — `"delivery": "file"` — carries its totals in a top-level `totals` instead.) **For a grand total, read `metadata.totals` — never sum the rows when the response carries `truncated: true`** (summing the returned prefix silently under-counts; dev repro: 474 of 31,455 rows summed to 21% of the true total). `metadata.totals` is **exact for every aggregation type** — SUM, COUNT, MIN, MAX, AVG and COUNT_UNIQUE included — so an AVG grand total may be read directly from it; no SUM ÷ COUNT workaround is needed. A field may still be aggregated at most once per request (one aggregation per field per call). `metadata.totals` is absent on dimension-less aggregations (the single returned row IS the total) and when no group matches (`data` may then hold one grand-total row) — only in those cases is a total read from the rows, and only from a complete (untruncated) response. Null groups arrive explicitly labeled `[null]` and are real groups; read null counts from that bucket. **Defensive filter:** keep only rows in which **every requested dimension key is present** — a roll-up row *omits* one or more keys entirely, whereas a genuine null is *present* with the value `[null]`. On a correct response this is a no-op; it guards against a stale cached response still carrying legacy subtotal and grand-total rows, each of which equals the whole total and would inflate any sum. When COUNT-ing rows per group, aggregate a different field than the GROUP BY dimension itself — a same-field COUNT of the grouped dimension can 500.
> 5. **Truncated results.** Any data operation may return `{"data": [...], "truncated": true, "total_rows": N, "returned_rows": M, "guidance": "..."}` when the result exceeds the response size limit (~50 KB). The `data` prefix is **incomplete** — never compute totals, shares, or trends from it, and never present it as the full result. On aggregations `metadata.totals` is **unaffected by truncation** (non-row keys survive; computed across all groups, not just the returned prefix) — read grand totals from it instead of re-fetching. Narrow the query (fewer dimensions, more filters, fewer selected columns — or a business metric for a named KPI) and re-fetch **only when the rows themselves are needed** beyond the cap; with `metadata.totals` present, a grand total of any aggregation type never requires a re-fetch or chunking by dimension. A truncated response **without** `metadata.totals` cannot answer a grand-total question from its prefix — narrow or chunk by dimension until the responses are complete, then sum those rows. Never total the prefix.

2. `profile_numeric_fields` — call the listed tool if present, else
   `execute_operation(name="profile_numeric_fields", params={"id": <table_id int>})`
   — SUM/AVG/MIN/MAX/COUNT per numeric field. **Reading the response:**
   it arrives as `{"fields": {<field>: {"SUM", "AVG", "MIN", "MAX",
   "COUNT"}}}` — each stat is labelled by its key. Read the keys you get;
   never present a number as MIN/MAX/AVG/COUNT without confirming its
   key. If a field's stats look implausible, cross-check ONE field with
   the `start_aggregation_by_id` operation (MIN and MAX in two separate
   calls — one aggregation per field per call; resume_token if still
   running) before deriving outlier bands.
3. `profile_categorical_fields` — call the listed tool if present, else
   `execute_operation(name="profile_categorical_fields", params={"id": <table_id int>, "fields": [...]})`
   — pass an **explicit `fields` list of business dimensions from the
   discovered schema** (account levels, scenario, entity/department-like,
   date). Omitting `fields` profiles the table's upload/mapping metadata
   columns (tab/label/user/mapper-style bookkeeping fields) instead of
   business data — never call it bare. It takes at most 5 fields a call
   and answers `{<field>: {"distinct_count", "sample_values"}}` (10
   samples each). Use this to plan rare-value checks; the actual
   per-value counts come from step 4.
4. For each candidate-key or category field: the `start_aggregation_by_id`
   operation with that field id as the dimension and `COUNT` of a
   **different** dense field — e.g. the discovered amount field — as the
   metric: `execute_operation(name="start_aggregation_by_id", params={"id": "<table_id>", "body": {"dimensions": [<field_id>], "metrics": [{"field_id": <amount_field_id>, "agg": "COUNT"}]}})`
   (one call; on `status: running` re-call with `{"resume_token": …}`).
   Never COUNT the same field you group by — that pattern can return a 500.
   This is the only way to get per-value frequencies and null counts.

### Step 3: Compute findings client-side

**First, normalize each GROUP BY response once.** Build a `valid_rows`
collection by keeping only rows in which **every requested dimension key is
present** (data-scope preamble, item 4), preserving genuine `[null]` values —
those are real groups. On a correct response this keeps everything; during the
stale-cache window it drops legacy roll-up rows that would otherwise inflate
the missing-value denominator, always satisfy `COUNT > 1` for duplicate
detection, and shift rare-category thresholds. **Every recipe below runs on
`valid_rows`,** and the total-rows denominator reads from the response's
`metadata.totals` COUNT when present (exact even under truncation); when
`metadata.totals` is absent, it is the sum of `valid_rows` group counts from
a complete response.

For each anomaly category, apply the recipe below to the aggregates from
step 2. Scope every aggregate to the period from the data-scope preamble
(latest complete fiscal year or trailing 12 closed months by default) —
an all-time baseline mixes years and balance-sheet stock with P&L flow,
which pollutes AVG bands and frequency thresholds. Label each finding
with the period + scenario it covers.

**Range outliers (numeric fields)**
- From `profile_numeric_fields`: per field you have `MIN, MAX, AVG, COUNT` —
  read by key per the reading rule in step 2; never derive a band from a
  value whose statistic you haven't confirmed.
- Approximate spread = `(MAX - MIN)`; flag values outside
  `[AVG - k*spread/2, AVG + k*spread/2]` for `k ≈ 2`. This is a
  coarser substitute for the `|z| > 3` rule (true std dev isn't
  available).
- To surface specific rows you can now filter directly:
  `execute_operation(name="get_data_by_id", params={"id": <table_id int>,
  "field_ids": "<id1>,<id2>", "filters_array": [{"field_id": <amount_id>,
  "values": {"type": "advanced", "val": [{"condition": "gt", "value":
  "<upper_band>"}]}}], "limit": 1000})` (or an `or`-chained `lt` for the low
  tail; rows arrive in `data`). Advanced
  comparison filters are supported — no need for bucketed aggregation just to
  find the rows.
- Severity heuristic: ≥100 rows or ≥1% of total outside the band →
  HIGH; ≥1000 rows or ≥10% → CRITICAL; otherwise MEDIUM.

**Missing values**
- From the `start_aggregation_by_id` GROUP BY result, the null group
  arrives explicitly labeled `[null]` — read the null count from that
  bucket only. The response carries **one row per group and no total
  row in the data** — the total-rows denominator is the `metadata.totals`
  COUNT when present (exact even under truncation), else the **sum of all
  group counts** (including `[null]`) from a complete response — counting a
  legacy total row as one inflates null rates toward 100% and fakes a giant
  duplicate.
  Null rate = `[null]` bucket count ÷ that denominator. (Or filter
  directly with an advanced `is null` condition.)
- Severity heuristic: ≥10% null on a non-nullable field → CRITICAL;
  ≥1% → HIGH; <1% → LOW.

**Duplicates**
- Pick a candidate composite key (e.g. `[transaction_id]` or
  `[amount, vendor, posting_date]`). Run the `start_aggregation_by_id`
  operation grouping by those field ids (`"body": {"dimensions": [<id>…]}`),
  with `COUNT` of a **different** dense field (e.g. the discovered amount
  field) as the metric — one call; on `status: running` re-call with
  `{"resume_token": …}` — never COUNT a field
  that is also a GROUP BY dimension. Client-side, filter groups where
  `COUNT > 1`.
- Severity heuristic: any duplicate of a primary-key field →
  CRITICAL; duplicates on a composite key → HIGH; near-duplicates
  (suspicious but plausible) → MEDIUM.

**Rare categorical values**
- From the per-field GROUP BY result, flag values whose frequency is
  below a small absolute threshold (e.g. `< 10` rows) or below
  `0.01%` of total rows (denominator = the `metadata.totals` COUNT when
  present, else the **sum of all group counts** from a complete response,
  computed client-side). These are often typos, test data, or
  stale enums.
- Severity heuristic: usually LOW or MEDIUM unless the field is a
  required dimension.

**Future-dated or implausible dates**
- Filter the date field directly with an advanced range condition
  (`total_range` with epoch-second strings), or add the date field to
  `body.dimensions` in the `start_aggregation_by_id` operation (one call;
  resume_token if still running) and inspect the
  buckets for values beyond today or before a plausible earliest date.

**Out of scope for this skill**
- Referential integrity (would require joining tables, which the
  Finance OS API doesn't expose).
- Per-character data hygiene (trailing whitespace, casing) —
  requires raw-row scanning, which is capped at 1000 rows/page.

### Step 4: Present findings

Organize the computed findings by severity:
- 🔴 **CRITICAL** — Requires immediate attention
- 🟠 **HIGH** — Should be addressed soon
- 🟡 **MEDIUM** — Worth investigating
- 🟢 **LOW** — Minor issues or informational

Always state which aggregates the finding was derived from so the user
can re-derive it manually if they want.

## Arguments

| Argument | Description |
|----------|-------------|
| `<table_id>` | Required — the table to analyze |
| `--severity <level>` | Filter results to a specific severity bucket |
| `--type <type>` | Filter to a specific anomaly category (see list below) |

## Anomaly categories handled

| Type | How the skill computes it |
|------|---------------------------|
| `outliers` | Range heuristic on `profile_numeric_fields` MIN/MAX/AVG (read by key from `fields.<field>`) |
| `missing` | `[null]` bucket from a `start_aggregation_by_id` operation GROUP BY ÷ total-rows denominator (`metadata.totals` COUNT when present, else summed group counts) |
| `duplicates` | `start_aggregation_by_id` operation GROUP BY candidate key + COUNT of a different dense field, filter COUNT > 1 |
| `rare-category` | `start_aggregation_by_id` operation GROUP BY field + filter COUNT < threshold |
| `temporal` | Aggregate by date dimension (or advanced date filter) + inspect for future/past-bound values |

## Example Interaction

**User: "/dr-anomalies 999999"**

The skill's response should look like this (illustrative — the table
name, id, fields, and figures below are invented; your org's will
differ) — but every number in it is something **the skill computed**
from the baseline aggregates, not a server-returned finding:

```
🔍 Anomaly Detection: GL Transactions (ID: 999999)
═══════════════════════════════════════════════════════════

Scope: FY2024 (latest complete year) | Scenario: Actuals
Scanned 125,000 records | Computed 47 findings

🔴 CRITICAL (3 findings)
───────────────────────────────────────────────────────────

1. DUPLICATE TRANSACTIONS
   • Derived from: aggregate(group_by=[transaction_id], COUNT(amount))
   • 23 transaction_id values appear ≥2 times
   • Examples: [45231×2, 67892×2, 89234×2, ...]

   💡 Recommendation: Review for accidental double-entry.

2. FUTURE-DATED TRANSACTIONS
   • Derived from: aggregate(group_by=[posting_date], COUNT(amount))
   • 5 buckets fall after today (max: 2024-12-31)
   • Fetch the affected rows with an advanced date filter on
     posting_date if needed.

3. HIGH NULL RATE: vendor_name
   • Derived from: aggregate(group_by=[vendor_name], COUNT(amount)) →
     [null] bucket ÷ total-rows denominator (metadata.totals COUNT)
   • 2,500 records (2.0%) have a null vendor_name while vendor_id
     is populated.

🟠 HIGH (12 findings)
───────────────────────────────────────────────────────────

4. AMOUNT RANGE OUTLIERS
   • Derived from: profile_numeric_fields(amount), stats read by key
     from fields.amount:
     MIN=-1,250,000  AVG=40,000  MAX=8,750,000  COUNT=125,000
   • Coarse band [AVG - (MAX-MIN), AVG + (MAX-MIN)]:
     115 rows above the band, 12 below.
   • Note: this is a range heuristic — true z-scores are not
     available because std dev isn't returned by the tool.

...

═══════════════════════════════════════════════════════════
📊 SUMMARY
═══════════════════════════════════════════════════════════

| Severity | Count | Action                    |
|----------|-------|---------------------------|
| Critical | 3     | Investigate immediately   |
| High     | 12    | Address this week         |
| Medium   | 18    | Plan for remediation      |
| Low      | 14    | Fix during maintenance    |

Data Quality Score: derived (computed from finding counts, not from
the MCP server).
```

## Investigation Workflow

1. **Review the computed findings** — every number traces back to a
   specific tool call; show that call when asked.
2. **Surface specific rows** — for outliers/duplicates, fetch them
   directly with the `get_data_by_id` operation (`filters_array` with
   advanced conditions), or aggregate with
   bucketed dimensions to get IDs and pass them to `/dr-query`.
3. **Verify business rules** — some "anomalies" are valid by
   policy.
4. **Document decisions** — note which findings are false positives.
5. **Create a remediation plan** — prioritize by severity.

## Related Skills

- `/dr-profile` — field statistics (same client-side computation pattern)
- `/dr-query` — fetch specific rows once you know the IDs
- `/dr-tables` — schema discovery + `start_aggregation_by_id` operation source
