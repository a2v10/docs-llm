# Example: Warehouse

> A complete metadata application — stock accounting with catalogs, a VAT enum, four documents over a shared table, a stock journal, a turnover report and numbering, each folder holding only `metadata.json`. .NET Core only.

## Overview

Stock accounting in full: four catalogs, a VAT rate enum, four documents over the shared table (receipt, issue, return from a customer, transfer), a stock journal, a turnover report and a numbering. It is a finished application, not a stub: each folder holds exactly one file — `metadata.json`. There is no XAML, SQL or TypeScript, because no screen is [materialized](https://docs-llm.a2v10.com/meta/forms.md).

Read the example across the files: how `target` leads to a catalog, `storage` to the root, `post` to the journal columns, `surface` to the same journal. The order below is the order of writing: what is referenced is written first. The `$schema` key is omitted in the files.

## Syntax

```text
MainApp/
  app.json
  menu.json
  _localization/_default.uk.txt
  enum/vatrate/metadata.json
  catalog/unit/metadata.json
  catalog/item/metadata.json
  catalog/agent/metadata.json
  catalog/store/metadata.json
  journal/stock/metadata.json
  autonum/metadata.json
  document/metadata.json
  document/waybillin/metadata.json
  document/waybillout/metadata.json
  document/waybillreturn/metadata.json
  document/waybillmove/metadata.json
  report/stockturnover/metadata.json
```

`app.json` holds only the key type: `{ "platformid": "bigint" }`.

## Example

### VAT rates — enum/vatrate

```json
{
  "table": "VatRates",
  "model": "VatRate",
  "fields": { "Rate": { "type": "percent" } },
  "values": [
    { "id": "20",  "name": "20%",    "Rate": 20 },
    { "id": "7",   "name": "7%",     "Rate": 7 },
    { "id": "0",   "name": "0%",     "Rate": 0 },
    { "id": "903", "name": "No VAT", "Rate": 0 }
  ]
}
```

The developer keeps the set, and it is not in the menu: rates arrive with the item. See [Catalogs, Enums and Profile](https://docs-llm.a2v10.com/meta/catalog.md).

### Catalogs

`catalog/item` — the item:

```json
{
  "table": "Items",
  "fields": {
    "Article": { "type": "string", "length": 32, "unique": true },
    "Barcode": { "type": "string", "length": 32, "unique": true },
    "Unit":    { "type": "ref", "target": "/catalog/unit" },
    "Price":   { "type": "price" },
    "VatRate": { "type": "enum", "target": "/enum/vatrate" }
  },
  "initialValues": {
    "VatRate": { "source": "literal", "value": "20" }
  },
  "rules": {
    "required": [ "Name", "Article", "Unit", "VatRate" ]
  }
}
```

`catalog/agent`, `catalog/unit`, `catalog/store`:

```json
{
  "table": "Agents",
  "fields": {
    "FullName": { "type": "string", "length": 255 },
    "TaxId":    { "type": "string", "length": 12, "unique": true }
  },
  "rules": { "required": [ "Name" ] }
}
```

```json
{
  "table": "Units",
  "fields": { "Short": { "type": "string", "length": 8 } },
  "rules": { "required": [ "Name" ] }
}
```

```json
{
  "table": "Stores",
  "rules": { "required": [ "Name" ] }
}
```

### Stock journal — journal/stock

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

The first four columns are filled by the platform — the movement sign, the document, the operation, the row. Dimensions are store and item, measures are quantity and sum. `Document` points to the root `/document`: all documents writing to the journal lie in one table. See [Posting, Journals and Ledger](https://docs-llm.a2v10.com/meta/posting.md).

### Numbering — autonum

```json
{
  "autonums": {
    "waybill": { "name": "Waybills", "pattern": "W-{yyyy}/{nnnnn}", "period": "year" }
  }
}
```

One numbering for all four documents — one counter, from one every year.

### Document root — document

```json
{
  "table": "StockDocuments",
  "model": "Document",
  "fields": {
    "Operation": { "type": "operation" },
    "Number":    { "type": "autonum" },
    "ExtNumber": { "type": "string", "length": 32 },
    "Agent":     { "type": "ref", "target": "/catalog/agent" },
    "StoreFrom": { "type": "ref", "target": "/catalog/store" },
    "StoreTo":   { "type": "ref", "target": "/catalog/store" },
    "Total":     { "type": "amount" },
    "Shipment":  { "type": "basedOn", "target": "/document/waybillout" }
  },
  "properties": {
    "Total": { "get": "this.Rows.$sum(r => r.Sum)" }
  },
  "details": {
    "Rows": {
      "model": "Row",
      "fields": {
        "Item":    { "type": "ref", "target": "/catalog/item" },
        "Unit":    { "type": "ref", "target": "/catalog/unit" },
        "Qty":     { "type": "qty" },
        "Price":   { "type": "price" },
        "Sum":     { "type": "amount" },
        "VatRate": { "type": "enum", "target": "/enum/vatrate" }
      },
      "properties": {
        "Sum": { "get": "this.Qty * this.Price" }
      },
      "rules": {
        "inherit": {
          "Unit":    { "ref": "Item", "field": "Unit" },
          "VatRate": { "ref": "Item", "field": "VatRate" }
        },
        "required": [ "Item", "Qty", "Price" ]
      }
    }
  }
}
```

### Receipt — document/waybillin

```json
{
  "storage": "/document",
  "autonum": "waybill",
  "initialValues": {
    "Date": { "source": "context", "value": "today" }
  },
  "rules": {
    "required": [ "Agent", "StoreTo" ]
  },
  "post": [
    {
      "journal": "/journal/stock",
      "dir": "in",
      "each": { "details": "Rows" },
      "document": { "Store": "StoreTo" }
    }
  ],
  "forms": {
    "edit": {
      "is": "page",
      "body": [
        { "is": "group", "axis": "rows", "labelAt": "left",
          "fields": [ "Operation", "Number", "Date", "ExtNumber" ] },
        { "is": "group", "axis": "rows",
          "fields": [ "Agent", "StoreTo" ] },
        { "is": "tabs", "elements": [
          { "is": "tab", "scope": "Rows",
            "fields": [ "Item", "Unit", "VatRate", "Qty", "Price", "Sum" ] }
        ] },
        { "is": "group", "fields": [ "Total" ] }
      ]
    }
  }
}
```

### Issue, return, transfer

The same keys; the difference is in the stores and the posting. Fragments of `document/waybillout`, `document/waybillreturn` and `document/waybillmove`:

```json
{
  "rules": { "required": [ "Agent", "StoreFrom" ] },
  "post": [
    { "journal": "/journal/stock", "dir": "out",
      "each": { "details": "Rows" },
      "document": { "Store": "StoreFrom" } }
  ],
  "basedOn": [
    { "target": "/document/waybillreturn",
      "each": { "details": "Rows" } }
  ]
}
```

```json
{
  "post": [
    { "journal": "/journal/stock", "dir": "out", "storno": true,
      "each": { "details": "Rows" },
      "document": { "Store": "StoreFrom" } }
  ]
}
```

```json
{
  "rules": { "required": [ "StoreFrom", "StoreTo" ] },
  "post": [
    { "journal": "/journal/stock", "dir": "out",
      "each": { "details": "Rows" },
      "document": { "Store": "StoreFrom" } },
    { "journal": "/journal/stock", "dir": "in",
      "each": { "details": "Rows" },
      "document": { "Store": "StoreTo" } }
  ]
}
```

### Report — report/stockturnover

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

Opening balance, in, out and closing balance by store; the item is a second level at the user's choice. See [Metadata Reports](https://docs-llm.a2v10.com/meta/report.md).

## Notes

- Item: `Name` is not declared — the platform gives it, but the author makes it required. A new item opens with the 20% rate.
- The store is a catalog with no fields of its own: `Id`, `Name`, `Memo` come from the platform.
- The root carries the union of the fields of all four documents: the receipt takes `StoreTo`, the issue `StoreFrom`, the transfer both. `Operation` tells apart the documents in the shared table; `Number` is the numbering slot.
- A chosen item brings its unit and rate into the row (`inherit`); the row sum and the document total are [properties](https://docs-llm.a2v10.com/meta/rules.md).
- `Shipment` is a reference to the issue a return was created from ([Documents](https://docs-llm.a2v10.com/meta/document.md) → basedOn). The root has no `post` and no `forms` of its own — that is the documents' business.
- The receipt has no fields — it only says which root fields it requires and how it is posted. Posting: a receipt into the stock journal per row. Item, quantity and sum are matched by name; only the store had to be named — `Store` in the journal, `StoreTo` in the document.
- The return is a storno of the issue: the same movement with a minus, not a receipt. The report shows a smaller issue, not a bigger receipt. It is created from the issue with Create based on — the rows are copied.
- The transfer is two movements of one document: out of the sending store and into the receiving store.
- The issue also has a print form (`printForms`) — it lies as a separate file in the document folder.
- `menu.json` names the endpoints with their own entry: four documents, the journal, three catalogs, the report. Units lie under Other catalogs. The enum and the numbering do not get into the menu — they have no screen.
- Captions are in `_localization/_default.uk.txt`: fields (`@StoreTo`), entities (`@Item`, `@Items`), documents (`@Operation.waybillin`), the report (`@Reports.stockturnover`).

## Hints

- Next steps: deploy the database and run — [Metadata Deployment](https://docs-llm.a2v10.com/meta/deploy.md); add rights — `roles` in `app.json` and `grants` in every endpoint ([Metadata Permissions](https://docs-llm.a2v10.com/meta/permissions.md)); an own button on a card — [Forms and Custom Screens](https://docs-llm.a2v10.com/meta/forms.md).
- The example files in full: [examples/warehouse](https://github.com/a2v10/llm/tree/master/plugins/a2v10-plugin/skills/a2v10meta/examples/warehouse) in the skill repository.
