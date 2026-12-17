# OpenSheets — Advanced Spreadsheet Pro

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Web-0b84ff)
![Build](https://img.shields.io/badge/build-none-brightgreen)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-f7df1e)

**A lightweight, browser-based spreadsheet workbench for calculations, data exploration, visualisation and workbook prototyping.**

OpenSheets packages the Advanced Spreadsheet Pro — Evolution Studio interface, workbook model, formula interpreter and editing tools into one HTML application. It runs without a backend, account, package manager or compilation step.

## Getting started

### Run locally

Clone the repository and open [`index.html`](index.html) in a modern browser.

```bash
git clone https://github.com/kai9987kai/OpenSheets.git
cd OpenSheets
```

For more consistent browser storage and clipboard behaviour, serve the directory over HTTP instead:

```bash
python -m http.server 8000
```

Open **http://localhost:8000**. Use **Dev → Demo Data** to populate a sample revenue, cost and profit worksheet (this replaces the current sheet's contents).

### Static hosting

Deploy `index.html` using GitHub Pages or any static web host. No build command or server-side runtime is required.

## Features

| Area | Capabilities |
| --- | --- |
| Workbook | Multiple worksheets; add, rename, duplicate and delete sheets; editable workbook name |
| Spreadsheet grid | Cell and range selection, editable formula bar, A1-style range navigation, row/column insertion, deletion and resizing |
| Editing | Cut, copy, paste, TSV clipboard, tabular text paste, literal fill down and relative formula fill |
| Formatting | Font size, bold, italic, underline, text/background colour, alignment, wrapping, merging and unmerging |
| Data quality | Cell locking, notes, numeric-range/list/date/text-length validation, conditional formatting |
| Data exploration | Column sorting, text-based filtering, find and replace within selection, selection statistics |
| Formula engine | Arithmetic, comparisons, ranges, cross-sheet references, aggregate and logical functions, lookup and text functions |
| Formula audit | Workbook-wide formula list, references, error detection, search, cell navigation and JSON audit export |
| Visualisation | Line, bar, pie, doughnut and scatter chart options, in-cell sparklines, chart PNG and selection PNG export |
| Workspace | Frozen first row/column, gridline toggle, dark mode, 70–150% zoom, printing and command palette |
| Persistence | Browser local storage, autosave, explicit save, workbook JSON backup and restore |
| History | Per-sheet undo/redo, with up to 250 recorded undo actions |
| Local synchronisation | Experimental same-origin tab-to-tab cell-edit messaging using BroadcastChannel |

A new sheet starts at **100 rows × 26 columns** and supports expansion up to **500 rows × 52 columns** (26,000 grid positions per sheet).

## Formula engine

Enter a formula beginning with `=` in a cell or the formula bar. OpenSheets implements its own tokeniser, parser and abstract syntax tree evaluator rather than executing arbitrary JavaScript formula strings. It caches formula results and parsed expressions during recalculation, detects circular references and applies limits to formula length, nesting and evaluation work.

### Supported functions

| Category | Functions |
| --- | --- |
| Statistics | `SUM`, `AVERAGE`, `MIN`, `MAX`, `MEDIAN` |
| Counting | `COUNT`, `COUNTA`, `COUNTBLANK`, `COUNTIF` |
| Conditional | `SUMIF`, `IF`, `AND`, `OR`, `NOT` |
| Lookup | `VLOOKUP` |
| Numeric | `ROUND`, `ABS`, `RAND` |
| Text | `CONCAT`, `LEN`, `TRIM`, `UPPER`, `LOWER`, `LEFT`, `RIGHT` |
| Date/time | `TODAY`, `NOW` |

### Examples

| Formula | Purpose |
| --- | --- |
| `=B2-C2` | Calculate profit |
| `=SUM(B2:B6)` | Sum a range |
| `=AVERAGE(B2:B6)` | Calculate an average |
| `=COUNTIF(B2:B20,">10")` | Count matching values |
| `=SUMIF(A2:A10,"Apples",B2:B10)` | Add values matching a criterion |
| `=IF(B2>100,"High","Low")` | Return a conditional result |
| `=VLOOKUP("SKU1",A2:C20,3,FALSE)` | Exact-match lookup |
| `=ROUND(B2/3,2)` | Round a calculation |
| `='Sheet 2'!A1` | Reference another existing sheet |
| `=B2*$F$1` | Mix relative and absolute references |

**Fill Relative** adjusts relative cell references as formulas are copied down, while preserving absolute references marked with `$`. The original **Fill Down** provides a separate literal copy operation.

The Formula Audit recognises errors such as `#REF!`, `#DIV/0!`, `#VALUE!`, `#N/A`, `#CIRC!`, `#NAME?` and `#LIMIT!`. Click an audit entry to navigate directly to its sheet and cell.

## Import, export and backups

| Format | Import | Export | Notes |
| --- | :---: | :---: | --- |
| CSV | Yes | Yes | Imports into a new sheet; exports the active sheet, including formula text where present |
| TXT | Yes | — | Comma-delimited text import; use Paste Text for tab-separated data |
| XLSX | Yes | Yes | Multi-sheet workbook values and formulas via SheetJS |
| XLS | Yes | — | Legacy Excel import via SheetJS |
| JSON | Yes | Yes | Native workbook data and sheet metadata; recommended for OpenSheets backups |
| TSV | Paste | Copy | Exchange tab-separated data with other spreadsheet tools |
| PNG | — | Yes | Selected grid region or chart image |
| Formula audit JSON | — | Yes | Formula references, values and errors |

CSV parsing supports quoted fields, escaped double quotes and line breaks within quoted values. XLSX and CSV imports are subject to the supported sheet dimensions. JSON workbook imports also perform basic dimension and cell-data checks; importing JSON replaces the current workbook.

Use JSON export regularly to keep an independent backup. Browser storage is tied to the browser profile and site origin and can be cleared. The **Clear Storage** action removes the locally persisted workbook.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl / ⌘ + S | Save workbook locally |
| Ctrl / ⌘ + F | Focus find box |
| Ctrl / ⌘ + K | Open searchable command palette |
| Ctrl / ⌘ + Z | Undo |
| Ctrl / ⌘ + Y | Redo |
| Enter in the name box | Navigate to a cell or range (for example, B3:D8) |

## Technical architecture

```mermaid
flowchart TD
    UI[Spreadsheet UI and ribbon] --> WB[Workbook and worksheet state]
    WB --> ENG[Formula parser and AST evaluator]
    ENG --> WB
    WB --> GRID[Grid rendering and selection statistics]
    WB --> AUDIT[Formula audit]
    WB --> HIST[Undo / redo history]
    WB --> STORE[Browser localStorage]
    WB --> IO[CSV / JSON / XLSX exchange]
    WB --> VIZ[Charts, sparklines and PNG]
    WB -. Cell edits .-> BC[BroadcastChannel]
```

The worksheet model stores cells in a sparse object keyed by A1-style addresses, alongside merges, validation rules, conditional formats, filters, dimensions and editing history.

The application is implemented in HTML, CSS and vanilla JavaScript with two externally loaded libraries:

- [Chart.js 4.4.0](https://www.chartjs.org/) — chart rendering.
- [SheetJS CE 0.20.3](https://sheetjs.com/) — Excel workbook import/export.

Roboto is loaded from Google Fonts, with system font fallbacks. Core editing, formulas, CSV/JSON workflows and selection PNG output do not require the chart or Excel libraries. An internet connection (or locally available copies of those assets) is needed for their respective features when they are not cached.

### Developer inspection API

The application exposes a small `window.Spread` object for inspection and experimentation in the browser console.

```js
Spread.evaluate("SUM(1,2,3)"); // 6
Spread.audit();               // Formula records and errors
Spread.current();             // Active worksheet state
Spread.recalculateAll();      // Recalculate the workbook
Spread.translateFormula("=A1*$B$1", 1, 0); // "=A2*$B$1"
Spread.parseDelimited('Name,Value\n"Example, Inc.",42');
```

The exposed state is mutable; direct modifications can bypass editing, validation, undo and persistence workflows.

## Project structure

```text
OpenSheets/
├── index.html          # Complete spreadsheet application
├── README.md           # Documentation
├── LICENSE             # Apache License 2.0
├── CODE_OF_CONDUCT.md  # Community guidelines
└── SECURITY.md         # Security reporting information
```

## Quick verification checklist

Use a disposable workbook when trying these checks:

1. Load the application and insert demo data; check the profit formulas and total row.
2. Enter numbers in A1:A3 and verify that `=SUM(A1:A3)` returns their sum.
3. Create a second sheet, enter a value and reference it from the first sheet.
4. Test relative fill alongside an absolute reference and inspect the resulting formulas.
5. Create a circular reference or divide by zero; inspect the Formula Audit and export its report.
6. Test validation, locking, conditional formatting, notes and undo/redo.
7. Export and reimport JSON, then compare sheet names, values and formulas.
8. Import a CSV containing a quoted comma or multiline field.
9. If the external libraries are available, preview a chart and round-trip a small XLSX workbook.
10. Save and reload the page to check local persistence.

These are suggested manual smoke tests, not a claim that an automated test suite exists in this repository.

## Current scope and limitations

OpenSheets is an experimental spreadsheet workbench, not a complete Excel or Google Sheets implementation.

- The formula language implements a defined subset of spreadsheet functions and semantics.
- Excel import/export focuses on values and formulas; full formatting, charts, macros and other advanced Excel features are not guaranteed to round-trip.
- Structural edits and sorting may move cells without rewriting every dependent formula or associated metadata. Review references after these operations.
- JSON is the preferred native backup format; exports are not equivalent to a full browser session snapshot.
- Local collaboration is experimental cell-edit synchronisation between compatible tabs on the same origin, not remote multi-user editing or cloud synchronisation.
- Browser storage is not encrypted workbook storage or a substitute for backups. Cell locking is an editing safeguard, not access control.
- The grid is rendered directly as a table and is intentionally size-limited; large-sheet performance is not equivalent to a virtualised spreadsheet engine.

## Future development

Potential directions include:

- Automated regression tests for formula evaluation, reference translation and file interoperability.
- Dependency-aware incremental recalculation and richer formula diagnostics.
- Virtualised grid rendering for larger workbooks.
- More complete structural-reference rewriting and workbook interchange.
- Vendored optional libraries for fully offline deployment.
- Stronger accessibility, keyboard navigation and collaborative state reconciliation.

These are proposed improvements, not currently implemented capabilities.

## Contributing

Suggestions, bug reports and pull requests are welcome. Please describe the affected feature, browser, reproduction steps and expected behaviour. Avoid sharing confidential workbook data in reports.

- [Report an issue](https://github.com/kai9987kai/OpenSheets/issues)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)

## License

OpenSheets is distributed under the [Apache License 2.0](LICENSE). Third-party libraries retain their respective licenses.

Developed by [Kai Piper](https://github.com/kai9987kai).
