# Documents

> The `document` kind of the metadata layer — the shared document table, operations, numbering, rows (`details`) and creating a document from another (`basedOn`). .NET Core only.

## Overview

A document (`document`, schema `doc`) is a dated record that is posted and thereby changes journals: a waybill, a payment, an act. The platform adds `Id`, `Date`, `Done` (posted), `Void`, `Memo`, the row version and the stamps, among them who posted the document and when.

By default all documents of the application live in one table. The root file `document/metadata.json` declares it, and every document writes `"storage": "/document"` instead of `table`. The root carries the union of the fields and collections of all documents; a document over `storage` declares no fields — it takes from the shared table what it needs. What differs between documents (rules, properties, forms, posting) is written in the document; what is common to all is written in the root. The root itself is a URL too: `/document` shows all documents together.

A document changes accounting at one point — when it is posted. All its movements appear together and are removed together; there is no partial unposting. A paper that in real life changes accounting at two moments far apart in time is two documents linked by a reference, not one document with two postings. Example: a car repair order — the spare part leaves the store when it is installed, the customer debt arises when the car is handed over; so there are two documents, the parts issue (moves the store) and the order itself (moves settlements when closed).

A document is what is opened from the menu; an operation is what is switched inside an open document. Receipt, issue and transfer are three documents: nobody switches a receipt into a transfer. "From a supplier" and "free of charge" inside a receipt are operations: form, numbering and journal are shared, posting differs.

The `details` block declares the child collections of a record: waybill rows, agent addresses. A collection has no meaning without its owner, so it has no URL — it lives only inside the record. There can be several collections; catalogs have them too.

## Use When

- The record has a date and changes balances, turnovers or debts when posted.
- Behavior switches inside one document (same form, numbering and journal, different posting) — an operation.
- One document is created from another (an issue from an order, a return from an issue) — `basedOn`.

## Do Not Use When

- The record is never posted — use a catalog, see [Catalogs, Enums and Profile](https://docs-llm.a2v10.com/meta/catalog.md).
- The paper changes accounting at two separate moments — use two documents linked by a reference, not one with two postings.
- The subordinate record has its own card and is referenced by documents — use a catalog with an `owner` field, not `details`.

## Syntax

### Root — document/metadata.json

```json
{
  "table": "Documents",
  "fields": {
    "Operation": { "type": "operation" },
    "Number":    { "type": "autonum" },
    "Company":   { "type": "company", "target": "/catalog/company" },
    "Agent":     { "type": "ref", "target": "/catalog/agent" },
    "StoreFrom": { "type": "ref", "target": "/catalog/store" },
    "StoreTo":   { "type": "ref", "target": "/catalog/store" },
    "Total":     { "type": "amount" }
  },
  "details": { "Rows": { "model": "Row", "fields": { } } }
}
```

A field of type `operation` in the root is required: it tells apart the rows of different documents in the table.

### A document over the shared table

```json
{
  "storage": "/document",
  "autonum": "waybill",
  "rules": { "required": [ "Agent", "StoreTo" ] },
  "post": [ ]
}
```

| Key | Description |
|-----|-------------|
| `storage` | `/document` — the shared table. Own `table` only for a document of other content that never meets the root's documents in any journal; another form is not a reason |
| `autonum` | Numbering name from the [autonum registry](https://docs-llm.a2v10.com/meta/catalog.md). Documents with the same numbering share one counter |
| `operations` | List of operation codes. Omitted — one implicit operation coded by the document name (`waybillin`) |
| `post` | What posting writes, see [Posting, Journals and Ledger](https://docs-llm.a2v10.com/meta/posting.md) |
| `fixed` | `{ "IsReturn": true }` — narrows the list to records with this value; the same value is initial in a new document |
| `traits` | `["attachments"]` — the Attachments button on the document page: file list, upload, delete |
| `basedOn` | What can be created from this document, see below |

### Operations

```text
document/
  metadata.json              root
  waybillin/
    metadata.json            "storage": "/document", post
  receipt/
    metadata.json            "storage": "/document", "operations": ["supplier", "gratis"]
    supplier.operation.json  post
    gratis.operation.json    post
```

An operation is a file `<operation>.operation.json`, not a folder: it has no URL. The file holds only `post` and `rules`, because only they are recomputed on switching. Table, form, numbering and initial values belong to the document.

### details — rows

```json
"details": {
  "Rows": {
    "model": "Row",
    "fields": {
      "Item":  { "type": "ref", "target": "/catalog/item" },
      "Unit":  { "type": "ref", "target": "/catalog/unit" },
      "Qty":   { "type": "qty" },
      "Price": { "type": "price" },
      "Sum":   { "type": "amount" }
    },
    "properties": {
      "Sum": { "get": "this.Qty * this.Price" }
    },
    "rules": {
      "inherit": { "Unit": { "ref": "Item", "field": "Unit" } },
      "required": [ "Item", "Qty", "Price" ]
    }
  }
}
```

| Key | Description |
|-----|-------------|
| `model` | Row model name. Required, no default |
| `fields` | Row fields — as [record fields](https://docs-llm.a2v10.com/meta/fields.md) |
| `rules` | Row field rules: required, value from a reference, see [Rules and Properties](https://docs-llm.a2v10.com/meta/rules.md) |
| `properties` | Computed row properties (sum = quantity × price) |
| `kinds` | Row kinds, see below |

The schema and name of the child table are not written: the schema is the owner's, the name is the owner's model plus the collection key — `doc.DocumentRows`, `cat.AgentAddresses`. The table is created and deployed with the owner. In the model the collection is named by its key: `Document.Rows`.

### Row kinds

```json
"Rows": {
  "model": "Row",
  "fields": {
    "Kind":        { "type": "rowKind" },
    "Item":        { "type": "ref", "target": "/catalog/item" },
    "Description": { "type": "string", "length": 255 },
    "Qty":         { "type": "qty" },
    "Price":       { "type": "price" },
    "Sum":         { "type": "amount" }
  },
  "kinds": {
    "Stock":   { "rules": { "required": ["Item", "Qty", "Price"] } },
    "Service": { "rules": { "required": ["Description", "Sum"] } }
  }
}
```

One table and one field set for all kinds; the kind is in the `rowKind` column, set by the platform and unchangeable after the row is created. In the model and on the form each kind is a separate collection: `Document.StockRows`, `Document.ServiceRows`. The value of a kind is its own `rules` and `properties`; a kind with nothing to say is an empty object (`"Service": {}`). Forms and posting address a kind by two keys — collection and kind (`"scope": "Rows", "kind": "Stock"`), not by a composite name.

### basedOn — source

In the source document, `document/order/metadata.json`:

```json
"basedOn": [
  {
    "target": "/document/waybillout",
    "document": { "StoreFrom": "Store" },
    "each": { "details": "Rows" }
  },
  { "target": "/document/receipt", "operation": "supplier" }
]
```

| Key | Description |
|-----|-------------|
| `target` | The document being created |
| `operation` | The receiver's operation — only when the receiver has an `operations` list |
| `document` | Receiver field ← source field, where the names differ |
| `each` | Copy rows: the receiver's collection (and kinds). Without `each` only the header is copied |

### basedOn — receiver

The receiver's header has exactly one field of type `basedOn` that leads to this source:

```json
"BaseOrder": { "type": "basedOn", "target": "/document/order" }
```

## Example

A receipt with two operations over the shared table. `document/receipt/metadata.json`:

```json
{
  "storage": "/document",
  "autonum": "waybill",
  "operations": [ "supplier", "gratis" ],
  "initialValues": {
    "Date": { "source": "context", "value": "today" }
  },
  "rules": { "required": [ "StoreTo" ] }
}
```

`document/receipt/supplier.operation.json` — the supplier is required only here:

```json
{
  "rules": { "required": [ "Agent" ] },
  "post": [
    {
      "journal": "/journal/stock",
      "dir": "in",
      "each": { "details": "Rows" },
      "document": { "Store": "StoreTo" }
    }
  ]
}
```

## Notes

### Operations

- Operations of one document share the direction of the main movement (goods, money). Receipt and issue are two documents even with the same form: the "from" and "to" captions belong to the document, not to the operation.
- The order in the list is the order in the switch and in the Create menu; the first is the default of a new document.
- The database code is `receipt.gratis`; the platform builds it, the author writes the short name. A new card with an operation — `/document/receipt/new?Op=gratis`.
- The operation can be switched before posting. The document is posted by the `post` of the operation it carries at that moment.
- Captions are in the application localization: `@Operation.receipt.gratis` — the operation, `@Operation.receipt` — the document title, `@Documents.receipt` — the list title.
- An operation removed from the files stays in the database disabled: posted documents carry its code.

### Numbering

- The number is an ordinary field: the platform fills it only when it is empty, and the user can correct it.
- A document gets its number as soon as everything the counter consists of is present: without a `Company` column — on the first save; with it — on the save where the company is filled.
- Changing the date or the company does not change the number.
- Gaps are possible: the number is issued separately from the save, and a rollback consumes one number.
- The agent's own document number is a different field, an ordinary `string`. An `autonum` field without a numbering — a document numbered by hand.
- Numbering turned on in a live database does not number old documents — that needs a one-time migration, and its essence is choosing the order (by date, by `Id`).

### Posting state

- A draft is saved with empty fields. `required` is checked on posting.
- A posted document is read-only. To change it, unpost it: all movements are removed together.
- A document with a `Company` column cannot be posted without a company.

### Rows

- The collection is declared by the file that declared the table: a catalog's own `metadata.json`; for documents over the shared table — the root `document/metadata.json`. A document over `storage` does not repeat row fields but may add its own `rules` and `properties` for the collection.
- Rows have no stamps and no row version — they are on the owner record; no `company` field — a document belongs to one company, a row to its document; no nested collections (rows in a row) — not executed yet.
- The kind is stored as a string in every row. Removing or renaming a kind is a data migration, not an edit of `metadata.json`: rows of a removed kind disappear from the form.

### basedOn

- The platform builds the Create based on command from the list — on the card and in the list, including on a posted document. The item order is the list order; the caption is the localization key `@[Operation.<receiver code>]`: `@[Operation.waybillout]`, `@[Operation.receipt.supplier]`.
- The receiver's `target` is exactly the source document, not the root `/document`: otherwise it would be unknown what to copy.
- The header `basedOn` field is filled only by creation from the source; on the card it shows as a link to the source, with no browse. In a row a `basedOn` field is chosen with an ordinary selector — that is how rows are spread over several sources.
- Each receiver header field gets its value: the `basedOn` field — the source id; date, number, memo, operation, posted flag, stamps — not copied; a field from the `document` block — the named source field; a field with the same name and domain in the source — copied; same name, different domain — not copied, without an error.
- Rows go from the same-named source collection into the `each` collection, in source order. Over the copy, `inherit` fills the empty from catalogs, and `initialValues` fills what neither the source nor `inherit` gave (date, initial state).
- The created document is not saved by itself: the user sees a filled card and saves it after checking.
- Checked when the source loads: `target` not a document, a field from `document` not declared or of another domain, the `each` collection missing in the source. A missing (or a second) `basedOn` field in the receiver header surfaces only on creation.

## Hints

- Exact format: [metadata.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/metadata.md) (sections "`document` — table and operations", "details", "basedOn", "BasedOn"), [kinds.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/kinds.md) (`autonum`).
