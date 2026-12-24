# get-formula — file build (openpyxl)

Part of the `get-formula` skill; `SKILL.md` sends you here in file mode. Step numbers refer to `SKILL.md`; the design steps are in `references/design.md`.

#### Step 7-B: File generation with openpyxl

Use Bash to run a Python script (inline or from file) that generates the workbook using openpyxl.

Apply the preset chosen in Step 6.5b from `references/report-designs.md`, geometry
included. File mode cannot offer option 4 (mirroring an open sheet — there is no open
workbook), so on a `--design <sheet>` request in file mode, say that and offer the presets.

**First line of workbook setup — before writing any formula:** add the defined name for
`<value_function>` (`wb.defined_names.add(DefinedName("<value_function>",
attr_text='"<value_function>"'))`, see the Syntax Reference). Without it, Excel autocorrects
the bare token to its built-in `VALUE` function on open and every DR.GET formula in the
file breaks.

**This is the file-mode half of the token check, and it is the opposite of the in-sheet
rule.** Here you *create* the name, because there is no add-in to register a widget with —
the file resolves when it is opened with the add-in active. In-sheet you must never create
it (Step 7-A). Verify presence *and* value the same way: referring to the string constant
`"<value_function>"` is correct; referring to a range, another literal or a formula means
**stop and ask**, since the formulas would resolve against whatever it points at.

**Workbook Structure by Report Type:**

##### `--type summary` (Summary P&L)
- **Parameter cells** (Row 1-3): Scenario, Scenario Cycle, Planning Scenario
- **Date headers** (Row 5): EOM serial dates formatted as MMM-YY
- **P&L rows** (Row 6+): One row per `<row_level_field>` value (from registry)
- **Calculated rows**: Gross Profit, Total OpEx, Operating Income, Net Income — derived
  from the chosen level's own row groups (Step 6.5a), not from L1.5 names
- **Two sheets**: Actuals, Budget

##### `--type detail` (Departmental Detail)
- Same parameter/date structure as summary
- Rows grouped by `<row_level_field>` parent with the next-finer level's children indented
- Subtotal rows per `<row_level_field>` group

##### `--type budget` (Budget Template)
- Scenario pre-set to the forecast-like scenario value discovered in Step 4
- Scenario Cycle defaults to the current cycle from the registry (e.g. `0+12`, if the org uses cycles)
- Planning Scenario defaults to a planning-scenario value discovered in Step 4
- All `<row_level_field>` line items with monthly columns

##### `--type balance-sheet` (Balance Sheet)

Structure and discovery are in **Phase 3B** (`references/statements.md`) — the row axis is built differently from
every P&L type, so it does not reduce to a row list here.

##### `--type cash-flow` (Cash Flow, indirect method)

Structure and discovery are in **Phase 3C** (`references/statements.md`).

##### `--type variance` (Actuals vs Budget)
- Two formula blocks: Actuals and Budget
- Variance columns (Actual - Budget) as Excel formulas (not DR.GET)
- Variance % columns

#### Step 8-B: Save Output & Verify (file mode)

Save to `tmp/DR_GET_<type>_<YEAR>.xlsx` or the user-specified `--output` path.

Then re-open the saved file and verify it before reporting success:

Both assertions check `<value_function>` — the token discovered in Step 2.3 — not the
literal `Value`. On an org whose function is `Value_BS`, hardcoding `Value` here verifies
a name the formulas never use: the check passes and the workbook is broken.

```python
token = value_function            # from Step 2.3; "Value" only if that is what was discovered
check = openpyxl.load_workbook(out_path)
assert token in check.defined_names, f"defined name '{token}' is missing — Excel will autocorrect the token to VALUE()"
for ws in check.worksheets:
    for row in ws.iter_rows():
        for c in row:
            if isinstance(c.value, str) and "DR.GET" in c.value:
                assert c.value.replace(" ", "").startswith(f"=DR.GET({token},"), \
                    f"bad DR.GET formula in {ws.title}!{c.coordinate}"
```

If either assertion fails, fix the workbook and re-save — do not hand the
user a file that fails verification.
