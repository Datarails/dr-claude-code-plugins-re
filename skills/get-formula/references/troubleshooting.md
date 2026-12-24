# get-formula — troubleshooting

Part of the `get-formula` skill. Step numbers refer to `SKILL.md`.

## Troubleshooting

**Every DR cell refreshes to `0`, or every cell reads `#VALUE!`.** Both are the same
root cause: the function is not registered in the workbook. `#VALUE!` is what a *fresh*
workbook shows — with no widget behind the token Excel autocorrects it to the built-in
`VALUE()`, and an add-in refresh does not repair it. A silent grid of `0` is the variant
produced by a hand-made defined name, which satisfies the parser without registering
anything. It is almost always a hand-created `Value` defined name on a live workbook —
that satisfies the formula parser but registers no widget. Confirm with `evaluate_drget`,
which reports `Widget not found: '<token>'`. Fix by registering through the bridge
(register through the bridge — Step 7-A, steps 1-3) and refreshing; remove the hand-made name.
The openpyxl defined-name step is **file mode only**.

**"Not authenticated" error**
- Connect via Connectors UI ("+" > Connectors > Datarails > Connect)

**No table matches the financials pattern in Step 2**
- List the tables you found and ask the user which one holds their P&L /
  financial data, then continue with that table.

**A field can't be bound in Step 2 (e.g. no scenario cycle / planning field)**
- For report types that don't use it, ignore it. For `--type budget` /
  `--type variance`, ask the user which field to use, or fall back to a
  single-scenario formula pattern.

**`Value` turned into Excel's `VALUE` function after opening the workbook**
- The workbook was generated without the `Value` defined name, so Excel
  autocorrected the unknown token to its built-in `VALUE()` function.
- Regenerate with this skill — it now always writes the defined name and
  verifies it after saving. To repair an existing file instead: add a
  workbook-scoped name `Value` referring to `="Value"`, then restore each
  formula's first argument to the bare token `Value`.

**DR.GET formulas return 0 or errors when opened in Excel**
- Verify the Datarails Excel Add-in is active
- Check that dimension values match exactly (case-sensitive, exact spelling)
- Re-run the skill to re-validate values against live data

**Cells written in-sheet still read `Missing` after the refresh**
- `Missing` is the add-in's "this combination resolved to nothing" sentinel, not a
  loading state — a second refresh will not clear it. Check the dimension values in
  that row/column against the Phase 2 registry; a value the live table doesn't carry
  is the usual cause.
- If the refresh itself never ran, that is the bug, not the formula. A native Excel
  recalc (F9, `calculate()`) does not pull Datarails data and leaves `Missing` in
  place. Only an agent refresh through the bridge resolves DR cells.
- Do not report the numbers you pulled during discovery as if they were the cell
  values. They came from the MCP aggregation, not from the sheet, and quoting them
  hides an unresolved grid behind correct-looking figures.

**The user asked for a file but the skill is running in Claude for Excel**
- File generation needs `Bash` + `openpyxl`; that surface has neither, so the request
  cannot be honoured there. Say so and stop.
- Do **not** substitute in-sheet mode — writing into their live workbook is a different
  and irreversible deliverable, not a smaller version of the one they asked for. Offer it
  as a choice, or point them at Claude Code where file output works.

**In-sheet numbers look plausible but are wrong across the whole block**
- Check where the block was written. The formula patterns and Cell reference map assume
  an A1 origin; placed anywhere else, `$B$1` / `$B$2` / `$B$3` / `{col}$5` point at
  whatever that sheet already holds and every cell resolves against the wrong parameters,
  with nothing visibly failing.
- This is why in-sheet mode always writes a new sheet at A1 (Step 7-A). If a block ended
  up in an existing sheet, that path was not followed — rewrite it to a new sheet rather
  than trying to patch the references.

**A refresh changed cells the skill didn't write**
- It should not be possible on this path: in-sheet mode writes a new sheet and refreshes
  only that range, so the scope holds nothing but cells the skill just created, and no
  pre-existing formula can depend on a sheet that did not exist a moment ago.
- If it happened, a whole-workbook `refresh_ribbon` was used instead of
  `refresh_selected_cells_ribbon`. That repulls every DR cell in the file, and any that
  were stale will move — a real change to the user's model. Report every value that
  moved, and use the scoped command next time.

**A distinct-values call errors**
- Use `execute_operation(name="start_distinct_values_by_alias", params={"alias": …, "field_alias": …})`
  / `execute_operation(name="start_distinct_values_by_id", params={"id": "<table_id>", "field_id": "<field_id>"})`.
  The result comes back in the same call; an answer of `{"status": "running", "resume_token": …}`
  means re-call the same operation with `params={"resume_token": "<token>"}` only — not an
  error. An `invalid_params` error naming the token means start again without it. If the
  call itself errors, the skill falls back to sampling rows (the `get_data_by_alias` /
  `get_data_by_id` operations, `field_names` / `field_ids` comma-separated, `limit` ≤ 1000)
  or aggregation group keys for value discovery.

**Missing dimension values**
- The live data may not contain all expected categories
- Check with `/dr-query` to investigate the table directly

**Date headers show numbers instead of month names**
- The serial numbers are correct; apply `MMM-YY` number format in Excel
- The generated workbook should already have this format applied
