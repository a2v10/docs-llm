# Metadata Reports

> The `report` kind of the metadata layer — a window onto a journal or a ledger: which dimensions, filters and measures the user may pick, and the report type that shapes the answer. .NET Core only.

## Overview

A report (`report`, schema `rep`) has no data of its own: it is a window onto a surface — a [journal or ledger entries](https://docs-llm.a2v10.com/meta/posting.md). The file says which surface the report looks at, what is offered to the user, and in which form to show the answer.

A report is a space of queries, not one query. "Stock turnover by store" is not a single SELECT: the user ticks groupings and measures, sets filters and a period, and the set {store, item} × {quantity, sum} gives many legitimate queries. The report fixes only the set and what is ticked when it opens. The server builds the query from the user's choice and checks that choice against the set.

Layout is not written: columns, headers, totals and debit/credit pairs are derived from the measures and groupings.

## Use When

- Balances and turnovers over a journal — `turnover`.
- Trial balance, chessboard, account turnover, account schema or account entries over a ledger.

## Do Not Use When

- The report fits no type — it is not described by the format; write it as code outside the metadata layer, e.g. a [Xaml report](https://docs-llm.a2v10.com/report/overview.md) on a classic endpoint.

## Syntax

```json
{
  "type": "turnover",
  "surface": "/journal/stock",
  "groups": [ "Store", "Item" ],
  "filters": [ "Store", "Item" ],
  "data": [ "Qty", "Sum" ],
  "defaults": { "groups": [ "Store" ], "data": [ "Qty", "Sum" ] }
}
```

| Key | Description |
|-----|-------------|
| `type` | The form of the answer — table below |
| `surface` | A journal or a ledger, depending on the type |
| `groups` | Dimensions available for grouping. The order is the order on the panel |
| `filters` | Dimensions available for filtering |
| `data` | Measures |
| `defaults` | What is ticked on opening — a subset of `groups` and `data` |
| `required` | Filters without which the report is not built |
| `initialValues` | Values the filters open with. Sources as for [field initial values](https://docs-llm.a2v10.com/meta/fields.md) |
| `entries` | Ledger reports: the reports a turnover opens — see Notes |
| `drilldown` | Trial balance: account code → turnover reports by its analytics — see Notes |

### Report types

| type | Surface | What it shows |
|------|---------|---------------|
| `turnover` | journal | Opening balance, in, out, closing balance in the chosen groupings. The journal needs a `direction` column |
| `trialBalance` | ledger | Trial balance by accounts |
| `chessboard` | ledger | Chessboard: turnovers in account correspondence |
| `accountTurnover` | ledger | Turnover of one account by its analytics (build 8676+) |
| `accountSchema` | ledger | Account schema: balance and turnovers with each corresponding account (build 8677+) |
| `accountEntries` | ledger | Entries of an account for the period (build 8677+) |

## Example

### Stock turnover — report/stockturnover

Opening balance, in, out and closing balance by store; the item is a second level the user may tick.

```json
{
  "type": "turnover",
  "surface": "/journal/stock",
  "groups": [ "Store", "Item" ],
  "filters": [ "Store", "Item" ],
  "data": [ "Qty", "Sum" ],
  "defaults": {
    "groups": [ "Store" ],
    "data": [ "Qty", "Sum" ]
  }
}
```

### A required filter and its initial value

A trial balance over all companies balances but means nothing. So the company is a required filter, and the report opens with the user's company from the [profile](https://docs-llm.a2v10.com/meta/catalog.md). The surface must have a `Company` column:

```json
"filters": [ "Company" ],
"required": [ "Company" ],
"initialValues": {
  "Company": { "source": "profile", "value": "Company" }
}
```

## Notes

- Every name is checked against the surface at load: a report cannot name a dimension the journal does not have.
- Without a value of a required filter the server does not build the report.
- An initial value acts only when the page opens: a cleared filter stays empty.
- The title is the localization key `@Reports.<report>` by the folder name: `@Reports.stockturnover`. It is also the page title, the sheet title and the export file name.
- A saved user choice is not a report description.
- Ledger reports read balances by the account's `NormalBalance`; a `Split` account is expanded per object, then summed into the account row. Off-balance accounts come as a separate block and are not included in Total.
- A turnover in the trial balance and in the account schema opens the reports it is made of when the report names them with the `entries` key: the account entries, and from the trial balance also the account schema. A click on a turnover opens a menu, even with one item. The transition carries the period, the filters and the row account; the report is built at once (build 8677+).
- The `drilldown` map in the trial balance: account code → turnover reports by its analytics. A turnover of account 631 opens, for example, the turnover by agents. The dimension is set by the target report, not by the trial balance (build 8677+).

## Hints

- Exact format: [report.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/report.md).
