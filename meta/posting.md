# Posting, Journals and Ledger

> How a metadata document changes accounting — the `journal` kind, the `post` block that writes movements, the chart of accounts (`accplan`) and accounting entries (`ledger`). .NET Core only.

## Overview

Balances, turnovers and debts live in journals. A journal (`journal`, schema `jrn`) is an accumulation register: goods movement, settlements with agents, cash flow. A journal row is a fact written by posting a document. Nobody edits a journal and it has no input of its own: only [posting](https://docs-llm.a2v10.com/meta/document.md) writes it, and [reports](https://docs-llm.a2v10.com/meta/report.md) read it.

The document says with its `post` block what it writes and where; the platform generates the posting and the unposting from it. No SQL is written. Each journal column is matched in the document by name and domain, so only the deviations are written. When posting does not reduce to matching fields, it is written as a SQL procedure.

Accounting uses two kinds: the chart of accounts (`accplan`, schema `acc`) and entries on the accounts of one chart (`ledger`, schema `led`). A record in `post` can write ledger entries instead of journal movements; both stand side by side in one document.

## Use When

- Balances or turnovers by store, item, agent — a `journal` written by `post`.
- Double-entry accounting with debit and credit analytics — `accplan` + `ledger`.
- Posting needs allocation, current balances or an algorithm — a posting procedure.

## Do Not Use When

- A journal with two account fields instead of a ledger — use `ledger`: in a journal there is no way to say "the agent is analytics of the credit leg".
- Writing rows into a journal directly — not possible; post a document instead.

## Syntax

### journal

```json
{
  "table": "StockJournal",
  "fields": {
    "InOut":     { "type": "direction" },
    "Document":  { "type": "document", "target": "/document" },
    "Operation": { "type": "operation" },
    "Detail":    { "type": "row" },
    "Store":     { "type": "ref", "target": "/catalog/store" },
    "Item":      { "type": "ref", "target": "/catalog/item" },
    "Qty":       { "type": "qty" },
    "Sum":       { "type": "amount" }
  }
}
```

`fields` lists all columns. There are no separate "dimensions" and "measures" sections — the domain tells them apart:

| What | Domains | Empty value |
|------|---------|-------------|
| Dimension — store, item, agent | `ref`, `enum`, code | `NULL` |
| Measure — quantity, sum | `qty`, `amount` | `0` |
| Service — direction, document, row, operation, company | by type, below | filled by the platform |

The platform adds `Id` and `Date` (a copy of the document date, for fast period queries). Service columns are found by type, so the author chooses the name:

| Type | Column content |
|------|----------------|
| `direction` | Movement direction: `+1` — in, `-1` — out |
| `document` | The document that posted the movement. Required, exactly one. `target` — the documents table that posts into the journal (`/document` — the shared one). In the journal list — a link to the document itself |
| `operation` | Operation code of the document — so a report does not read the documents table |
| `row` | The document row the movement was written from |
| `company` | The document's company |

### post

```json
"post": [
  {
    "journal": "/journal/stock",
    "dir": "in",
    "each": { "details": "Rows" },
    "document": { "Store": "StoreTo" }
  }
]
```

| Key | Description |
|-----|-------------|
| `journal` | The journal written to |
| `dir` | `in` or `out`. Needed when the journal has a `direction` column |
| `each` | What to iterate: the collection and, if it has kinds, which ones — `{ "details": "Rows", "kinds": ["Stock"] }`. Omitted — one movement per document |
| `document` | Journal column ← header field, where the names differ |
| `row` | Journal column ← row field, where the names differ. Only with `each` |
| `storno` | `true` — the same direction with the sign reversed |

### Posting procedure

```json
"post": [
  {
    "sql": { "post": "doc.WriteOffPost", "unpost": "doc.WriteOffUnpost" },
    "journals": [ "/journal/stock", "/journal/settle" ]
  }
]
```

| Key | Description |
|-----|-------------|
| `sql.post` | Procedure that posts the whole document |
| `sql.unpost` | Needed only when unposting is more than deleting the document's movements |
| `journals` | All journals the procedure writes. Unposting and the document movements view rely on this list |

### accplan

The chart is always named, even if it is the only one: `accplan/national/`.

```json
{
  "table": "National",
  "model": "Account",
  "seed": "seed.json"
}
```

`seed.json` — the account code and its columns:

```json
{
  "28":  { "Name": "Goods", "AccountType": "Asset", "NormalBalance": "Debit" },
  "281": { "Name": "Goods in store", "AccountType": "Asset", "NormalBalance": "Debit", "Parent": "28" },
  "361": { "Name": "Settlements with customers", "AccountType": "Asset",
           "NormalBalance": "Split", "SplitBy": [ "Agent" ] }
}
```

`AccountType` — the reporting section: `Asset`, `Liability`, `Equity`, `Income`, `Expense`, `OffBalance`.

| NormalBalance | Where the balance goes |
|---------------|------------------------|
| `Debit` | Always to debit; a minus stays a minus — a visible error |
| `Credit` | Mirrored, always to credit |
| `Both` | One balance, the sign picks the side: profit in credit, loss in debit |
| `Split` | Two balances at once, per object from `SplitBy`: debit — customer debts, credit — their advances |

A field pointing to an account has the domain `account`: `"Account": { "type": "account", "target": "/accplan/national" }`. Browse — the chart tree; display — the code; search during input — by code and name.

### ledger

```json
{
  "table": "National",
  "model": "Entry",
  "accplan": "/accplan/national",
  "fields": {
    "Document":  { "type": "document", "target": "/document" },
    "Operation": { "type": "operation" },
    "Row":       { "type": "row" },
    "Item":      { "type": "ref", "target": "/catalog/item" },
    "Qty":       { "type": "qty" },
    "Store":     { "type": "ref", "target": "/catalog/store" },
    "Agent":     { "type": "ref", "target": "/catalog/agent" }
  }
}
```

An entry is stored as mirrored legs: a debit row and a credit row. Each leg carries its account (`Acc`), the corresponding account (`CorrAcc`), the sign and the sum — the platform adds these columns.

### post into a ledger

```json
"post": [
  { "ledger": "/ledger/national",
    "each": { "details": "Rows" },
    "sum": "Sum",
    "dt": { "const": { "Acc": "281" },
            "row": { "Item": "Item", "Qty": "Qty" },
            "document": { "Store": "StoreTo" } },
    "ct": { "const": { "Acc": "631" },
            "document": { "Agent": "Agent" } } }
]
```

| Key | Description |
|-----|-------------|
| `ledger` | The ledger written to |
| `each` | As in a journal record |
| `sum` | One sum for both legs — debit equals credit by construction |
| `dt`, `ct` | The legs. Inside — where values come from: `const` — a literal, `document` — a header field, `row` — a row field |
| `storno` | `true` — red storno: the same legs with a minus |

## Example

A transfer — two movements into one journal: out of the sending store and into the receiving store.

```json
"post": [
  {
    "journal": "/journal/stock",
    "dir": "out",
    "each": { "details": "Rows" },
    "document": { "Store": "StoreFrom" }
  },
  {
    "journal": "/journal/stock",
    "dir": "in",
    "each": { "details": "Rows" },
    "document": { "Store": "StoreTo" }
  }
]
```

A return from a customer is not a receipt but a reversed issue — the turnover of the issue decreases instead of inflating the receipt:

```json
"post": [
  {
    "journal": "/journal/stock",
    "dir": "out",
    "storno": true,
    "each": { "details": "Rows" },
    "document": { "Store": "StoreFrom" }
  }
]
```

## Notes

### Matching by name

- Each journal column is looked up in the document by name and domain: journal `Item` ← row `Item` if both reference `/catalog/item`. In the receipt above `Item`, `Qty` and `Sum` are not written — they match; only `Store` ← `StoreTo` is named.
- No name match — no matching, even if the document has exactly one field of the needed domain. Otherwise a second store field in the header would silently change posting.
- Same name, different domain — an error.
- A field with the name in both header and row — the row is taken; the header is named explicitly in `document`.
- A column that could not be filled is not skipped by the generator — it is an error, not an empty value.
- Storno reverses the sign of summed columns (`amount`, `qty`); a price stays a price.

### Posting and unposting

- Posting: in one transaction all movements from `post` are written, the document is marked posted, the posting stamp is set. Posting again is an error, not an overwrite.
- Unposting: the movements of this document are deleted from all journals (by the `document` column), the mark and the stamp are removed. There is no partial unposting.
- A draft with empty required fields can be saved but not posted.
- A document with an `operations` list keeps `post` in each operation file (`<operation>.operation.json`): the form is shared, each posting is its own.
- A posting procedure is the only record in `post`, because it posts the whole document. Both procedures receive `@Id` and `@UserId` and run in the caller's transaction: no `commit` or `rollback`, an error via `throw` (see [Errors](https://docs-llm.a2v10.com/sql/errors.md)). The platform does the rest — state check, posted mark.

### Journals

- A journal is one stream of facts about one thing. Documents that change an item balance write to one journal; documents that change a debt — to another. One document may write to several journals.
- Journal columns are the union of the analytics of all its writers. A document that does not need a dimension leaves it empty — a normal form, not a defect.
- The `document` column references one documents table. So documents writing into one journal lie in one table — hence the shared document table rule.
- A journal has no stamps: rows are rewritten on reposting, and who posted is visible in the document.
- The journal list is built from `fields`; own column set — `forms.index`, as for a catalog.
- A journal has no `post` and no `traits`. Journal-level checks ("balance cannot be negative") are not executed yet.

### Chart of accounts

- The code is the account key; there is no separate code field. No dot in the code.
- The tree is given only by `Parent`: that 361 lies under 36 is a convention of the chart, the platform does not derive it from the code.
- Settlement accounts (361, 631, 372, 685) are `Split`, not `Both`: a collapsed balance offsets some agents against others, and receivables and payables come out wrong. What to split by — agent or contract — is the author's accounting policy.
- `AccountType` and `NormalBalance` are independent: depreciation of fixed assets is an asset with a credit balance.
- Other account attributes (currency, quantity) are ordinary `fields` of the chart.
- An account from the file is read-only. An account removed from the file stays in the database closed for selection — entries reference it; returned, it opens again.

### Ledger

- Analytics belongs to a leg: item and store — to debit 281, supplier — to credit 631.
- There are no subaccounts. Analytics are ordinary columns, each leg fills its own; the analytics set of an account is declared nowhere.
- One ledger — one chart. One chart can have several ledgers (actual and budget); a second chart — a second ledger.
- The `document` column is required: it removes entries on unposting.
- There is no name matching in a ledger record: a name does not know which leg it belongs to. Only what is named is written.
- A compound entry (one debit, several credits) — several records in `post`.
- An account that lives in a catalog (the item's accounting account) reaches the document through [`inherit`](https://docs-llm.a2v10.com/meta/rules.md) — there is no path through a reference in `post`.
- A leg that takes nothing from the row collapses: a waybill for two items gives two debit legs and one credit leg for the whole sum.
- An empty leg (`"ct": {}`) — an entry without correspondence. Written only on an off-balance account and in an opening balance document. Opening balances are dated the last day before the first accounting period — otherwise they land in turnovers, not in the opening balance. No technical account (000) is created. Whether the opening balance matches is a property of the data; the platform does not check it.
- A ledger declares nothing about `Split` — it only must have the `SplitBy` columns of every account of its chart. A leg on such an account must fill them; for a literal account this is checked when the document loads.
- The ledger list is a stream of legs; a document has an entries tab next to its journal movements.
- Not available yet: user accounts (the chart has only accounts from the file), an account card with a running balance, limiting account choice to a subtree of the chart.

## Hints

- Exact format: [journal.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/journal.md), [metadata.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/metadata.md) (section "post"), [accplan.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/accplan.md), [ledger.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/ledger.md).
