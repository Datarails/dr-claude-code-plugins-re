---
name: dr-expense-analysis
description: Top expense categories, monthly expense trends, and concentration analysis from real aggregated data. Self-contained — discovers the client's financials table and fields itself, no profile or setup step required.
user-invocable: true
allowed-tools:
  - Read
argument-hint: "[--scenario <name>] [--year <YYYY>] [--breakdown <l1|l2>]"
---

# Expense Analysis

Where the money is going — top expense categories with complete
totals (not sample estimates), monthly trend, and concentration
analysis. Built on the `start_aggregation_by_alias` operation (or its
by-id twin `start_aggregation_by_id`), which has no row cap.

This skill is **self-contained**: it discovers the client's financials
table and field names itself (Step 2). It does not depend on
a saved profile, a learn step, or any prior setup — every Datarails
environment names its table and fields differently, so discovery
happens inline, once per conversation.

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

If a tool call fails with auth or connection error, tell the user to
connect via Connectors UI ("+" → Connectors → Datarails → Connect),
then stop.

### Step 2: Discover the financials table and its fields

**If you already discovered these earlier in THIS conversation, reuse
them — skip to the next step.** Discovery is cheap but not free; do it
once per conversation, then carry the values forward.

1. `execute_operation(name="list_data_models", params={})`. Pick the financials table: the one whose name
   (or alias) matches `/financial|cube|p&?l|ledger|gl/i`; if none match,
   the largest by row count. Note **both** its numeric `id` and its
   `alias` (the alias may be empty). **Prefer the alias path when an
   alias exists** — friendlier field names, far fewer tokens.

2. Fields. If the table has an alias,
   `execute_operation(name="list_aliased_fields", params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true})`;
   otherwise `execute_operation(name="get_fields_by_id", params={"id": "<financials_table_id>"})`
   (capture each field's numeric `id` — the by-id operations address
   fields by id). Bind
   these by case-insensitive match on the field alias/name (respecting
   the noted type):
   - `<amount_field>`       — numeric: `^amount$` → `transaction_amount` → `value`
   - `<scenario_field>`     — categorical: `^scenario$` → `^version$`
   - `<date_field>`         — date/timestamp: `reporting_date` → `posting_date` → `^date$`
   - `<account_level_fields>` — categorical, one per hierarchy level:
     `dr_acc_l\d` → `account_l\d` → `account group l\d` → `account_group_l\d` (collect every
     level you find — L0/L1/L2-like; the working grain among them is
     picked in item 3, and the next level down serves as breakdown
     depth)

> **Alias coverage is per field, not per table.** A table having an alias does *not* mean its fields are aliased — real orgs often expose only a handful of aliased fields (e.g. ~5 of ~185 on a mapped financials table), and the load-bearing fields (`amount`, `scenario`, account groups, dates) are frequently *not* among them. Treat the alias/by-id choice **per field**: the `get_fields_by_id` operation (`params={"id": "<table_id>"}`) returns every field with its numeric `id` and its `alias` (empty if none). Address a field by alias (via the `*_by_alias` operations) when it has one, else by numeric `id` (via the `*_by_id` operations). By-id always works — never abandon the query because the aliased set is thin.

   If `<amount_field>` or `<scenario_field>` has no clear match, ask the
   user which field to use, then continue.

3. Find the expense-side account values — **at the right grain** (see
   the data-scope preamble below, item 2). Pull distinct values of each
   account-hierarchy level field:
   `execute_operation(name="start_distinct_values_by_alias", params={"alias": "<alias>", "field_alias": "<account_field>"})`
   (or `execute_operation(name="start_distinct_values_by_id", params={"id": "<id>", "field_id": "<account_field_id>"})`)
   — one call; on `status: running` resume with the `resume_token`
   (long-running pattern below). If a distinct call errors, fall back to
   `execute_operation(name="get_data_by_alias", params={"alias": "<alias>", "field_names": "<account_field>", "limit": 1000})`
   (or the by-id twin, `get_data_by_id` with `"id": <id int>` and
   `"field_ids": "<account_field_id>"`) and collect the distinct values. Pick the level whose values partition
   P&L flows into revenue/COGS/opex-like buckets — on many orgs the
   top level is the balance-sheet equation and the P&L line items live
   one level deeper. Call the chosen level `<expense_grain_field>` and
   the next level down (if any) `<expense_detail_field>`. At that
   grain, bind over the DISCOVERED values:
   - `<expense_values>` ← every P&L bucket matching
     `/cogs|cost|expense|opex|sg&a/i` — this **include-list** is what
     "expenses" means below. Never define expenses as "everything
     except revenue": on real orgs that sweeps balance-sheet buckets
     into the ranking.
   - `<revenue_value>`  ← `/revenue|sales|income/i` (kept out of the
     expense list; useful for context ratios)
   - Balance-sheet buckets (`/asset|liabilit|equity/i`) are excluded
     entirely — never report them as expenses.

   If a bucket has several candidates, pick the broadest top-level
   one; if genuinely ambiguous (or nothing expense-like matches at any
   level), ask the user once.

Aggregation-field failures are handled reactively (see below), not
pre-probed.

> **Long-running operations — one call, resume on `running`.** The `start_aggregation_by_id`/`_by_alias` and `start_distinct_values_by_id`/`_by_alias` operations return their result in the same `execute_operation` call (the server waits up to ~20 s). If the answer is `{"status": "running", "resume_token": "<t>", …}`, call `execute_operation` again with the same `name` and `params={"resume_token": "<t>"}` only — it is not an error, and large jobs may need several resumes. An `invalid_params` error naming the token means start the operation again without it. There is no handle and no separate result step. Distinct values take no `limit`; trim the returned list client-side when you need fewer.

> **Data-scope discovery — run before any aggregate (reuse anything already discovered this conversation).**
> 1. **Scenario domain.** Pull distinct values of the scenario field (the `start_distinct_values_by_alias`/`_by_id` operation — one call, resume on `running`) — never assume a scenario name exists (`Budget` frequently doesn't; many orgs carry only `{Actuals, Forecast}`). For budget/plan questions, if no budget-like scenario exists, look for a planning-version-like field (alias/name matching `/plan|version|cycle|budget/i`) and use its versions as the plan side; if neither exists, say so and offer a comparison across the scenarios that do exist.
> 2. **Account grain.** Pull distinct values of each account-hierarchy level field (L0/L1/L2-like). Use the level whose values partition P&L flows into revenue/COGS/opex-like buckets — on many orgs the top level is the balance-sheet equation (ASSET/LIABILITY/EQUITY/INCOME) and P&L line items live one level deeper. For P&L work, scope to P&L flows and exclude balance-sheet buckets; never present asset/liability/equity totals as revenue or expenses.
> 3. **Period scope.** Discover the date field's range (distinct values of the reporting-month field, or MIN and MAX in two separate calls — one aggregation per field per call). Default every P&L question to the latest complete fiscal year (or trailing 12 closed months) — never an unscoped all-time total: financials tables are multi-year cumulative and mix balance-sheet stock with P&L flow. **Label every output with the period + scenario it covers.**
> 4. **Reading GROUP BY responses.** Each response returns **exactly one row per requested group** — no subtotal rows and no grand-total row mixed into the `data` list; grand totals arrive in `metadata.totals` beside the rows (`{"data": [...], "metadata": {"totals": {...}}}`), computed across **all** groups, not just the returned prefix. **For a grand total, read `metadata.totals` — never sum the rows when the response carries `truncated: true`** (summing the returned prefix silently under-counts; dev repro: 474 of 31,455 rows summed to 21% of the true total). **`metadata.totals` is exact for every aggregation type** — SUM, COUNT, MIN and MAX, and also AVG and COUNT_UNIQUE — so an AVG or distinct-count grand total may be read from it directly; still aggregate each field at most once per call (a field may be aggregated at most once per request). `metadata.totals` is absent on dimension-less aggregations (the single returned row IS the total), when no group matches (`data` may then hold one grand-total row), and may be absent on responses cached before the rollout (cache TTL ≤ 7 days) — only in those cases is a total obtained by summing complete (untruncated) rows. A file answer (`"delivery": "file"`) carries the CSV link in `file` and its grand totals in a top-level `totals` field. Null groups arrive explicitly labeled `[null]` and are real groups; read null counts from that bucket. **Defensive filter:** keep only rows in which **every requested dimension key is present** — a roll-up row *omits* one or more keys entirely, whereas a genuine null is *present* with the value `[null]`. On a correct response this is a no-op; it guards against a stale cached response still carrying legacy subtotal and grand-total rows, each of which equals the whole total and would inflate any sum. When COUNT-ing rows per group, aggregate a different field than the GROUP BY dimension itself — a same-field COUNT of the grouped dimension can 500.
> 5. **Truncated results.** Any data operation may return `{"data": [...], "truncated": true, "total_rows": N, "returned_rows": M, "guidance": "..."}` when the result exceeds the response size limit (~50 KB). The `data` prefix is **incomplete** — never compute totals, shares, or trends from it, and never present it as the full result. Truncation keeps the answer's non-row keys, so on aggregations `metadata.totals` is **unaffected by truncation** (computed across all groups, not just the returned prefix) — read grand totals from it instead of re-fetching. Narrow the query (fewer dimensions, more filters, fewer selected columns — or a business metric for a named KPI) and re-fetch **only when the rows themselves are needed** beyond the cap; with `metadata.totals` present, a grand total of any aggregation type never requires a re-fetch or chunking by dimension. A truncated response **without** `metadata.totals` (pre-rollout cache) cannot answer a grand-total question from its prefix. Re-run the aggregation **once** — a fresh run may miss the stale entry and return `metadata.totals`. If the re-run still carries no `metadata.totals`, stop re-running and fall back to narrowing or chunking by dimension until the responses are complete, then sum those rows. Never total the prefix.

### Step 3: Pull totals by expense category

Scope first (data-scope preamble, items 1 and 3): scenario =
`--scenario` if given, else the actuals-like value (`/actual/i`) from
the discovered scenario domain; period = the latest complete fiscal
year (or trailing 12 closed months) unless `--year` narrows it —
never an unscoped all-time total. Default breakdown is
`<expense_grain_field>` × `<expense_detail_field>` if a deeper level
exists, otherwise the grain field alone.

Alias path (preferred):

```
execute_operation(
  name="start_aggregation_by_alias",
  params={
    "alias": "<financials_alias>",
    "body": {
      "dimensions": ["<expense_grain_field>", "<expense_detail_field>"],
      "metrics": [{"field": "<amount_field>", "agg": "SUM"}],
      "filters": [
        {"name": "<scenario_field>", "values": ["<discovered actuals-like scenario>"], "is_excluded": false},
        {"name": "<expense_grain_field>", "values": [<expense_values>], "is_excluded": false},
        <period filter on <date_field> — see Date scoping below>
      ]
    }
  }
)
```

One call returns the result; on `status: running` re-call with
`params={"resume_token": "<token>"}` (long-running pattern).

By-id fallback (no alias):
`execute_operation(name="start_aggregation_by_id", params={"id": "<id>",
"body": {"dimensions": [<expense_grain_field_id>, <expense_detail_field_id>],
"metrics": [{"field_id": <amount_field_id>, "agg": "SUM"}],
"filters": [{"field_id": <scenario_field_id>, "values": [...]},
{"field_id": <expense_grain_field_id>, "values": [<expense_values>],
"is_excluded": false}, <period filter>]}})` — same resume rule.

Filter rules:
- **Value-list filters** match any of the listed values — expenses are
  an *include-list* of the discovered `<expense_values>`, never a
  NOT-IN of revenue (that would sweep balance-sheet buckets into the
  ranking). `is_excluded: true` turns a list into NOT-IN when you
  genuinely need one.
- **Date scoping** can go in `body.filters` directly via an advanced
  `total_range` condition (epoch-second strings), or you can add
  `<date_field>` to `dimensions` and filter client-side — both work;
  apply the default period scope one of these two ways.
- **Comparisons, ranges, text matching, and null checks** are all
  supported via advanced filters (see the `--year` note below).

If the detail-level field is rejected: retry without it (group by
`<expense_grain_field>` only) and note the limitation in the output.

### Step 4: Pull monthly expense trend

Same scenario and period scope as Step 3.

```
execute_operation(
  name="start_aggregation_by_alias",
  params={
    "alias": "<financials_alias>",
    "body": {
      "dimensions": ["<date_field>", "<expense_grain_field>"],
      "metrics": [{"field": "<amount_field>", "agg": "SUM"}],
      "filters": [
        {"name": "<scenario_field>", "values": ["<discovered actuals-like scenario>"], "is_excluded": false},
        {"name": "<expense_grain_field>", "values": [<expense_values>], "is_excluded": false}
      ]
    }
  }
)
```

One call returns the result; on `status: running` re-call with
`params={"resume_token": "<token>"}` (long-running pattern).

(By-id twin: `execute_operation(name="start_aggregation_by_id",
params={"id": "<id>", "body": {...}})` with field ids and
`"metrics": [{"field_id": <amount_field_id>, "agg": "SUM"}]` — same
resume rule.)

### Step 5: Compute concentration and present

Before computing anything, apply the aggregate-reading rule
(data-scope preamble, item 4): every row in an aggregation response is a
real category and **no total row is appended to the rows**. **Total Expenses
reads from the response's `metadata.totals` field** — the Step 3/4 calls are
already filtered to the discovered expense buckets, so their `metadata.totals`
IS total expenses, exact even when the rows are truncated (`metadata.totals`
absent + complete rows: sum them; absent + truncated: re-run the aggregation). Per-category
amounts, shares of that total, rankings, and bucket counts derive from the
rows — complete responses only.
Null groups
arrive as an explicit `[null]` bucket — surface them as "(unmapped)"
rather than silently merging or dropping them.

Calculate client-side from the grain × detail result:
- Total expenses
- Top N categories by absolute amount
- Each category's share of total (concentration)
- Categories above 20% of total → concentration flag
- From the monthly series: direction, highest/lowest month, MoM
  changes

```
## Your Expense Analysis
Scenario: [scenario] · Period: [period covered]

Total Expenses: $[real_total]

Top Expense Categories:
| Category               | Amount      | % of Total |
|------------------------|-------------|------------|
| [category 1]           | $[amount]   | [X]%       |
| [category 2]           | $[amount]   | [X]%       |
| ...                    |             |            |

Concentration:
  - Largest category: [category] at [X]% of total
  - Top 3 share:       [X]%
  - [Concentration flag if top 1 > 20% or top 3 > 60%]

Monthly Trend:
  Direction:    [growing / stable / declining]
  Highest:      [month] at $[amount]
  Lowest:       [month] at $[amount]

Things to Watch:
  - [Concentration risk on a single category, if any]
  - [Unusually large MoM jump, if any]
  - [Categories with sparse coverage, if any]

Recommended Actions:
  1. [Specific suggestion grounded in the numbers]
  2. ...
```

## Arguments

| Argument | Description | Default |
|---|---|---|
| `--scenario <name>` | Scenario to analyze | Actuals-like value from the discovered scenario domain |
| `--year <YYYY>` | Restrict to one fiscal year (advanced `total_range` date filter, or a date dimension + client-side filter) | Latest complete fiscal year (or trailing 12 closed months) |
| `--breakdown <l1\|l2>` | Hierarchy depth for the category table (grain only vs grain + one level deeper) | `l2` if a deeper level exists, else `l1` |

## Backward compatibility

- Alias-first: uses the by-alias operations when the table has an alias,
  and falls back to the by-id twins otherwise (both always available,
  each run through `execute_operation`).
- Date ranges filter directly via an advanced `total_range` filter, or
  by adding the date as a dimension and filtering client-side.
- Comparison, range, text-matching, and null filter operators are
  available via advanced filters if a narrower scope is needed.

## Handling failures

**Detail-level field rejected (500):** retry grouping by
`<expense_grain_field>` only (or a sibling account-level field from
the discovered schema); note the reduced depth in the output. If no
field works, tell the user which field failed. If an alias call
errors, retry the by-id twin.

**Expense buckets ambiguous:** ask the user which account values at
the chosen grain represent expenses (COGS/OpEx-like) — never fall
back to "everything except revenue", which mislabels balance-sheet
buckets as expenses.

**All aggregation fails:** fall back to the `get_data_by_alias`
operation (`params={"alias": "<alias>", "filters_array": [{"name":
"<scenario_field>", "values": ["<scenario>"]}], "limit": 1000}`) — or
`get_data_by_id` (`"id": <id int>`, `filters_array`: [{"field_id": <id>, "values": [...]}]) —
with the scenario as a value-list filter (1000-row cap per page). Note
that totals are partial.

## Related skills

- `/dr-financial-summary` — top-level snapshot
- `/dr-revenue-trends` — revenue counterpart
- `/dr-departments` — by department/cost-center
- `/dr-intelligence` — full FP&A workbook
- `/dr-anomalies` — data quality check
