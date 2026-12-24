# Excel Context Contract

The rules every Datarails finance skill follows when it runs where a workbook is open
with the Datarails Excel Add-In. Skills point here as "the Excel Context Contract".

> **Terminology — "agent" means the `datarails-excel-agent` skill, NOT the MCP connector.**
> Throughout these skills, **"the agent" / "agent bridge" / "agent refresh" / "agent
> drill-down" / "agent commands" / "agent mode"** all refer to the **`datarails-excel-agent`
> skill**, which drives the **Datarails Excel Add-In** via the hidden `__dr_agent` bridge
> sheet (commands like `refresh_ribbon`, `drilldown_list`, `add_function_by_id`,
> `agent.get_session`). It is **NOT** the `datarails-finance-os` MCP connector (the FinanceOS
> REST API — in discovery mode its `search_operations` / `execute_operation` tools, running
> operations such as `start_aggregation_by_alias` and `get_fields_by_id`). When a skill says "fire the
> agent" / "refresh via the agent", use the add-in bridge — never the MCP connector, and never
> native Excel. The split is by **target**, not by whether Excel is open: the bridge acts on
> the **open workbook**; the MCP connector answers **org-data questions** — which
> tables/models/fields/metrics exist, aggregations, raw queries, distinct values, profiling,
> org users, FX rates — and it remains the correct tool for those questions **even while a
> workbook is open**. The bridge is not a data-query engine; the connector is not a workbook
> actuator.

Any skill that offers Excel-context behavior (in-sheet enrichment, agent refresh,
drill-down) **must delegate to `excel-context`** rather than implementing
Excel context detection inline. This contract applies globally; it overrides
inline logic in individual skill files.

**Workbook operations** route to the add-in bridge — NEVER native Excel, never the connector.
In Excel context, when the user asks for a Datarails operation, satisfy it by
firing the **agent bridge command** through `datarails-excel-agent` — never by
driving Excel directly (no `Excel.run` `calculate()`/`calculateFull()`, no
manual recalc, no formula re-write, no simulated ribbon click). A native Excel
recalc does **not** pull fresh Datarails data, does **not** resolve DR widgets,
and silently produces stale/`#BUSY!`/wrong results. The add-in owns these
operations; the bridge is the only correct path **for workbook operations**.

| User intent (in Excel context) | Bridge command (via `datarails-excel-agent`) | Do NOT |
|---|---|---|
| "Refresh" / "recalculate" / "update the numbers" / "pull latest" | `refresh_ribbon` (or `refresh_selected_cells_ribbon` / `refresh_table_table_ribbon`) | Excel `calculate()` / F9 / re-typing formulas |
| "Drill into / break down this cell" | `drilldown_list` / `drilldown_by_pivot` | Manually querying via MCP when a bridge + DR cell exist |
| "What does this cell return" | `agent.evaluate_drget` / `agent.read_range` | Reading the cached cell value as truth |
| "Add/insert this function" (place one widget at a cell) | `add_function_by_id` | Hand-typing a `=DR.GET(...)` string as a substitute for the insert command |
| "Connect / submit / publish" | `connect_file` / `submit` / `publish_to_dashboard` | Any native-Excel equivalent |

**Org-data questions route to the MCP connector — even in Excel.** Route by the
**target** of the request, never by whether a workbook is open:

| Request class (workbook open or not) | Route | Examples |
|---|---|---|
| **Workbook state & actions** — refresh/recalculate, drill a cell, insert a DR.GET / dynamic range, read or evaluate cells in *this* workbook, list functions/sheets *in this workbook*, select/activate, publish, connect, submit | **Bridge** (`datarails-excel-agent` via `execute_office_js`) — never native Excel, never the connector | "refresh", "what's behind B4", "insert the Value function at D2", "publish this range" |
| **Org / server data** — list data models/tables, list/inspect fields, aggregated queries, raw row queries, distinct values, business metrics, profiling, org users, currency rates | **MCP connector** (`datarails-finance-os`, via `execute_operation`) — **even when a workbook is open** | "list my dr models", "total OpEx by month 2025", "distinct values of Legal Entity" |
| **Hybrid** — derive/verify from server data, then write it to the sheet | Connector for the data legs; bridge for every workbook write **plus the mandatory refresh** | "find 2025 revenue in my data and insert a DR.GET for it" |

**Tie-breakers.** If the request names a cell, range, sheet, or formula, or asks to
change what is in the workbook → bridge. If the answer would be identical with the
workbook closed → connector. "Refresh", "recalculate", "drill down", "insert",
"evaluate this cell", "publish", "connect", "submit" are **never** connector calls —
the connector cannot see or touch the workbook. "What tables/models/fields do I have",
"total X by Y", "distinct values of Z" are **never** bridge calls — the bridge cannot
answer them. Watch the near-miss pair: *"list functions in this workbook"* = bridge
`agent.list_functions`; *"list my Datarails models/tables"* = connector
`execute_operation(name="list_data_models", params={})`.

If unsure whether a request maps to a bridge command, call `agent.list_commands`
and match — do not fall back to native Excel; if it matches no bridge command and
is a data question, it belongs to the connector.

**Transport:** these bridge commands are **not MCP tools and not callable functions** — each
is JSON written to the `__dr_agent` sheet and read back, done by running Office.js via the
**`execute_office_js`** tool (see `datarails-excel-agent` §Transport). "Call `agent.get_session`"
≡ "run the bridge probe through `execute_office_js`". Never look for an MCP tool (or a
`search_operations` match) named after a command, and never use the `datarails-finance-os` connector to perform an Excel operation.

**MANDATORY: writing DR.GET formulas + refresh is one atomic step.** This applies
to **any skill and any write path** — `add_function_by_id`, `create_dynamic_range`,
**or a skill that writes `=DR.GET(...)` formulas directly into cells** (e.g.
`/dr-get-formula`, in-sheet enrichment). Whenever DR formulas land in a workbook
**in Excel context**, you **must** fire a refresh through the agent
(`refresh_selected_cells_ribbon` for the written cells, or `refresh_ribbon` for a
batch) **before reading or reporting any value**. A freshly written DR.GET shows
"Loading…" / `#BUSY!` / `#N/A` until refreshed — never present that as the value,
and never satisfy the refresh with native Excel recalc. This is the most common
Excel-context mistake. (Connector: `excel-context refresh-after-insert`.)

**MANDATORY: confirm the LAYOUT before building any multi-period grid.** Any skill about to
write an analysis grid spanning two or more scenario sides (actual / plan / forecast) across
periods **must ask the user which layout they want**, in the same clarifying turn as scope and
granularity, before pulling data and before writing a cell. Offer **side by side** (`Actual │
Plan` column pair per period, variance columns at the far right — recommend this), **stacked
blocks**, or **totals only**; on a deferred answer use side-by-side and say so. In **enrichment
mode** the user's existing structure wins. Layout is formula topology, not cosmetics — changing
it later means rebuilding the grid, and a side-by-side grid's two-columns-per-period stride
breaks cross-sheet links into single-scenario source blocks (`datarails-excel-agent`
§7). Reference implementation: `forecast-variance` Step 2b.

**MANDATORY: confirm the ACCOUNT LEVEL and the DESIGN before building an account-grouped
report.** Any skill about to write a P&L or other account-grouped grid **must ask which level
of the account hierarchy each row represents**, and **where the design comes from**, in the
same clarifying turn as scope, granularity and layout — before pulling data and before writing
a cell. Default the level to the L1.5-style field the org exposes and **offer the rest of the
discovered ladder with the row count each would produce**; never present a hardcoded `L1`/`L2`
pair, because the ladder is per-org (some carry `L0`…`L3`, some a half-level, some neither) and
hardcoding it is a client-specific assumption no skill may make. Offer the design as
Datarails default styling, one of the **shipped Datarails Template Library looks** (the
`ocean` family or `genesis` — extracted into `get-formula/references/report-designs.md`), mirroring a sheet
**already open in the workbook**, or plain. On a deferred answer take both defaults **and say
which you took**. Level is not cosmetic — it sets the row set, the
DR.GET row dimension, and which subtotals are even derivable, so a wrong pick is a rebuild; and
a subtotal whose membership is not derivable at the chosen level is **omitted and named**, never
`SUM`-ed over a guess. **Never send the user off to open, download or fetch a
file** — they are acting on the workbook they have open, which is why the template looks ship
as committed presets rather than being read from the org at runtime (the connector has no
file-download operation in discovery mode, and could not fetch a filebox document anyway). Never reconstruct a template's design from its name: if a
requested look is not a preset, say so and offer the closest one. A preset carries its own
**geometry** as well as its formatting, so the DR.GET reference map is derived from the chosen
preset — the one sanctioned exception to a fixed cell contract, safe only because the preset
states the whole grid. Offer the looks by name but **pick the geometry variant yourself** from
the report type; do not make the user choose between near-identical names. Reference implementation: `get-formula` Step 6.5 +
`references/report-designs.md`.

**MANDATORY: a design preset is fills, heights and images — and you verify it by reading it
back.** Any skill applying a Datarails-template design must paint **column widths, row
heights, and a fill on every cell in the block** (bands, page canvas, gutters, spacer rows,
white data cells, subtotal stripes) before it touches fonts, and must place the preset's
logo at **native pixel size**. Fonts and number formats alone do not produce these designs:
a run that applied only those reported the Ocean look as delivered and the user saw black
text on white — *"it doesn't look like Ocean design"*, *"there are no colors"*, *"logo is
streched"*. Then **read the block back and compare it against the preset** — a band row, a
spacer row, a gutter cell, a data cell, a subtotal row — and report what you observed, not
what you intended; the same run told the user the design matched and was told *"not true"*.
State any facet you could not apply (font not installed, surface cannot insert an image)
rather than leaving it to be found. **Never re-derive a preset's colours from the source
workbooks:** Ocean's palette lives in the workbook *theme*, and openpyxl reports theme
colours as `None` — reading them as "no colour" is exactly how the palette was lost. The
hexes in `get-formula/references/report-designs.md` are already resolved; use them
literally. Reference implementation: `get-formula` § "Applying a design".

**MANDATORY: elaborating on DR-backed data → offer a drill-down.** When the user wants
to go deeper on a figure or section — *"explain / elaborate / break down / dig into / what
makes up / why is X / show me the detail"* — and you are in Excel context, first determine
whether the figures in scope are **DR formula cells**: read them with `agent.get_selection`
/ `agent.read_range` and check the returned formula text / `data.sources[]` for a DR function
(`DR.GET`/`DR.QTD`/`DR.YTD`/`DR.MTD`/…). **If they are DR cells, you MUST offer a drill-down**
— present the drillable cells/rows and ask which to drill, then run `drilldown_list` /
`drilldown_by_pivot` through the agent. Drill-down is the **default elaboration path** for
DR-backed figures: do not just narrate the cached value or silently re-derive via the
`datarails-finance-os` MCP connector when a live drill is available. (Connector:
`excel-context drilldown`.) **Checklist:** before finalizing any data-elaboration answer
in Excel context — DR cells in scope? drill-down offered? If yes-then-no, add the offer.

**Four mandatory delegation points:**

| Point | When | Delegate to |
|-------|------|-------------|
| Guard | Step 0 — before any data pull (probe Excel context + login) | `excel-context guard` |
| Refresh | Step 0b — after guard confirms Excel context | `excel-context refresh` |
| Refresh after DR.GET insert | Immediately after each `add_function_by_id` call (or batch) | `excel-context refresh-after-insert` |
| Drill-down | Final step — after analysis written to sheet | `excel-context drilldown` |

**Rules enforced by the connector** (bridge command IDs, not `agent.*` aliases):

- `agent.get_session` success is the **only** authoritative Excel context signal.
  Never infer context from user wording.
- `isConnected` is **not** a guard condition. Refresh, DR-formula reads, evaluate
  **and every `drilldown_*`** work on an unconnected workbook. `connect_file` is
  required only for `create_dynamic_range`, and requires explicit user confirmation
  — never called automatically. Never gate a drill on `isConnected`, and never tell a
  user drill-down is unavailable because the workbook is unconnected.
- **A successful `drilldown_*` returns `data: null` and writes a new worksheet** —
  an empty payload is success, not failure. Read the result off the created sheet; row 1
  echoes the source cell's filter context and serves as the citation in place of
  `data.sources[]` (`datarails-excel-agent` §6). The drill-hazard protocol
  (confirm, snapshot, repair, keep-or-delete) lives in `/dr-drilldown` Step 0.
- **Probe before declaring any bridge capability unavailable, and never file a bug on a
  bridge command** until you have (a) run it, (b) re-read the fetched manual's catalog row
  for it, and (c) retried with the manual's exact params: one failed lookup is not a
  missing capability. An empty payload is not an error
  either (see the drill rule above). If a probe contradicts a claim you already made to the
  user, correct it in one line and move on.
- `refresh_ribbon` is offered once per invocation and only when Excel context
  is confirmed. Never re-asked on follow-up questions in the same session.
- `refresh-after-insert` is **specific to DR.GET formula insertion** — fires
  silently (no user prompt) after `add_function_by_id`, never for raw-value
  writes or text commentary.
- `drilldown_list` fires only in enrichment mode (DR formula cells exist —
  `DR.GET`/`DR.QTD`/`DR.YTD`/etc., any DR function). Cold-question mode (raw API
  values from the connector's aggregation operations) always skips drill-down.

