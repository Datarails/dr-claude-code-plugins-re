---
name: dr-anomalies-report
description: Detect data anomalies and generate a comprehensive data-quality Excel WORKBOOK from Finance OS tables, computed over the table's ALL-TIME history (use the anomalies skill for a chat-only answer scoped to the latest fiscal year — the two baselines differ by design, so counts won't match). The MCP tools return baseline aggregates only; this skill derives findings, severity buckets, and the Data Quality Score client-side, then writes a multi-sheet workbook. Self-contained — pass --table-id to target a table directly, or it discovers the financials table on its own; no profile or setup step required.
user-invocable: true
allowed-tools:
  - Read
argument-hint: "[--table-id <id>] [--severity <level>] [--output <file>]"
---

# Anomaly Detection Report

Generate a comprehensive data-quality Excel workbook for a Finance OS
table. Works with any table — no pre-configuration required.

> **Tool reality check:** the MCP `profile_numeric_fields` and
> `profile_categorical_fields` operations are thin wrappers — they return
> baseline aggregates only (SUM/AVG/MIN/MAX/COUNT for numerics,
> distinct count + 10 sample values, ≤5 fields a call, for categoricals). There is
> no server-side anomaly tool. **This skill computes every finding,
> severity bucket, and the Data Quality Score client-side.** See
> `/dr-anomalies` for the per-category recipes; this skill consumes those
> same recipes and packages the result as an Excel workbook.

## Excel Context — Routing Preamble

Before any data pull, establish whether this skill is running in a **live Excel context**
(Claude for Excel with the Datarails Add-In loaded) and route accordingly.

**Detect — never infer from the user's wording.** Two questions, answered separately.
**Are you in Claude for Excel?** Yes when the `execute_office_js` tool is available. That
alone decides the file question below, whether or not the bridge is open. **Is the bridge
open?** A sheet list without `__dr_agent` means not yet: the add-in creates nothing on its
own, and detection must never create the sheet. It is created only when the user asks for
a Datarails action on the workbook (`datarails-excel-agent`, "Opening the bridge"). A sheet
list with it means the bridge was opened here at some point, not that an add-in is running
now (a sheet no add-in answered stays in place). Confirm with the `agent.get_session` probe, which you run by
executing Office.js through the `execute_office_js` tool (see the Excel Context Contract,
`skills/excel-context/references/excel-context-contract.md`, Transport) — it is not an MCP tool and has no MCP equivalent.
**A failed probe is a normal detection result**, not an error: it means "no bridge here",
which is the expected outcome in Claude Code. Do not surface it, do not retry it, and do
not apply this skill's connection-error or Connectors-UI guidance to it — that guidance is
about `datarails-finance-os` connector calls only.
**A successful probe means Excel context, on either transport.** The bridge serves two
add-in tracks and their session payloads differ: Flex (Office.js task pane) exposes
`isLoggedIn`; the COM desktop add-in — the majority of live workbooks — exposes
`isConnected` instead, and **`isConnected: false` is not a login failure, an error, or a
reason to stop or send the user anywhere**. It merely means the workbook isn't connected
to a Datarails file, which matters only to `drilldown_*` / `create_dynamic_range` (the
bridge skill gates those itself). Only Flex's explicit `isLoggedIn: false` means
sign-in is needed.

**Route by the target of the request, not by whether a workbook is open.**

- **Org / server data** — which tables, models and fields exist, aggregations, raw rows,
  distinct values, metrics, profiling — always the `datarails-finance-os` MCP connector,
  **even in Excel**. The bridge cannot answer these.
- **Workbook actions** — refresh, drill a cell, insert a DR function, read what a cell
  returns, publish, submit — always the add-in bridge. Never a native Excel recalc
  (`calculate()`, F9): it does not pull Datarails data and silently yields stale values.

**In Claude for Excel this skill cannot produce its file deliverable**, even when the bridge
is not open yet. Its generation
steps depend on the `Bash` tool, which that surface does not provide. Say so plainly and
offer the real alternatives — a scoped answer in chat, or re-running this skill from
Claude Code where file output works. Never improvise another route to a file, never hand
back a partial artifact, and never silently substitute a different deliverable: writing
into someone's live workbook instead of giving them the file they asked for is a
different and irreversible outcome, not a smaller version of the same one.

**If you do write DR formulas into the workbook, writing and refreshing are one atomic
step.** Write to a **new sheet**, fire `refresh_selected_cells_ribbon` scoped to that
range — a new-sheet block is one contiguous range, so one scoped call covers any cell
count — then read the range back. `refresh_ribbon` is not the tool for this: it repulls
every DR cell in the file and can silently move numbers elsewhere in the user's model.
It is reserved for the one case the scoped command can't cover — scattered inserts
across multiple sheets, per `excel-context`'s refresh-after-insert rule — and
even then only with the user's explicit OK, after snapshotting the DR ranges you can
bound, reporting each changed cell in them before → after with the compared ranges
named, and saying plainly that cells beyond them may also have updated. If the user
declines the whole-workbook refresh, fall back to scoped `refresh_selected_cells_ribbon`
calls sheet-by-sheet — slower, but nothing outside the written cells moves. A freshly
written DR formula reads `Missing` / `Loading…` / `#BUSY!` until an agent refresh lands,
so never quote a value you have not read back after a successful refresh, and never
present a figure fetched from the MCP connector as though it were the cell's value.
`/dr-get-formula` is the full authority for DR.GET workbooks.

**If the user asks you to elaborate on a DR-backed figure** — "explain", "break down",
"what's driving this", "why is X" — and the figures in scope are DR formula cells, offer
the add-in's drill-down instead of silently re-deriving the number through the MCP
connector. A drill resolves the exact filters behind that cell; a hand-rebuilt query only
approximates them.
<!-- end:excel-context-preamble -->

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

## Design Principles

**General-Purpose**:
- ✅ No hardcoded table IDs or field names
- ✅ Adapts to any client structure
- ✅ Pass `--table-id` to target any table directly (zero discovery)
- ✅ Otherwise discovers the financials table inline

## Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--table-id <id>` | Specific table to analyze (used directly, no discovery) | Discovers the financials table |
| `--severity <level>` | Filter results: critical, high, medium, low | All |
| `--output <file>` | Output filename | `tmp/Anomaly_Report_TIMESTAMP.xlsx` |

## What It Reports

### Summary Sheet
- **Data Quality Score** (0-100)
- Health status indicator
- Anomaly count by severity
- Key metrics

### Critical Findings Sheet
- Anomalies requiring immediate attention
- Sample records for investigation
- Field-specific details
- Recommended actions

### High Priority Sheet
- Issues to address this week
- Full descriptions
- Count and context

### Analysis Sheets
- **Numeric Analysis**: SUM, AVG, MIN, MAX, COUNT per numeric field (from
  `profile_numeric_fields`) plus a skill-derived range-band outlier
  flag. Std dev and percentiles are not returned by the API and are
  not reported unless the skill bucketed the field via the
  `start_aggregation_by_*` operations (note that in the sheet when present).
- **Categorical Analysis**: Distinct count and sample values from
  `profile_categorical_fields` (≤5 fields per call, 10 samples each), plus
  per-value frequencies derived from the `start_aggregation_by_*`
  operations (nulls
  appear as the explicit `[null]` bucket; every returned row is a real
  group, so the frequency table needs no total-row exclusion).
- **Sample Records**: Actual data samples for top findings, fetched
  via the `get_data_by_alias` / `get_data_by_id` operations after the skill identifies
  the IDs to pull.

## Workflow

**Phase 1: Discovery**
1. Verify connection (if a `datarails-finance-os` connector call fails, guide the user to Connectors UI — this never applies to the Excel-context probe, whose failure is normal detection per the routing preamble)
2. Resolve the target table (see below) — note **both** its numeric `id` and
   its `alias` (the alias may be empty)
3. Load that table's fields — if it has an alias,
   `execute_operation(name="list_aliased_fields", params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true})`
   (business-friendly aliases); otherwise
   `execute_operation(name="get_fields_by_id", params={"id": "<table_id>"})`
   (capture each field's numeric `id` — the by-id operations need ids). **Prefer the
   alias path when an alias exists.**

> **Alias coverage is per field, not per table.** A table having an alias does *not* mean its fields are aliased — real orgs often expose only a handful of aliased fields (e.g. ~5 of ~185 on a mapped financials table), and the load-bearing fields (`amount`, `scenario`, account groups, dates) are frequently *not* among them. Treat the alias/by-id choice **per field**: the `get_fields_by_id` operation (`params={"id": "<table_id>"}`) returns every field with its numeric `id` and its `alias` (empty if none). Address a field by alias (via the `*_by_alias` operations) when it has one, else by numeric `id` (via the `*_by_id` operations). By-id always works — never abandon the query because the aliased set is thin.

> **Aggregations and distinct values — one call each.** Run `execute_operation(name="start_aggregation_by_id", params={"id": "<table_id>", "body": {"dimensions": [<field_id>…], "metrics": [{"field_id": <id>, "agg": "COUNT"}], "filters": [{"field_id": <id>, "values": […]}]}})` (alias form: `name="start_aggregation_by_alias"`, `params={"alias": "<alias>", "body": {"dimensions": ["<field alias>"…], "metrics": [{"field": "<field alias>", "agg": "COUNT"}], "filters": [{"name": "<field alias>", "values": […]}]}}`) and `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})` (alias form: `name="start_distinct_values_by_alias"`, `params={"alias": "<alias>", "field_alias": "<field alias>"}`). The operation waits up to ~20 s and returns the result itself. If it answers `{"status": "running", "resume_token": "<t>"}`, call the **same** operation again with `params={"resume_token": "<t>"}` only — not an error; large jobs may need several re-calls. An `invalid_params` error naming the token means start again without it. Distinct values take no `limit`; trim the returned list client-side if you need fewer.

**Resolve the target table:**

- **If `--table-id <id>` was passed:** use it directly as `<table_id>`. **No
  discovery needed** — the user named the table. This works for any table,
  financial or not; skip straight to loading its fields. (Don't try to
  name-match or look for category values that may not exist on an arbitrary
  table.) Resolve its alias via the `list_data_models` operation
  (`params={"id": [<table_id int>]}`) if you want the alias path.

- **Otherwise (default / no-arg path):** discover the financials table inline.
  **If you already discovered it earlier in THIS conversation, reuse it.**
  1. `execute_operation(name="list_data_models", params={})`. Pick the financials table: the one whose name (or
     alias) matches `/financial|cube|p&?l|ledger|gl/i`; if none match, the
     largest by row count. Note its numeric `id` and its `alias`.
  2. Load fields with the `list_aliased_fields` operation
     (`params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true}`,
     if aliased) or the `get_fields_by_id` operation (`params={"id": "<table_id>"}`). The anomaly analysis is field-agnostic —
     it profiles whatever numeric and categorical fields the schema exposes —
     so no semantic field binding is required here. When per-value frequency,
     null, or duplicate detection needs a grouping dimension, take the
     categorical fields straight from this schema.
  3. If category-aware findings (rare-value, future-dated) need the account
     dimension, collect distinct values via
     `execute_operation(name="start_distinct_values_by_alias", params={"alias": "<alias>", "field_alias": "<account_field>"})`
     (or `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<account_field_id>"})`)
     — one call; on `status: running` re-call with `{"resume_token": …}`. If
     the distinct call errors, fall back to
     `execute_operation(name="get_data_by_alias", params={"alias": "<alias>", "field_names": "<account_field>", "limit": 1000})`
     (or the by-id twin with `"id": <table_id int>, "field_ids": "<account_field_id>"`)
     and dedupe the `data` rows.

Aggregation-field failures are handled reactively, not pre-probed: if an
`start_aggregation_by_*` operation 500s on a dimension field, re-inspect the
schema for a sibling and retry; if the alias call fails, fall back to the
by-id twin; if none works, tell the user which field failed.

**Phase 2: Gather baseline aggregates**

> **Period scope.** Discover the date field's range (distinct values of the reporting-month field, or MIN and MAX in two separate calls — one aggregation per field per call). Default every P&L question to the latest complete fiscal year (or trailing 12 closed months) — never an unscoped all-time total: financials tables are multi-year cumulative and mix balance-sheet stock with P&L flow. **Label every output with the period + scenario it covers.**

**Period: this skill deliberately overrides item 3 above.** Its baseline is
**ALL-TIME by design** — a data-quality scan covers the whole table, because
the future-dated-rows check and out-of-range detection only work if the
queries can see rows *outside* the expected window. (Filtering to the
*discovered* range would in any case be a no-op: the range is derived from
the data's own MIN/MAX, so it already contains every row — including the
future-dated ones the check exists to find.) The period rule in item 3
governs financial *reporting*; this workbook is a data-quality artifact.
Consequence: its outlier counts, null rates, and severity-bucket sizes **will
not match `/dr-anomalies`**, which scopes the same recipes to the latest
complete fiscal year — state the baseline in the workbook so the two are
never read as the same measurement, and never let the Numeric Analysis
SUM/AVG columns be read as period P&L figures.

**Scenario: NOT exempt — discover it and split on it.** The period override
above does *not* extend to scenario, and an unscoped multi-scenario scan
produces false findings rather than broader ones:

- **Duplicates.** The same account + period appearing under `Actuals` and
  `Budget` is the table working correctly, not a duplicate. Cross-scenario
  pairs must never be reported as duplicate rows.
- **Range-band outliers.** Plan/forecast rows carry different magnitudes than
  actuals, so pooling them widens `MAX - MIN` and can both mask real actuals
  outliers and flag ordinary forecast values.
- **Null rates.** Plan rows legitimately leave different fields empty, so a
  pooled null rate describes no scenario in particular.

So in Phase 1, **discover the scenario domain** the same way `/dr-anomalies`
does — pull distinct values of the scenario-like field
(the `start_distinct_values_by_alias`/`_by_id` operation — one call,
resume_token if still running);
never assume a scenario name exists. Then either add the scenario field as a
grouping dimension to the duplicate / rare-value / null-rate aggregates and
report findings **per scenario**, or scope the scan to the actuals-like
scenario and say so. Either way the workbook names the scenarios it covers —
which it cannot do honestly without discovering them first.

1. `profile_numeric_fields` — call the listed tool if present, else
   `execute_operation(name="profile_numeric_fields", params={"id": <table_id int>})`
   — full numeric coverage, answered as `{"fields": {<field>: {"SUM",
   "AVG", "MIN", "MAX", "COUNT"}}}`. Treat the result as a starting point,
   not as classified findings.
2. `profile_categorical_fields` — call the listed tool if present, else
   `execute_operation(name="profile_categorical_fields", params={"id": <table_id int>, "fields": [...]})`
   — pass an explicit field list (≤5 fields per call; loop as needed to
   cover them all). Answer: `{<field>: {"distinct_count",
   "sample_values"}}`, 10 samples each.
3. For per-value frequencies, null counts, and duplicate detection:
   the `start_aggregation_by_alias` (preferred) or
   `start_aggregation_by_id` operation grouped by the relevant
   dimension(s) with `COUNT` of a **different dense field** as the metric
   — never COUNT the grouped dimension itself (see "Reading GROUP BY
   responses" below) — by-alias `params={"alias": "<alias>", "body":
   {"dimensions": ["<dim alias>"], "metrics": [{"field":
   "<other_field_alias>", "agg": "COUNT"}]}}`, by-id `params={"id":
   "<table_id>", "body": {"dimensions": [<dim_id>], "metrics":
   [{"field_id": <other_field_id>, "agg": "COUNT"}]}}` — one call; on
   `status: running` re-call with `{"resume_token": …}`. **This is where
   the actual findings come from** — the profile operations alone can't
   produce them.
4. For top-finding row samples: the `get_data_by_alias` /
   `get_data_by_id` operations (`limit` ≤1000, rows in `data`). Pass the
   filter in `filters_array` — you can filter directly with an advanced
   condition tree — e.g. comparison `{"name": <amount_alias>, "values":
   {"type": "advanced", "val": [{"condition": "gt", "value":
   "<band>"}]}}` to pull outlier rows, or a value-list IN of the
   offending IDs (`{"name": <id_alias>, "values": [...]}`); by-id filters
   use `"field_id"` in place of `"name"`. Comparisons,
   ranges, and `is null` are all supported — no need to pre-identify IDs
   purely because the filter API can't express a comparison.

> **Reading GROUP BY responses.** Each response returns **exactly one row per requested group** — no subtotal rows and no grand-total row mixed into the `data` list; grand totals arrive in `metadata.totals` beside the rows (`{"data": [...], "metadata": {"totals": {...}}}`), computed across **all** groups, not just the returned prefix. (A file answer — `"delivery": "file"` — carries its totals in a top-level `totals` instead.) **For a grand total, read `metadata.totals` — never sum the rows when the response carries `truncated: true`** (summing the returned prefix silently under-counts; dev repro: 474 of 31,455 rows summed to 21% of the true total). `metadata.totals` is **exact for every aggregation type** — SUM, COUNT, MIN, MAX, AVG and COUNT_UNIQUE included — so an AVG grand total may be read directly from it; no SUM ÷ COUNT workaround is needed. A field may still be aggregated at most once per request (one aggregation per field per call). `metadata.totals` is absent on dimension-less aggregations (the single returned row IS the total) and when no group matches (`data` may then hold one grand-total row) — only in those cases is a total read from the rows, and only from a complete (untruncated) response. Null groups arrive explicitly labeled `[null]` and are real groups; read null counts from that bucket. **Defensive filter:** keep only rows in which **every requested dimension key is present** — a roll-up row *omits* one or more keys entirely, whereas a genuine null is *present* with the value `[null]`. On a correct response this is a no-op; it guards against a stale cached response still carrying legacy subtotal and grand-total rows, each of which equals the whole total and would inflate any sum. When COUNT-ing rows per group, aggregate a different field than the GROUP BY dimension itself — a same-field COUNT of the grouped dimension can 500.

> **Truncated results.** Any data operation may return `{"data": [...], "truncated": true, "total_rows": N, "returned_rows": M, "guidance": "..."}` when the result exceeds the response size limit (~50 KB). The `data` prefix is **incomplete** — never compute totals, shares, or trends from it, and never present it as the full result. On aggregations `metadata.totals` is **unaffected by truncation** (non-row keys survive; computed across all groups, not just the returned prefix) — read grand totals from it instead of re-fetching. Narrow the query (fewer dimensions, more filters, fewer selected columns — or a business metric for a named KPI) and re-fetch **only when the rows themselves are needed** beyond the cap; with `metadata.totals` present, a grand total of any aggregation type never requires a re-fetch or chunking by dimension. A truncated response **without** `metadata.totals` cannot answer a grand-total question from its prefix — narrow or chunk by dimension until the responses are complete, then sum those rows. Never total the prefix.

**Phase 2b: Derive findings (client-side)**

**First normalize each GROUP BY response**: keep only rows in which every
requested dimension key is present (data-scope preamble, item 4), preserving
genuine `[null]` values — during the stale-cache window this drops legacy
roll-up rows that would otherwise inflate the null-rate denominator and the
per-value frequency shares. Then apply the recipes from `/dr-anomalies`
(range-band outliers, null rates, duplicates, rare-category values,
future-dated rows) to the aggregates from Phase 2 — **but over this skill's all-time baseline,
not the fiscal-year window the recipes are specified for in
`/dr-anomalies`** (the borrowed recipes carry their window with them;
the counts will differ from a `/dr-anomalies` run by design). When tabulating a
GROUP BY response, every row is a real group — no total row is appended to the
rows — and the **total-row-count denominator is the response's
`metadata.totals` COUNT when present** (exact even under truncation), else your own sum
of all group counts (including `[null]`) from a complete response. Null rate =
the `[null]`-bucket count ÷ that denominator. Bucket by severity using the
heuristics in that skill. Drop categories the API can't support
(referential integrity, character-level hygiene).

## Datarails Brand Styling

When generating Excel or PowerPoint files, apply Datarails brand styling:

**Font:** Poppins (fall back to Calibri if unavailable). Weights: 400 regular, 600 semibold, 700 bold.

**Colors:**
| Role | Hex | Use |
|------|-----|-----|
| Navy | `0C142B` | Header/banner background |
| Main text | `333333` | Primary text |
| Secondary | `6D6E6F` | Muted/subtitle text |
| Border | `9EA1AA` | Cell borders |
| Section bg | `F2F2FB` | Section header / row header background (lavender) |
| Input bg | `EAEAFF` | Editable/input cell background |
| Input text | `4646CE` | Editable cell text (indigo) |
| Favorable | `2ECC71` | Positive variance / good KPI delta |
| Unfavorable | `E74C3C` | Negative variance / bad KPI delta |
| Chart 1 | `0C142B` | Actuals (navy) |
| Chart 2 | `F93576` | Budget (hot pink) |
| Chart 3 | `00B4D8` | Teal |
| Chart 4 | `FFA30F` | Amber |

**Excel layout:**
- Content starts at column B (column A is a narrow gutter)
- Rows 1-6: header banner with navy background, white title text, white subtitle
- Gridlines OFF. Freeze panes at B7.
- Footer as last row with generation date
- Every cell must have font, fill, alignment, and number format set

**Number formats:** `_(* #,##0_);_(* (#,##0);_(* "-"_);_(@_)` (default), `$#,##0` (dollars), `$#,##0.0,,"M"` (millions), `0.0%` (percent)

**Variance coloring:** Any cell showing a delta/change: green (`2ECC71`) if favorable, red (`E74C3C`) if unfavorable. Apply automatically based on value sign and metric context.

**PowerPoint:** Navy (`0C142B`) background, 16:9 widescreen, Poppins font, white text, amber (`FFA30F`) accent lines, card backgrounds `001F37`.

## DR.GET Formulas — Authoring Contract

If asked to add live / refreshable Datarails formulas (DR.GET) to a generated
workbook, the only valid form is:

```
=DR.GET(Value, "[DimensionName]", CellRef, "[DimensionName]", CellRef, ...)
```

- **Never transliterate an MCP/API call into a formula.** DR.GET takes no
  table, field, or aggregation arguments — `=DR.GET(Value,"financials","Amount","SUM",...)`
  is invented syntax that the Datarails Add-in cannot parse or refresh.
- Dimension names go in square brackets inside quotes (`"[Scenario]"`).
  Dimension values are **always cell references**, never hardcoded strings.
- Date cells referenced by formulas hold end-of-month **date serials**
  computed from the calendar — never raw epoch timestamps from API responses
  (epochs land a day early with a time component and never match).
- The function token must resolve in the workbook before any formula is written —
  but **how you make that true differs by mode, and using the file-mode method on
  an open workbook silently breaks every cell.**
  - **File mode (openpyxl):** create the workbook-scoped defined name
    (`wb.defined_names.add(DefinedName("Value", attr_text='"Value"'))`), which
    stops Excel autocorrecting the bare token to its built-in `VALUE()`.
  - **In-sheet (a live workbook with the add-in):** **do not hand-create that
    name.** A hand-made `Value` name satisfies the parser but registers no
    widget, so every DR cell refreshes to **0** with no error, and
    `evaluate_drget` reports `Widget not found: 'Value'`. Instead: **probe,
    then register.** Write one DR cell to a scratch location and refresh it —
    if it resolves to a number the widget is already registered (anything the
    add-in authored will be), so skip registration and clear the cell. If it
    reads `0`, register with `add_function_by_id` (confirm first; use the
    catalog's register-only flag where it has one, otherwise insert into a
    scratch cell and clear it), then refresh and re-read. **Classify an
    existing name by what it points at:** a `widget_<id>_…` token is the
    add-in's own and must be left alone, the literal `"<token>"` is the
    hand-made trap and should be removed, anything else is a stop-and-ask.
    An unregistered token reads `#VALUE!` (Excel autocorrects it to the
    built-in `VALUE()`), not only `0`. Worked example: `get-formula` Step 7-A.
- Bare `=DR.GET(...)` only — never wrapped in anything, including a leading
  unary minus. The ban exists because refresh detection and read-back depend on
  seeing the cell's own `Missing`/`Loading…`/`#BUSY!` sentinels: `IFERROR` hides
  them, and arithmetic on a text sentinel turns it into `#VALUE!`, which is not
  diagnosable. **Signs and derivations belong in the formula that aggregates the
  cells, not in the cell** — a statement needing a negated or combined figure
  writes bare DR.GET cells and does the arithmetic in a separate total row,
  where each contributing sign is visible.
- **Every rule here applies to the retrieval/period family** — `DR.GET`,
  `DR.QTD`, `DR.YTD`, `DR.MTD` share one form (`=DR.QTD(Value, "[Dim]",
  CellRef, ...)`), one cell-reference discipline, one `Value` defined-name
  requirement, one no-wrapping rule. "DR.GET" in this contract means that
  family. Helper functions with their own documented signatures (e.g.
  `DR.INCLUDE`, `DR.RANGE`) are **not** covered here — author those only from
  their own documentation, never by analogy with this form.
- **In a live Excel context, writing DR formulas and refreshing them is one
  atomic step** — a freshly written DR cell reads `Missing` until an agent
  refresh lands, and only read-back values may be quoted. The Excel-context
  routing preamble (or the skill's own Step 0 workflow) owns that procedure;
  this contract owns the formula text.

The get-formula skill (`/dr-get-formula`) is the full reference — parameter
cells, validated dimension values, report layouts. Prefer it for whole formula
workbooks; apply this contract when adding any retrieval/period DR formula
(`DR.GET`/`DR.QTD`/`DR.YTD`/`DR.MTD`) to a workbook here.
<!-- end:drget-authoring-contract -->

**Phase 3: Report Generation**
1. Categorize the skill-derived findings into Critical / High / Medium / Low
   per the heuristics in `/dr-anomalies` (the skill, not the tool).
2. Compute the Data Quality Score from those counts (formula below).
3. Generate the Excel workbook with the sheets described in
   "What It Reports". Use openpyxl locally — no server-side rendering.
4. Apply Datarails brand styling (see below).

**Phase 4: Summary**
1. Display key findings — make clear in the spoken summary that every
   number was derived from baseline aggregates, not produced by a
   single tool call.
2. Show health status (Excellent / Good / Fair / Poor / Critical).
3. Guide next steps (e.g. "drill into the 23 duplicate transaction_ids
   via `/dr-query` with an IN list").

## Examples

### Analyze default financials table
```bash
/dr-anomalies-report
```

Output:
```
🔍 Discovering financials table...
✓ Found financials table: TABLE_ID

📊 Analyzing table TABLE_ID...
  📈 Profiling numeric fields (SUM/AVG/MIN/MAX/COUNT)...
  📝 Profiling categorical fields (distinct + samples)...
  📊 Aggregating per-value counts for duplicate / null detection...
  🧮 Computing findings + severity buckets client-side...
  🔍 Fetching sample records for top findings...
  📄 Generating Excel report...

✅ Report generated: tmp/Anomaly_Report_2026-02-03_143022.xlsx

==================================================
ANOMALY DETECTION SUMMARY
==================================================
Table: TABLE_ID
Total Anomalies: 45
Data Quality Score: 87/100

By Severity:
  Critical: 2
  High: 8
  Medium: 23
  Low: 12

Report: tmp/Anomaly_Report_2026-02-03_143022.xlsx
==================================================
```

### Analyze specific table for critical issues only
```bash
/dr-anomalies-report --table-id TABLE_ID --severity critical
```

### Save to custom location
```bash
/dr-anomalies-report --env app --output tmp/Quality_Check_Feb_2026.xlsx
```

## Data Quality Score

Score ranges from 0-100:
- **90-100** ✅ **Excellent** - Minimal issues, data is reliable
- **80-90** 🟢 **Good** - Minor issues, generally usable
- **70-80** 🟡 **Fair** - Moderate issues, needs attention
- **70** 🟠 **Poor** - Significant issues, requires action
- **<70** 🔴 **Critical** - Major issues, immediate action required

Calculation:
```
Score = 100 - (critical×10 + high×5 + medium×2 + low×0.5)
Clamped to 0-100 range
```

## Adaptive Behavior

### With `--table-id`
- Uses the supplied table directly — no discovery, no name-matching
- Reads the schema and profiles whatever numeric/categorical fields it exposes
- Works on any table, financial or not

### Default (no `--table-id`)
- Lists available tables and picks the financials table by name pattern (else largest)
- Automatically reads the table schema
- Infers field purposes from names and data types
- Uses general data quality rules

### Field discovery
Whichever path resolved the table:
1. Get the full field list (the `list_aliased_fields` operation if aliased,
   else the `get_fields_by_id` operation)
2. Identify numeric fields (for range-band / outlier checks) and categorical
   fields (for frequency / null / duplicate checks) from it
3. For category-aware findings, collect distinct values via the
   `start_distinct_values_by_*` operations (one call each; resume_token if
   still running) (fall back to sampling rows with the `get_data_by_alias` /
   `get_data_by_id` operations only if the distinct call errors)
4. Run analysis

## Use Cases

### Monthly Data Quality Check
```bash
/dr-anomalies-report --env app --output tmp/DQ_Check_$(date +%Y-%m).xlsx
```

### Pre-Month-End Close Validation
```bash
/dr-anomalies-report --severity critical
```
*Alerts on critical issues that could affect close*

### Department Data Audit
```bash
/dr-anomalies-report --table-id 12345 --severity high
```
*Checks specific department data for issues*

### Exploratory Analysis
```bash
/dr-anomalies-report --table-id unknown_table_id
```
*Discovers what's in an unfamiliar table*

## Output Files

Reports are saved to: `tmp/Anomaly_Report_YYYY-MM-DD_HHMMSS.xlsx`

Each report includes:
- Professional formatting with colors
- Severity-based highlighting
- Embedded sample data
- Statistical analysis
- Investigation queries

## Troubleshooting

**"Not authenticated" error**
- Connect via Connectors UI ("+" > Connectors > Datarails > Connect)

**"No tables found" error**
- Check that authentication succeeded
- Verify you have access to Finance OS

**"Table not found" error**
- Verify the `--table-id` value is correct
- Run `/dr-tables` to see available tables

**No table matches the financials pattern (default path)**
- List the tables you found and ask the user which one to analyze, or have
  them re-run with `--table-id <id>`.

## Related Skills

- `/dr-tables` - List and explore available tables
- `/dr-extract` - Extract validated financial data
- `/dr-reconcile` - Compare P&L vs KPI data

## Performance

- Small tables (< 10K rows): ~30 seconds
- Medium tables (10-100K rows): ~1-2 minutes
- Large tables (100K+ rows): ~5-10 minutes

Scaling handled automatically via pagination and efficient MCP operations.
