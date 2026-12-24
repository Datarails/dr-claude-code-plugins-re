# get-formula — applying a design

Part of the `get-formula` skill; `SKILL.md` sends you here before the first styled cell. Step numbers refer to `SKILL.md`.

## Datarails Brand Styling — the `default` design

This is the design used when the user picks **Datarails default** in Step 6.5 (or when no
one is there to ask). If they picked a report to mirror, this section is superseded by the
extracted profile — see the next section.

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

## Applying a design

`references/report-designs.md` holds every preset — `datarails-default`, the `ocean`
family, the `genesis` family, `plain` — each with its palette, band structure, geometry and
formatting. **Read it when the chosen design is anything but `datarails-default`**, and
apply one preset whole. Do not blend two, and do not carry a facet you did not read: half
of Genesis over half of Ocean is neither.

### A preset is fills, heights and images — not fonts and number formats

**This is the step that has actually failed in production.** A run applied the fonts and
the number formats, skipped the fills, the row heights and the logo, and reported the
Ocean look as delivered. What the user saw was black text on white, and they said so:
*"it doesn't look like Ocean design"*, *"design colors and logos are still missing"*,
*"there are no colors"*. Fonts are the least visible half of these designs.

Apply a preset in this order, and do not report until all five are done:

1. **Column widths**, including the hairline gutters. They are structural — a 0.4-wide
   gutter carrying a navy rule is what separates one period block from the next.
2. **Row heights** for the header band and its thin spacer rows. Ocean's 4.5 / 3.75 / 8.25
   spacers are what make the bands read as bands rather than as one striped mass.
3. **Merges, then fills.** Each variant's table lists its **merged ranges** — recreate
   them first (`sh.getRange("D1:G1").merge()`), because a merged range renders with its
   *anchor* cell's fill. Then fill **every cell in the block** — bands, page canvas,
   gutters, spacer rows, white data cells, subtotal stripes. *Every* cell: an unfilled
   cell renders Excel white and punches a hole in the card. Fill by range, not cell by
   cell.
4. **Fonts, colours, indents, borders, number formats** per the preset's formatting table,
   then the **Layout hygiene** rules in that file: group labels centred across their block
   (Center Across Selection, not a merge), a scenario-row header on **every** column
   including Δ and % Δ, and **no helper columns on the report sheet**.
5. **Logos** from the base64 under **Asset bytes** in `references/report-designs.md`, at native size. **Both families have one** —
   Ocean places two (a white mark on the navy band plus a footer), Genesis places one
   (the wordmark, in its *header*, and **not** Ocean's white mark, which is invisible on
   Genesis's light canvas). Never scale them — a stretched logo was a specific user
   complaint. See **Logos** in the preset file for which asset goes where.

**The band tables show rendered fills, with merges already expanded.** A row that reads
`A:N 001F37` is a solid navy band — paint the whole span and merge what the table says to
merge. (Reading the source workbooks directly reports merged cells as unfilled, which once
put white gaps in the title band; the tables correct for that, so trust them over a raw
read.)

**Each variant has its own band table — read yours.** `ocean`'s spacer heights, rule
column and data-cell white are not shared: `ocean-ebitda` has no rule at all, `ocean-bs`
uses a different white and two rules, `ocean-cf` puts its rule elsewhere and keeps
gridlines on, `ocean-summary` has no title band, and `genesis` leaves its report body
**unfilled** on purpose. "Paint the page" against a design that paints nothing is as wrong
as dropping a banner. The tables are generated from the source workbooks and verified against
them; `--` in one means *no fill*, which you must not paint.

**Colours in the preset file are already resolved hex.** Do not re-derive them from the
source workbooks: Ocean's palette lives in the workbook *theme*, and openpyxl reports theme
colours as `None`, which is precisely how the palette got dropped the first time. The
reference file documents the trap; the hexes there are correct as written.

The `ocean-*` and `genesis` presets were extracted from the shipped Datarails Template
Library workbooks, so choosing them is genuinely "build it in the Datarails template style"
— no file to open, nothing to fetch, and no risk of inventing a look and calling it ours.
`KPI for Dashboard` is deliberately **not** a preset (it is a widget-authoring workbook, not
a report design — the reference file says what to tell a user who asks for it by name).

### Option 4: mirroring a sheet in the open workbook

Only when the user named a sheet **in the workbook they already have open**. Read a
representative slice with `execute_office_js` — the header rows, one label cell, one data
cell, one subtotal row, the date-header row — and capture: grid origin, header/banner rows,
fonts per role, fills, number-format strings, totals treatment, indentation, date format,
column widths, gridlines and freeze position. That slice characterises the look and is
cheap; reading the whole sheet is not.

**Copy the design, never the content.** Take formatting, geometry and number formats. Do
**not** copy the source's row labels, values or formulas — rows come from
`<row_level_field>`'s validated registry, every number from a fresh DR.GET. A mirrored
report that inherits the source's hardcoded account names is wrong even when it looks
right.

If the named sheet is not in this workbook, say so and offer the presets — do not ask the
user to go open it.

### Verify the design before you report it

**Read the block back and compare it against the preset — do not report a design from the
instructions you intended to follow.** This is not the generic write-then-read rule; it is
specific, because a design failure is invisible to a value read: every number can be right
while the sheet looks nothing like the template. A run that skipped this told the user the
design matched, and was told *"not true"*, then *"now look at the template and check if it
matches"*.

Read back, for a representative slice (a band row, a spacer row, a gutter cell, an item
row, a data cell, a subtotal row):

| Check | Fails as |
|---|---|
| Band rows carry the band fill | black-on-white header |
| Body cells carry the page fill | patchy white holes in the card |
| Data cells carry the data fill | data does not stand out from the page |
| Subtotal rows carry their stripe | totals read as ordinary rows |
| Gutter column carries its rule | period blocks run together |
| Row heights match the band table | bands look like one striped mass |
| Fonts, colours, indents, formats | wrong family / everything black |
| Logo present and at native size | missing, or stretched |

Then **report what you actually observed**, naming the preset and variant. State any facet
you could not apply — a font that is not installed, an image the surface cannot insert —
rather than leaving it to be discovered. Never describe a design as matching the template
on the strength of having written the instructions; say what you read back. If a check
fails, fix it and re-read before reporting.

For a mirrored sheet, the same applies against the source sheet's own facets.

Read the properties back (font name on each merged anchor, border edges on one item row,
`columnWidth` in points) rather than trusting a screenshot.
