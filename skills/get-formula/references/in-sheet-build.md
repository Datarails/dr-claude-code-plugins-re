# get-formula — in-sheet build (Excel context)

Part of the `get-formula` skill; `SKILL.md` sends you here in Excel context. Step numbers refer to `SKILL.md`; the design steps are in `references/design.md`.

#### Step 7-A: In-sheet generation (Excel context)

Write into the open workbook with `set_cell_range`. No Bash, no openpyxl, no file.

**Always a new sheet, block anchored at A1. No exceptions.** This is a correctness
constraint, not a layout preference. The formula patterns and the Cell reference map
below are written against that origin (`$B$1` = Scenario, `$B$2` = Cycle, `$B$3` =
Planning Scenario, row 5 = date headers, column A = row labels). On a new sheet at A1
every documented reference is correct as written, the destination is guaranteed empty,
and nothing pre-existing can be overwritten or disturbed.

**Writing into an existing sheet is not supported.** If the user asks for the block at a
named sheet or anchor, say so plainly and put it on a new sheet instead — they can cut
and paste it wherever they want afterwards, and Excel will carry the references with it.
Do not improvise an offset layout: every literal in the Cell reference map would then
point at whatever the workbook already holds there, filling the block with plausible,
incorrect numbers while nothing visibly fails.

**Clean up after yourself.** If you place scratch or probe cells anywhere while working,
clear them before you report — a stray cell left in someone's live template is a defect
even when the numbers are right.

**Register the function through the bridge before the first formula — do not hand-create
a defined name here.**

> **This is the "all zeros" bug.** Creating a workbook name `Value = "Value"` by hand makes
> the formulas *parse*, so nothing errors — but no widget is registered, every DR cell
> refreshes to **0**, and `evaluate_drget` returns `Widget not found: 'Value'`. Numbers that
> are silently zero are worse than a visible failure. The openpyxl defined-name step is
> **file mode only**.

In-sheet, work through this in order. **The token to check is `<value_function>` from
Step 2.3, not the literal `Value`** — orgs commonly expose several XL functions on one
table (`Value`, `Value_BS`, `Value_NonGaap`), and checking the wrong one leaves every
formula broken while the check passes.

**Step 0 — classify any existing name.** Read `workbook.names` via `execute_office_js`
and check presence *and* what it refers to. **The value it points at is what tells you
whether it is healthy** — presence alone says nothing:

| `<value_function>` name | Meaning | Do |
|---|---|---|
| **Absent** | normal before registration | Go to step 1. **Never add it in-sheet.** |
| Refers to a **`widget_<id>_…` token** | **the add-in wrote it** when it registered the widget — healthy | **Leave it alone.** Go to step 1; the probe will confirm it resolves. |
| Refers to the **literal `"<value_function>"`** (e.g. `Value` → `"Value"`) | the hand-made trap, probably from an earlier run | **Report it and remove it**, then go to step 1 |
| Refers to **anything else** — a range, a formula | unknown | **Stop and ask.** Formulas would resolve against whatever it points at, so the block fills with wrong numbers and nothing errors. Report what it refers to and let the user decide. |

> **Measured on a live add-in (2026.9.0.70, catalog v1.14.0):** registering with
> `add_function_by_id {registerOnly: true}` creates the workbook name `Value` pointing at a
> **`widget_<functionId>_…` string**, not at the literal `"Value"`. Treating any existing
> name as the trap would therefore halt on every workbook the add-in has already set up.
> Distinguish by the **value**, not by presence.
>
> **And "absent" is the rare case, not the common one.** The same workbook carried ~120
> such names — the add-in registers the org's whole XL-function catalog, including the
> sibling tokens this skill already warns you to tell apart (`Value`, `Value_BS`,
> `Value_NonGaap`). Expect to find your token already there and healthy; check the one
> named `<value_function>` and ignore the rest. The probe in step 1, not this step, is
> what decides whether registration is needed.

**Step 1 — probe before registering.** Many workbooks already have the widget registered —
anything authored by the add-in does. Write **one** DR cell to a scratch location, refresh
it, and read it back (or use `evaluate_drget`):

- **Resolves to a number** → the widget is registered. **Skip registration entirely**,
  clear the scratch cell, and go on to the grid.
- **Reads `#VALUE!`** → not registered. With no widget behind the token, Excel autocorrects
  the bare `<value_function>` to its built-in `VALUE()` and the cell errors; an add-in
  refresh does **not** repair it. *(Measured: this, not `0`, is what a fresh workbook
  actually shows.)* Go to step 2.
- **Reads `0`, or `evaluate_drget` reports `Widget not found`** → also not registered.
  Go to step 2.

**Clean up what the probe leaves behind.** A probe that hit `#VALUE!` leaves Excel's own
artifacts in `workbook.names` — a hidden `_xleta.VALUE` resolving to `#NAME?`, and
`_xlfn.*` entries once `IFERROR` and similar are written. Delete the probe cell and any
`_xleta.*` name you created; leave `_xlfn.*` alone, as Excel manages those.

**Step 2 — register through the bridge.** Resolve the `functionId` for `<value_function>`
from the connector's `list_xl_functions` operation —
`execute_operation(name="list_xl_functions", params={"template_id": <financials_table_id>})`
(it carries the owning `template`, so you can
confirm the function belongs to `<financials_table_id>`) or from `agent.list_functions`.
Then send **`add_function_by_id`**, **confirming first** — it is on the
confirm-before-mutating list in the Excel Context Contract.

- If the catalog you fetched via `agent.get_skill` exposes a **register-only flag**, use it:
  the add-in registers the widget without inserting a formula. **Take the exact parameter
  name from that catalog** — it is generated from the running add-in and is the authority.
  *(Confirmed present on add-in 2026.9.0.70 / catalog v1.14.0 as
  `add_function_by_id {functionId?, functionName?, registerOnly?}`; a successful call
  replies `done` with `tokenName` and `formulaInserted: false` — check both.)*
- If it does not, send a **plain `add_function_by_id` into a scratch cell**. Inserting the
  function registers the widget just the same; then clear the cell under the
  "Clean up after yourself" rule above. **Do not stop merely because the flag is absent**,
  and never fall back to hand-creating the name.

**Step 3 — verify.** Refresh and read one cell back. A number means the widget resolved; a
`0` means it did not — go back to step 2 rather than writing 150 more formulas on top of a
broken token.

**Placing a single widget vs. writing a grid.** If the user wants one DR value at one
cell in their own sheet, that is not this skill — use the bridge's `add_function_by_id`,
since hand-typing a `=DR.GET(...)` string as a substitute for the insert command is a
documented Do-NOT in the Excel Context Contract. This skill builds a grid (a P&L block is
easily 150+ formulas), where writing the formula strings directly with `set_cell_range` is
the sanctioned path — the contract names `/dr-get-formula` explicitly as a skill that
writes DR.GET formulas into cells — followed by one batched refresh in Step 8-A.

**Number formats and basic styling** go through `set_cell_range`'s `cellStyles`
(`numberFormat`, `fontWeight`, `backgroundColor`), not the openpyxl calls in the Excel
Formatting block in `SKILL.md` — that block is file mode's equivalent. **Which** styling depends on
the Step 6.5b answer — a preset from `references/report-designs.md`, or a profile read off
a sheet in this workbook through `execute_office_js`. Under `ocean` / `genesis` the preset's
geometry also moves the label and data columns, so write the block to the preset's grid. The
date-serial rule is identical in both modes: EOM serials with an `MMM-YY` number format.

**`cellStyles` alone cannot deliver a Datarails-template preset.** It has no column width,
no row height, no font family or size, no font colour, no indent, no border and no image —
and those are most of what makes Ocean or Genesis recognisable. Everything `cellStyles`
does not cover goes through **`execute_office_js`**, batched by range rather than per cell:

```js
const sh = context.workbook.worksheets.getItem(name);
// Widths in the preset are Excel CHARACTER units; Office.js wants POINTS.
const wPt = ch => (ch * 7 + 5) * 0.75;              // chars -> px -> points
sh.getRange("B:B").format.columnWidth = wPt(32.6);  // 32.6 chars -> ~174.9 pt
sh.getRange("3:3").format.rowHeight   = 4.5;        // heights are ALREADY points - pass as-is
const band = sh.getRange("A1:J2");                  // paint by range, never cell by cell
band.format.fill.color = "#001F37";
band.format.font.name  = "Poppins";
band.format.font.color = "#F7F7F7";
sh.getRange("A9:J60").format.fill.color = "#F7F7F7";  // page canvas, then overlay
sh.getRange("D10:E10").format.fill.color = "#FFFFFF"; // data cells
sh.getRange("I9:I60").format.fill.color = "#001F37";  // the gutter rule
sh.getRange("B10").format.indentLevel = 3;
sh.freezePanes.freezeRows(8);
```

**Widths and heights are in different units — converting one and not the other is the
easy mistake.** The preset's column widths are Excel *character* units (what the UI shows
when you drag a column); `format.columnWidth` is in **points**, so convert with
`(chars * 7 + 5) * 0.75`. Passing the raw number, or multiplying by 7 and stopping, makes
every column roughly a third too wide and the whole block visibly wrong. Row heights need
no conversion: the preset's values are already points, which is what `format.rowHeight`
takes. In **file mode** it is the reverse — openpyxl's `column_dimensions[c].width` takes
the character units verbatim and `row_dimensions[r].height` takes points, so the preset's
numbers go in unconverted on both.

Paint the page canvas as one range first, then overlay the bands, the data cells, the
subtotal stripes and the gutter rule on top. Painting cell by cell is slow enough to look
like a hang on a 150-row block.

**The logo** — every Datarails-template preset has one; see **Logos** in the preset file
for which asset each family uses. Insert with `sh.shapes.addImage(<base64>)`.

**`Shape.width`/`Shape.height` are in POINTS, but the preset states native PIXELS** —
convert with `px * 0.75`, or the logo renders about a third too large, which is exactly the
stretching the "never scale" rule exists to prevent:

```js
const img = sh.shapes.addImage(LOGO_B64);   // base64, no data: prefix
img.width  = 143 * 0.75;                    // native px -> points
img.height = 33  * 0.75;
img.left = ...; img.top = ...;              // over the anchor cell
```

**Getting the bytes.** Reading a PNG with the file tools yields an image, not base64, so
the preset file carries each asset **inline as base64**, wrapped at 76 characters per line —
copy it from there and **join the lines into one string** before `addImage`. File-mode
builds decode the same base64 and give openpyxl the bytes:
`Image(io.BytesIO(base64.b64decode(B64)))` from `openpyxl.drawing.image`.

If the Excel surface has no `shapes` API, say the logo could not be inserted — do not
substitute a stretched one, a text stand-in, or silence.

Then go to **Step 8-A** — the refresh is not optional and not a follow-up task.

#### Step 8-A: Refresh & verify in place (in-sheet mode)

**This step is what makes the formulas real. A grid of `Missing` is a failed run, not
a delivered one — even if every formula is correct.**

1. **Refresh through the agent — `refresh_selected_cells_ribbon`, scoped to the range you
   wrote.** Never `refresh_ribbon` here. Because the block is always a new sheet, that
   scope contains nothing but the cells you just created: no pre-existing value can move,
   and nothing in the workbook can depend on a sheet that did not exist a moment ago. A
   whole-workbook refresh throws that guarantee away — it repulls every DR cell in the
   file, and any that were stale will change, silently editing the user's model as a side
   effect of your write. If the user explicitly wants everything refreshed, that is their
   call to make, not yours to assume.
   **If the refresh command itself fails** — error, timeout, or a listener that never
   returns terminal status — stop and say so. The workbook is now carrying formulas that
   were written but never resolved. Report exactly which sheet and range hold them, state
   that they are unresolved, and offer to remove the sheet or leave it for the user to
   refresh from the ribbon. Do not retry blindly, do not delete their content without
   asking, and do not report the run as finished.
2. **Read the range back** with `get_cell_ranges` and check every DR cell. None of
   these may survive: `Missing`, `Loading…`, `#BUSY!`, `#N/A`, `#VALUE!`. A native
   Excel recalc does not clear them — only an agent refresh does.
3. **If sentinels remain**, do not report success, and do not just refresh again —
   distinguish the two cases first. `Loading…` / `#BUSY!` are transient: wait for the
   refresh command's own terminal status (the bridge command carries its own timeout —
   do not invent a longer wait around it), then re-read. **Bound the retry**: at most a
   couple of re-reads after terminal status. If sentinels still show, treat it as a
   failed refresh and handle it per item 1 — report the range as unresolved and stop.
   Never loop waiting for a value that may never arrive; an in-progress-looking cell
   that never resolves is indistinguishable from a hung listener, and the user is
   sitting in front of the workbook. `Missing` after a refresh that
   completed is **terminal** — the formula resolved to nothing, which almost always
   means a dimension value that doesn't match the live data. Re-check that row's
   values against the registry from Phase 2 and fix the formula; repeating the refresh
   will return the same result. Either way, name the exact cells and the sentinel each
   one shows rather than leaving them for the user to find.
4. **Only values you have read back after a successful refresh may be quoted.** Never
   report a figure sourced from the MCP aggregation you used during discovery as
   though it were the cell's value — if the cell has not resolved, the honest report
   is that it has not resolved.
