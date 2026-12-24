# Changelog

Release notes for the Datarails Finance OS plugin for Claude.

## [Unreleased] — discovery mode

### Changed

- **The skills call Datarails through `search_operations` and `execute_operation`.** For an
  organization with discovery mode on, the connector offers these two tools instead of the named
  data tools. Every data step now runs the operation of the same name with its own parameters
  (table id as `id`, request bodies in `body`). Aggregations and distinct values return their
  result in one call, or a `resume_token` to keep waiting. Aggregation grand totals are read from
  `metadata.totals`, and they are exact for every aggregation type. Business-metric reads always
  name their period, because the operation defaults to days. Steps that relied on a tool with no
  operation (server-side XL function evaluation, file download, SQL) take a stated fallback. The
  operation map is in `docs/discovery-mode.md`.

## [3.11.4] — 2026-12-01

### Changed

- **The formula-workbook skill is organised into smaller files.** Building statements, designs and
  workbooks works the same way; the detailed steps are now read when they are needed.

## [3.11.3] — 2026-12-01
### Changed

- **Report designs: Ocean and Genesis are offered by name again.** When you build a statement,
  Claude offers Datarails default, Ocean, Genesis, a sheet already in your workbook to copy, or
  plain values, as before.

### Removed

- **The official Datarails template designs (DR SC Style) are not in this version.** They will
  return in a later release.

## [3.11.2] — 2026-12-01
### Changed

- **The report logos are stored as shorter lines.** Nothing changes in how reports look; the
  logos are the same images.

## [3.11.1] — 2026-11-29
### Changed

- **Packaging updates for the Claude plugin directory.** Two report logos are now carried
  inside the plugin's instructions instead of as separate image files, and the plugin's
  skill descriptions drop internal-only settings. Nothing changes in what the skills do or
  how reports look.

## [3.11.0] — 2026-11-29

### Changed

- **Claude adds the Datarails link sheet only when you ask for a Datarails action.** The
  Datarails add-in talks to Claude through a hidden sheet in your workbook. Claude now adds
  that sheet itself, the first time you ask for a Datarails action on the workbook, such as a
  refresh, a drill-down or inserting a DR function. Checking whether you are in Excel no longer
  adds it. If no Datarails add-in answers, Claude leaves the empty hidden sheet in place and
  tells you what to check: that you're signed in to Datarails in the add-in, and that the
  Datarails agent feature is enabled for your organization. This prepares for add-in releases
  that stop adding the sheet to every workbook they open.

- **Claude Code asks before the plugin uses a tool.** The plugin's skills no longer
  pre-approve tools beyond reading files. The first time a skill needs the Datarails
  connector, Python to build a workbook, a file write or a step in Excel, Claude Code asks you,
  and you can allow it for the rest of the session or always. What the skills can do is
  unchanged.

## [3.7.5] — 2026-10-25
This release is about financial statements in the Datarails look: balance
sheets and cash flow statements join the P&L, and reports built in a Datarails
template now come out matching the template, colours and logo included.

### Added

- **Balance sheets.** Claude can now build a balance sheet from your Datarails
  data, in the Datarails balance-sheet design — grouped into assets, liabilities
  and equity with subtotals, and a check that the statement actually balances,
  reported every time rather than left for you to spot.

- **Cash flow statements.** Claude can now build an indirect-method cash flow —
  net income, non-cash add-backs, working capital, investing and financing, and
  the reconciliation to the cash movement. It reports whether the statement ties,
  and says so plainly when it does not rather than adjusting figures until it
  does.

- **The official Datarails report templates, built for you in the open
  workbook.** Ask for a report "in the Datarails template" and Claude now builds
  it to the exact design of the official DR SC Style templates — P&L EBITDA,
  Balance Sheet, Cash Flow, Financial Statement Summary and KPIs for Dashboard,
  each with its sheet variants (year over year, budget vs actual, rolling twelve
  months and more). Layout, colours, fonts, column widths and logos all come
  with the plugin, so there is nothing to download or attach. Where an official
  template has a formula mistake, Claude builds the corrected version and tells
  you what it changed.

- **A consistent look for what the templates don't cover.** Charts, extra tabs
  with no template, and the sheet a drill-down creates now follow one Datarails
  house style — colours, number formats and chart layout — instead of whatever
  default the moment produced.

- **Year-to-date columns.** Claude can now build a year-to-date column, and where
  the year-to-date function's exact behaviour can't be confirmed for your
  workbook it builds the figure from monthly values instead and tells you it
  did, rather than guessing at which year the total covers.

### Fixed

- **Datarails-template reports now carry the template's colours and logo.** Asking
  for a P&L in a Datarails template design could produce a black-and-white
  version of the layout — the right structure with none of the design. The
  template palettes and logos are now applied by default, so a Datarails-template
  report looks like the template. If something genuinely can't be applied on
  your machine — a font that isn't installed, for instance — Claude tells you
  instead of leaving it out quietly.

- **`DR.GET` cells written into an open workbook could all refresh to zero.** In
  some cases Claude set the Datarails function up in a way that let the formulas
  parse but return nothing, so an entire report came back as zeros with no error
  shown. Claude now checks that the function actually resolves — writing a single
  cell and reading it back before building the rest — so a report that would have
  come back empty stops and says so instead.

- **Report columns and totals come out right the first time more often.** Claude now
  knows what each column of a Datarails template is for — current period, prior-year
  comparison, variance — rather than only how wide it should be, so it stops putting
  the right numbers in the wrong places. Period titles that used to show as `#######`
  now fit.

- **Reports are laid out like reports.** Column-group titles are centred over the
  columns they describe, every column is labelled — including the variance
  columns, which could previously arrive with no header — and any working
  calculations go on a separate, clearly labelled sheet instead of hidden columns
  inside your report.

- **Asking for a monthly trend in a template design now gets a question, not a
  guess.** The Datarails template layouts compare a period against a prior period;
  they are not twelve-month trends. Claude now asks which you want instead of
  stretching one into the other.

- **Account groups are found on standard Datarails financials tables.** When
  building a P&L at a chosen account level, Claude could miss the account-group
  fields on a standard financials table and fall back to matching them by
  display name. It now looks them up by their standard names first.

- **Waiting on the Excel Add-In no longer stalls inside a single step.** Claude
  checks back on a running Add-In command across separate steps instead of trying
  to pause and re-check inside one, which could fail or hang without ever seeing
  the result.

## [3.5.0] — 2026-09-22
This release brings Datarails workbook operations — refresh, drill-down,
inserting functions, publishing — into Claude for the first time. It is also
about the accuracy of totals on large result sets, and about the plugin working
properly when you run it inside Excel.

### Added

- **Claude can now act on the workbook you have open.** Until now the plugin
  could answer questions about your Datarails data and build files for you, but
  anything touching the workbook in front of you — refreshing the numbers,
  drilling into a cell, inserting a `DR.GET` function, publishing a range,
  connecting or submitting — had to be done by hand. Those operations now run
  through the Datarails Excel Add-In, so you can just ask: "refresh", "what's
  behind this cell", "insert the revenue function at D2". Claude reads the
  command catalog from the Add-In itself at runtime, so it always matches the
  version you have installed rather than a list that can fall behind. It needs
  the Add-In loaded; without it, the plugin behaves exactly as before and
  produces files instead.
- **Claude tells you when the Add-In has stopped listening.** The Add-In's
  bridge can quietly detach mid-session — a closed task pane, a suspended tab —
  after which a request would sit unanswered and Claude would wait on it until
  it ran out of time, with nothing on screen to explain the pause. Claude now
  checks that the Add-In is alive before waiting, and if it is not, says so and
  asks you to reopen the task pane instead of hanging.


- **You are asked how a multi-period grid should be laid out before it is
  built.** Nothing previously required confirming the shape of a multi-period
  comparison, so a layout was chosen silently and your first sight of it was
  the finished sheet — and a wrong guess means rebuilding it, not reformatting
  it. The variance workflow now settles the layout with you first.
- **Drill-down says what it will leave behind before it runs.** Each drill adds
  a worksheet that stays in the workbook afterwards. The skill now tells you
  that up front and helps you keep or clear those sheets when you are done.
- **Formula building can write into the workbook you have open.** It previously
  produced formulas for you to place yourself. It can now insert them into the
  open workbook, refresh them, and read the values back, so what it reports is
  what the sheet actually shows.

### Changed

- **The formula authoring rules cover the whole retrieval family.** The rules
  that governed `DR.GET` apply equally to the period variants `DR.MTD`,
  `DR.QTD` and `DR.YTD`, and now say so — a period formula is written and
  refreshed exactly like the base one.

### Fixed

- **Totals over large result sets are no longer under-counted.** When a query
  matched more rows than one response can carry, skills added up the rows they
  could see and presented that as the total. The figure was silently low, with
  nothing on screen to say it was partial — in one measured case a total built
  from 474 of 31,455 matching rows came to 21% of the true amount. Every skill
  that reports a total, a share or a percentage now reads the grand total the
  calculation engine returns alongside the rows, which covers all matching
  data however much of it came back. Sums, counts, minimums and maximums are
  exact this way.
- **Averages and distinct counts are derived correctly.** That grand total
  combines per-group results, which is right for a sum but wrong for an average
  (it would average the group averages, ignoring how many rows sit behind each)
  and wrong for a count of distinct values (a value appearing in several groups
  would be counted once per group). Measured against real data, those naive
  readings gave an average of 46,243 where the true figure was 26,052, and 14
  distinct values where there were 9. Averages are now derived from the total
  sum and total count, and distinct counts come from the dedicated lookup.
- **Drill-down works on a workbook that is not connected.** Drilling into a
  cell never required a connected workbook, but several skills said it did — so
  on a workbook reporting itself as unconnected they told you drill-down was
  unavailable and stopped, with the drill sitting there ready to run. Drilling
  now proceeds either way. A connection is still needed to create a dynamic
  range, which genuinely writes back.
- **A completed drill-down is no longer reported as a failure.** A drill writes
  its output to a new worksheet and returns an empty response; skills expecting
  the data in the response read that emptiness as an error and declared the
  drill failed after it had in fact succeeded. They now read the result from
  the sheet it was written to, and use the filter context in that sheet's first
  row to confirm the cell you meant was the cell drilled.
- **Formulas filled across a range are refreshed, not just the one you
  started from.** Copies of an already-resolved formula could stay pending and
  surface later as an error inside a total that summed them. The refresh now
  covers the whole written range, and figures are reported only once every cell
  in it has resolved to a number.
- **Workbook-producing skills behave correctly inside Excel.** The eight skills
  that build workbooks and decks — anomaly report, audit package, dashboard,
  departmental P&L, extract, insights deck, intelligence workbook and
  reconciliation — had no handling for running inside Excel and would take a
  route that only works outside it. Each now detects where it is running and
  chooses accordingly.

## [3.3.4] — 2026-08-09

The first release since 3.0.6. It focuses on the accuracy of the numbers the
skills report, and on making it clearer which skill answers which question.

### Fixed

- **Grouped query results are now read correctly.** Skills that summarise data
  by category, month, entity or account could previously double-count when a
  query grouped by more than one dimension, inflating totals, shares and
  trends. Every skill now reads these results correctly, so the figures it
  reports match the underlying data.
- **Table overviews profile your real business dimensions.** Asking for an
  overview of a table could return statistics about upload and mapping
  bookkeeping columns instead of your actual business fields. Overviews now
  always profile the dimensions that matter — accounts, scenario, entity,
  department, dates — and cover all of them rather than silently stopping at
  the first five.
- **Trends are computed at the right level.** In the financial-summary and
  intelligence workflows, a monthly trend built from data grouped by both month
  *and* account could treat a single account as the month's peak or repeat the
  same month when calculating growth. Both now total each month properly before
  computing direction, peaks and month-over-month change.
- **Data-quality checks count rows correctly.** Anomaly detection and the
  data-quality workbook derive their null rates, duplicate counts and
  rare-value thresholds from an accurate row total.
- **Audit evidence is scoped to the quarter you asked for.** The audit package
  applies its consistency checks to the audited quarter rather than the whole
  year, and its unmapped-account exception log now names the specific accounts
  involved — including cases where unmapped amounts offset to zero and were
  previously missed entirely.
- **Reconciliation's period-integrity check works again.** It compares the same
  window sliced two different ways, which is where its independence comes from.

### Changed

- **Each report skill states what it produces and for what period.** The four
  report generators previously described themselves in near-identical terms
  while covering very different spans — one month versus a full fiscal year.
  Each now says so up front: `dashboard` is a one-month KPI snapshot for the
  latest closed month, `insights` is a full-fiscal-year narrative deck,
  `intelligence` is a full-fiscal-year analysis workbook, and `extract` is a
  raw full-year data export. `dashboard` no longer describes itself as
  real-time, which it never was.
- **Related skills explain how they differ.** `tables` covers a table's schema
  while `profile` covers per-field statistics; `anomalies` answers in chat over
  the latest fiscal year while `anomalies-report` produces a workbook over the
  table's full history — so their counts are expected to differ, and both now
  say so. Skills also state which scenarios their figures cover.
- **Command shortcuts point at the right skill.** The `explore-tables`,
  `data-check`, `budget-comparison` and `test-api` shortcuts now resolve
  reliably to the skill they describe.

### Removed

- **The eight bundled agents.** Every one duplicated a same-named skill, and in
  several cases the agent was the less capable copy — one promised an Excel
  report it had no ability to write, another used different thresholds than the
  skill it mirrored. The skills remain and cover the same work: ask for anomaly
  detection, a dashboard, a reconciliation or a departmental P&L exactly as
  before and the matching skill runs. No capability is lost.

## [3.0.6] — 2026-07-13

Earlier releases were documented in the repository's release history.
