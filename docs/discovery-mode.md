# Discovery mode: the skills on `search_operations` / `execute_operation`

This branch is the FinanceOS skill set written for an organization that has the
MCP flag `mcp__sdk_discovery_tools` on. For such an organization the connector
lists only these tools:

| Tool | Called how |
|---|---|
| `search_operations(query, category?, limit?)` | Directly. Finds an operation by plain words; each match carries `name`, `summary`, `description`, `category`, `changes_data`, `input_schema` and, for a long-running one, `long_running: true` and a `note`. `limit` 1–10, default 5. |
| `execute_operation(name, params)` | Directly. Runs one operation. `params` is an object whose keys are the operation's `input_schema` property names. |
| `get_workflow_guide`, `get_connector_status` | Directly, as before (companion tools). |
| `profile_numeric_fields`, `profile_categorical_fields` | Directly **only if listed** (companions until the org can run the SDK workflow of the same name); otherwise through `execute_operation`. |

Every other named tool (`list_data_models`, `start_aggregation_by_id`, …) is
hidden and refused. Each one is now an **operation of the same name**, run as
`execute_operation(name="<operation>", params={...})`.

Source of every fact below: `dr-datarails-mcp-remote` main @ f8c50c9
(`src/datarails_mcp/sdk_discovery.py`, `constants.py`, `mcp_server.py`) and the
SDK catalog it pins, `datarails-sdk==0.31.0` (`datarails_sdk._catalog.TOOLS`,
operations whose `surfaces` include `mcp`), read 2026-12-24.

## Operation map (named tool → operation and params)

Operation names are unchanged; **parameter names and shapes are not**. Params
that are SDK request bodies go inside `body`.

| Named tool call (old) | `execute_operation` call (new) |
|---|---|
| `list_data_models(name?, alias?, has_alias?)` | `name="list_data_models"`, `params={"name"?, "alias"?, "alias_only"?: true}` (also `id`: [ints], `include_shared`, `exclude_integrations`: "true") |
| `get_fields_by_id(table_id)` | `name="get_fields_by_id"`, `params={"id": "<table_id>"}` (string; numeric id or uuid) |
| `list_aliased_fields(alias)` | `name="list_aliased_fields"`, `params={"name": "<alias>", "lookup_type": "alias", "alias_fields_only": true}` |
| `get_data_by_id(table_id, select?, filters?, limit?, offset?)` | `name="get_data_by_id"`, `params={"id": <table_id int>, "field_ids"?: "11,12", "filters_array"?: [{"field_id": <id>, "values": […], "is_excluded"?: false}] (a list, or the same as JSON text), "limit"?: ≤1000, "offset"?, "include_total_count"?: false after page 1}` — `field_names` ("a,b") instead of `field_ids` also works; never both |
| `get_data_by_alias(alias, select?, filters?, limit?, offset?)` | `name="get_data_by_alias"`, `params={"alias": "<alias>", "field_names"?: "a,b", "filters_array"?: [{"name": …, "values": …}], "limit"?, "offset"?}` |
| `start_aggregation_by_id(table_id, dimensions, metrics, filters?)` **+** `get_aggregation_result_by_id(handle)` | ONE call: `name="start_aggregation_by_id"`, `params={"id": "<table_id>", "body": {"dimensions": [<field_id>…], "metrics": [{"field_id": <id>, "agg": "SUM"}], "filters": [{"field_id": <id>, "values": […], "is_excluded"?: false}]}}` |
| `start_aggregation_by_alias(alias, dimensions, metrics, filters?)` **+** `get_aggregation_result_by_alias(handle)` | ONE call: `name="start_aggregation_by_alias"`, `params={"alias": "<alias>", "body": {"dimensions": ["<field alias>"…], "metrics": [{"field": "<field alias>", "agg": "SUM"}], "filters": [{"name": "<field alias>", "values": […], "is_excluded"?: false}]}}` |
| `start_distinct_values_by_id(table_id, field_id)` **+** `get_distinct_values_result_by_id(handle, limit?)` | ONE call: `name="start_distinct_values_by_id"`, `params={"id": "<table_id>", "field_id": "<field_id>"}` (both strings; no `limit`) |
| `start_distinct_values_by_alias(alias, field_alias)` **+** `get_distinct_values_result_by_alias(handle, limit?)` | ONE call: `name="start_distinct_values_by_alias"`, `params={"alias": "<alias>", "field_alias": "<field alias>"}` |
| `get_aggregated_data_by_*`, `get_distinct_values_by_*` (deprecated blocking) | Same as the `start_*` rows above. |
| `list_business_metrics()` | `name="list_business_metrics"`, `params={}` |
| `get_business_metric_details(metric_id)` | `name="get_business_metric_details"`, `params={"id": <metric_id>}` |
| `get_business_metric_data(metric_ids, scenario?, …, aggregation_period?, aggregation_type?, date_start?, date_end?, dimension_filters?)` | `name="get_business_metric_data"`, `params={"body": {"metric_ids": [..], "aggregation_period": "month", "date_start"?, "date_end"?, "aggregation_type"?, "scenario"?: [..], "scenario_cycle"?: [..], "planning_scenario"?: [..], "scenario_details"?: [..], "dimension_filters"?: {dim: [values]}}}` — **always send `aggregation_period`: the operation's default is `day`, the named tool's was `month`** |
| `get_business_metric_drilled_down_data(metric_ids, dimension_filters?, date_start?, date_end?)` | `name="get_business_metric_drilled_down_data"`, `params={"body": {"metric_ids": [..] (≤50), "dimension_filters"?, "date_start"?, "date_end"?}}` |
| `get_business_metric_table_rows(metric_id, scenario?, dimension_filters?, date_start?, date_end?, aggregation_period?, aggregation_type?)` | `name="get_business_metric_table_rows"`, `params={"id": <metric_id>, "body": {"aggregation_period": "month", "date_start"?: "YYYY-MM-DD", "date_end"?, "scenario"?: [..], "dimension_filters"?, "aggregation_type"?}}` |
| `profile_numeric_fields(table_id, fields?)` | Listed tool → call it as before. Else `name="profile_numeric_fields"`, `params={"id": <table_id int>, "fields"?: ["<name or alias>"…]}`. Answer: `{"fields": {<field>: {"SUM","AVG","MIN","MAX","COUNT"}}}`. |
| `profile_categorical_fields(table_id, fields?)` | Listed tool → call it as before. Else `name="profile_categorical_fields"`, `params={"id": <table_id int>, "fields"?: [..]}` (≤5 fields a call, 10 sample values each). Answer: `{<field>: {"distinct_count", "sample_values"}}`. |
| `get_organization_context()` | `name="get_organization_context"`, `params={}` |
| `get_currency_rates()` | `name="get_currency_rates"`, `params={"date"?: "YYYY-MM-DD", "target_currency"?: "EUR"}` |
| `list_filebox(include_full?)` | `name="list_filebox"`, `params={}` |
| `list_xl_functions(include_archived?, include_full?, template_id?, page?, page_size?)` | `name="list_xl_functions"`, `params={"include_archived"?, "include_full"?, "template_id"?: <int>, "cursor"?, "limit"?}` |
| `get_org_users(include_full?)` | `name="get_org_users"`, `params={"search"?, "user_ids"?: [..], "cursor"?, "limit"?}` |
| `list_company_profile_sections()` | `name="list_company_profile_sections"`, `params={}` |
| `get_company_profile_sections(section_names)` | `name="get_company_profile_sections"`, `params={"body": {"sectionNames": [..]}}` |
| `list_specialized_agents()` | `name="list_specialized_agents"`, `params={}` |

**No operation** (not on the discovery surface): `get_aggregation_result_by_*`
and `get_distinct_values_result_by_*` (the server polls for you),
`get_xl_function_data`, `drill_down_xl_function`, `sql_query`,
`download_file`, `upload_file`, `chat_with_specialized_agent`. A skill step that
needs one says so and takes its fallback (below).

## Behaviour that differs from the named tools

1. **Long-running operations wait for you.** `start_aggregation_by_*` and
   `start_distinct_values_by_*` are `long_running`: `execute_operation` waits up
   to ~20 s and returns the result itself. If still running it answers
   `{"status": "running", "resume_token": "<t>", "hint": …}`; call
   `execute_operation` again with the **same name** and
   `params={"resume_token": "<t>"}` (nothing else) to keep waiting. There is no
   handle and no result tool. An `invalid_params` error naming the token means
   start again without it.
2. **The answer is the operation's whole JSON, not unwrapped.** Rows are in
   `data`; aggregation grand totals are in **`metadata.totals`** (not a top-level
   `totals`). A file answer (`"delivery": "file"`) carries `file` (signed CSV
   link + preview), top-level `totals`, and `next_step`. Read the keys you get;
   do not assume the named tool's shape.
3. **Totals are exact for every aggregation type** (the operation contract:
   "grand totals per metric in metadata.totals … exact for every aggregation
   type"), including AVG and COUNT_UNIQUE. With no dimensions there is no
   `metadata.totals`; the single row is the total. With no matching group,
   `data` may hold one grand-total row and no `metadata.totals`.
4. **Truncation.** An oversized answer keeps its non-row keys (so
   `metadata.totals` survives), cuts the largest list, and adds `truncated`,
   `total_rows`, `returned_rows`, `guidance`. Same rule as before: never total a
   truncated prefix; read `metadata.totals` or narrow the query.
5. **Filter values are strings.** Numbers are converted for you; booleans and
   nulls are refused (`invalid_params`) — read the field's distinct values and
   pass the exact string. Date fields still filter only with the advanced form
   and **epoch seconds as strings**: `{"type": "advanced", "val": [{"condition":
   "total_range", "value": ["<start_epoch>", "<end_epoch>"]}]}`.
6. **Rows reads** (`get_data_by_*`): `limit` up to 1000 (was 500); the
   rows filter parameter is `filters_array` (a list is accepted and converted
   to JSON text); select with `field_ids` / `field_names`, comma-separated text.
7. **Errors are envelopes**: `{"error": "<code>", "details": "…", "input_schema"?}`.
   `unknown_operation` → search for the right name; `invalid_params` → fix the
   named parameter (the details say where it goes, e.g. "it goes inside
   'body'"); `writes_unavailable` → tell the user it must be done in Datarails.
   `semantic_layer_not_enabled` (403) on a metric operation → aggregate the
   underlying tables instead, as the metric-fallback rules already say.
8. **Writes are refused.** Every operation that changes data answers
   `writes_unavailable`; the skills here only read.
9. **The input schema is the authority.** When a call is refused with
   `invalid_params`, read the `input_schema` the error carries (or run
   `search_operations` for that operation) and retry once with the corrected
   params. Do not guess a third time.

## The standard preamble

Every skill that calls Datarails carries this block, verbatim, right after its
title (inside any existing routing preamble's "before any data pull" position).
The fallback lines for tools with no operation are added per skill.

```markdown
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
```
