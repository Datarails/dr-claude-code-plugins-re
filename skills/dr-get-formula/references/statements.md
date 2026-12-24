# get-formula — balance sheet and cash flow

Part of the `get-formula` skill; `SKILL.md` sends you here for `--type balance-sheet` and `--type cash-flow`. Step numbers refer to `SKILL.md`.

### Phase 3B: Balance-sheet construction (`--type balance-sheet`)

A balance sheet is **not a P&L with different rows.** Three things differ, and each is a
correctness matter rather than a layout preference.

#### The row axis is inverted

In the P&L types the account level supplies the **row labels** and is referenced from the
formula as a cell. In the balance sheet the account group is a **literal** that scopes the
section, and the *line items within it* come from `<report_field>`:

```
=DR.GET(<value_function>, "[<account_group_field>]", "<group literal>",
                          "[<report_field>]", $B{row},
                          "[<date_field>]", {col}$6,
                          "[<scenario_field>]", $D$7)
```

So `<row_level_field>` and the Step 6.5a level question **do not apply** to
`--type balance-sheet`. Skip that half of the question and say so; asking someone to pick a
P&L grain for a balance sheet is a confusing question with no right answer.

#### Discover the balance-sheet groups — never hardcode them

The groups are values of an account-group field (the observed template uses an
`Account Group L2`-style field). **Which values are balance-sheet groups is per-org and
must be discovered**, exactly like every other dimension value in this skill:

1. Take the distinct values of `<account_group_field>` (Phase 2's distinct call).
2. Split balance-sheet groups from P&L groups. Prefer a **structural** signal when the
   schema offers one — a parent level (`L1`/`L0`) or a statement/report-type field whose
   values separate balance-sheet accounts from income-statement accounts. Bind it the same
   way Step 2 binds fields, by case-insensitive match on alias/name.
3. **Only if no structural signal exists**, fall back to matching the group names
   (`/asset/i`, `/liabilit/i`, `/equity/i`). This is a sanctioned runtime heuristic, not a
   hardcoded list — it reads the org's own values and never invents one.
4. Order them **Assets → Liabilities → Equity**, current before non-current within each
   (`/current/i` and not `/non.?current/i` first). If ordering cannot be determined, keep
   the discovered order and say so rather than guessing an accounting sequence.

If step 2 and step 3 both fail to identify any balance-sheet group, **stop and ask** which
groups belong on the balance sheet. Do not build a statement out of every group you found.

#### Check the Data Type dimension before trusting any balance

If the org's schema has a `<data_type_field>` (bind it as Phase 3C does —
`data type` → `data_type`), **the balance-sheet formulas above have no filter on it**, so
each cell is whatever DR.GET's sum over that dimension produces. On the observed tenant
that happens to yield a closing balance, because the data splits into an opening balance
plus period activity and summing them is the balance. **That is a property of that tenant,
not a guarantee.**

So: discover the field's distinct values and check the shape before building.

| What you find | Do |
|---|---|
| No `<data_type_field>` in the schema | Proceed — nothing to filter, the amount column is the balance |
| Exactly an opening-balance value + a movement value (`/beginning\|opening/i` and `/activity\|movement\|delta\|change/i`) | Proceed — their sum is the closing balance |
| Any other shape — movement only, or extra values you cannot classify | **Stop and say so** |

The third case is the dangerous one: with activity only, every figure is a *movement*
presented as a *balance*. It still produces numbers, and the tie-out can pass or fail for
reasons unrelated to the group split — so a passing balance check would be meaningless
rather than reassuring.

#### The three-tier row tree

| Tier | Source | Ocean formatting |
|---|---|---|
| Section (`Assets`, `Liabilities`, `Shareholders' Equity`) | the top-level split from discovery | Poppins 12, indent 0 |
| Sub-section (`Current Assets`, `Long Term Liabilities`, …) | each `<account_group_field>` value | Poppins 10, indent 0 |
| Line item | each `<report_field>` value mapped to that group (Step 5's parent→child call, with the group as parent) | Poppins 8, `7F7F7F`, indent 3 |

Subtotals and totals are Excel formulas, never DR.GET:

| Line | Formula |
|---|---|
| `Total <sub-section>` | `=IFERROR(SUM(<first..last of that group>),"NA")` |
| `Total Assets` | `= <sum of the asset sub-section totals>` |
| `Total Liabilities` | `= <sum of the liability sub-section totals>` |
| `Total Equity` | `= <sum of the equity sub-section totals>` |
| `Total Liabilities & Equity` | `= Total Liabilities + Total Equity` |

Leave a blank row between the last item of a group and its `Total` row, and span the SUM
from the sub-section header row through that blank — the source templates do this, and it
makes an inserted row fall inside the total automatically.

#### The balance check is mandatory here — and blank must not mean "fine"

The source template's tie-out is:

```
=IFERROR(IF(ABS(<total_assets> - <total_liabilities_and_equity>)<1,"","OUT OF BALANCE"),"")
```

**That cell cannot tell "balanced" from "broken."** The subtotals feeding it are
`=IFERROR(SUM(…),"NA")`, so any upstream error — or an `"NA"` text flowing into a `+`
total — makes the tie-out fall to its own `IFERROR` branch and render **blank**, which is
exactly what "balanced" looks like. A broken sheet would be read back and reported as
balanced.

So write it with a **visible** failure branch:

```
=IF(ISNUMBER(<total_assets>)*ISNUMBER(<total_liabilities_and_equity>),
    IF(ABS(<total_assets>-<total_liabilities_and_equity>)<1,"BALANCED","OUT OF BALANCE"),
    "CHECK - totals not numeric")
```

Three distinguishable states, none of them blank.

**And do not rely on that cell alone.** Read back **`<total_assets>` and
`<total_liabilities_and_equity>` themselves**, confirm both are numeric, and compare them
in your own report. A blank or stale tie-out cell then cannot masquerade as a pass. Never
present a balance sheet without stating whether it balanced *and* the two totals you
compared.

#### Signs — one policy, shared with the cash flow

**DR.GET cells stay bare in every statement. All sign handling lives in the Excel
arithmetic that aggregates them, and the sign of each contributing row is visible in that
formula.** This is the single policy for Phase 3B and Phase 3C; neither statement negates a
DR.GET cell.

Two reasons it is the aggregation and not the cell:

- A DR.GET cell returns text sentinels (`Missing`, `Loading…`) before and during refresh.
  Negating one turns that text into `#VALUE!`, which destroys exactly the signal the
  refresh and read-back checks look for — a cell reading `Missing` is diagnosable, a cell
  reading `#VALUE!` is not.
- One policy across both statements means a reviewer does not have to hold two conventions
  in mind, and the line items always sum to their totals as written.

Write the totals so each row's sign is explicit rather than hidden in a blanket negation:

```
Total Liabilities & Equity  = <liab subtotal> + <equity subtotal>          (stored positive)
Total Liabilities & Equity  = -<liab subtotal> - <equity subtotal>         (stored negative)
```

**Which one is a question about the data, not an assumption.** Orgs differ on whether
liabilities and equity are stored negative. After the first refresh, compare `Total Assets`
against the liability + equity side. Equal → stored positive. Equal and opposite → stored
negative; use the second form and **say in Step 9 that you did**. If neither orientation
balances, the problem is the **group split**, not the signs — report the imbalance and the
groups you used. Never flip signs line by line until something ties: that yields a
statement that balances and is still wrong.

#### Period semantics

A balance sheet is a **point-in-time** balance, not a period sum. The source templates pass
a single `<date_field>` value per column exactly as the P&L types do, so the grammar is
unchanged — but the comparison column is a **prior period balance**, not a prior-period
total: `ocean-bs` uses `=EOMONTH(D6,-1)` (prior month), where the P&L variants use `-12`.
Follow the preset's geometry table for which comparison the design expects.

### Phase 3C: Cash-flow construction (`--type cash-flow`)

An indirect-method cash flow, grounded in the shipped `Cash Flow - Ocean style` workbook.
It reuses the balance sheet's group discovery (Phase 3B) and adds two dimensions.

#### Two extra dimensions, both discovered

| Bind | Match on alias/name | Carries |
|---|---|---|
| `<data_type_field>` | `data type` → `data_type` | **movement vs balance.** One value means the period's movement, another the opening balance |
| `<kpi_field>` | `dr_kpi` → `dr kpi` → `kpi` | named metrics (depreciation, cash) that are not account-group lines |

**`DR_KPI` is a dimension, not a function.** The XL function stays `<value_function>`; the
KPI name goes in as a dimension value. Do not look for a second function token.

Discover the `<data_type_field>` **values** with the Phase 2 distinct call — do not assume
their spelling. You need two, identified from the org's own values:

- the **movement** value (the observed template uses `Activity`) — matches `/activity|movement|delta|change/i`
- the **opening-balance** value (observed: `Beginning Balance`) — matches `/beginning|opening/i`

If either is missing, **stop and say which**: without a movement value there is no cash
flow to compute, and a statement built from balances instead of movements would be wrong
in a way that still produces numbers.

Likewise bind `<account_group_l1_field>` (`^dr_acc_l1$` → `account group l1` → `account_group_l1`) and
discover its income-statement values (observed: `REVENUE`, `EXPENSE`) — Net Income is
derived from them. **`revenue - expense` assumes both are stored positive** — the same
assumption Phase 3B forbids making about liabilities. Check it the same way: if the derived
Net Income is the negative of what the P&L reports for the period, the org stores one side
signed, so use `revenue + expense` and say so. If neither form reconciles, report that
rather than picking the one that looks right. This is the same structural signal Phase 3B prefers for splitting
balance-sheet groups from P&L groups; if you found it there, reuse it.

#### Statement structure

| Row | How it is built |
|---|---|
| **Net Income** | two **bare** cells — `DR.GET(…"[<l1>]","<revenue>")` and `DR.GET(…"[<l1>]","<expense>")` — in a scratch column, with `= <revenue cell> - <expense cell>` on the Net Income row |
| Non-cash add-backs | `DR.GET(…"[<kpi_field>]", $B{row})` — the row label *is* the KPI name |
| Working-capital movements | `DR.GET(…"[<data_type>]","<movement>", "[<group>]","<group literal>", "[<report_field>]", $B{row})` |
| **Operating Cash Flow** | `= NetIncome + addbacks + SUM(working-capital rows)` |
| Investing movements | as working capital, over the non-current asset groups |
| **Total Investing** | `= SUM(investing rows)` |
| **Free Cash Flow** | `= Operating + Investing` |
| Financing movements | as working capital, over liability / equity groups |
| **Total Financing** | `= SUM(financing rows)` |
| **Total Cash Flow** | `= Free Cash Flow + Total Financing` |
| Cash — beginning | `DR.GET(…"[<data_type>]","<opening value>", "[<kpi_field>]","<cash KPI>")` |
| Cash — ending | `DR.GET(…"[<kpi_field>]","<cash KPI>")` — **no** `<data_type>` |
| Cash change | `= ending - beginning` |
| **Gap** | `= Total Cash Flow - Cash change` |

#### Signs follow the group — and live in the totals, not the cells

An increase in an **asset** consumes cash; an increase in a **liability or equity**
provides it. **Derive the sign from the discovered group, never from a hardcoded line
list.**

The source template carries the sign with a leading minus on the asset cells
(`=-DR.GET(…)`). **Do not copy that.** DR.GET returns text sentinels (`Missing`,
`Loading…`) before and during refresh, and arithmetic on a text sentinel yields `#VALUE!`
— which the read-back cannot diagnose and which is not treated as transient. A cell
reading `Missing` tells you to re-check a dimension value; a cell reading `#VALUE!` tells
you nothing. This is the same policy Phase 3B uses, and it is why the authoring contract
bans a leading minus alongside `IFERROR`.

So: **every movement cell is a bare DR.GET of the raw movement**, and the subtotal carries
the signs explicitly, one term per row:

```
Operating Cash Flow = <net income> + <addback rows> - <asset movement rows> + <liability movement rows>
Total Investing     = - <non-current asset movement rows>
Total Financing     = + <non-current liability and equity movement rows>
```

Write the terms out rather than `SUM`-ming a range, so each row's sign is visible in the
formula and the line items still tie to the total as displayed.

**Capex:** the template's fixed-asset line also subtracts the depreciation add-back so it
reads as capex rather than gross movement. Keep that as arithmetic in the investing
subtotal (`- <fixed asset movement> - <D&A row>`), not in a cell. If no depreciation
add-back was discovered, use the plain movement and say so.

#### Which group belongs in which section

Left vague, this produces a non-zero Gap that looks like a sign error and is not. Map the
discovered groups explicitly:

| Section | Groups |
|---|---|
| Working capital (inside Operating) | **current** asset groups **excluding cash**, plus **current** liability groups |
| Investing | **non-current** asset groups |
| Financing | **non-current** liability groups, plus equity **excluding current-period earnings** |

Three exclusions, each of which otherwise double-counts and shows up only as a Gap:

- **Cash itself is never a working-capital line.** Its movement *is* what the statement
  explains; including it counts the answer as one of the inputs. Identify the cash group or
  line by the same `<kpi_field>` value used for the beginning/ending balances — discover
  that value by matching `/^cash/i` against the field's distinct values, and if none
  matches, **stop and ask** rather than guessing which line is cash.
- **Current liabilities belong to working capital, not financing.** Financing takes only
  the non-current liability groups.
- **Current-period earnings are already in Net Income.** If the equity groups carry a
  retained-earnings or current-year-earnings value, exclude it from financing or the period
  profit is counted twice. Where the split cannot be determined from the discovered values,
  say so and leave it out, naming what you excluded.

#### The Gap check is mandatory

`Total Cash Flow - Cash change` must be ~0. It is the cash-flow equivalent of the balance
sheet's tie-out and the only self-check this statement has:

- **Read it back and report it**, always — never present a cash flow without saying whether
  it tied.
- A non-zero Gap usually means a movement line was missed, double-counted, or given the
  wrong sign. **Report the gap and the groups you used**; do not flip signs line by line
  until it closes, which produces a statement that ties and is still wrong.

#### Period semantics

Every line except the opening cash balance is a **period movement**, which is what the
`<data_type_field>` movement value selects. The comparison column in `ocean-cf` is the
prior *year* (`EOMONTH(…,-12)`), unlike the balance sheet's prior month — follow the
preset's geometry.
