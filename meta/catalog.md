# Catalogs, Enums and Profile

> The list kinds of the metadata layer — `catalog` kept by the user, `enum` / `state` / `autonum` kept by the developer in the file, and the per-user `profile`. .NET Core only.

## Overview

A catalog (`catalog`, schema `cat`) is a list of things the user creates and edits: items, agents, stores, contracts. Records are saved with the Save button and are never posted. The card of a catalog is a dialog, the list is a page; both are built from the fields, custom ones are described by [forms](https://docs-llm.a2v10.com/meta/forms.md). A catalog can have rows too ([Documents](https://docs-llm.a2v10.com/meta/document.md) → details), for example item prices by price type.

Three kinds are closed sets kept by the developer in the file: enum values (`enum`), life-cycle states (`state`) and document numberings (`autonum`). The user neither creates nor edits them; deploy writes them to the database. An enum or a state set has no screen and no menu item: its values arrive with the record that references them, and the platform adds the "All" row to a filter.

A profile (`profile`, schema `usr`, one row per user) holds personal defaults — which company and which store new documents and reports open with. Only the user fills it, in the Defaults section of the `/_profile` page (the menu under the user name in the header).

## Use When

- The user extends the set — `catalog`.
- The set is closed, kept by the developer, and logic branches on the code — `enum`.
- The values have a life order (start, progress, end) — `state`.
- A personal default (own company, own store) — a `profile` slot.

## Do Not Use When

- A value has a natural carrier (the base currency belongs to the company) — use a field of that carrier's catalog instead of a profile slot.
- A subordinate record (an agent's contract or bank account) — use a separate catalog with an `owner` field instead of rows of the parent: it has its own card and documents reference it.
- Several labels on one record — use the `tags` trait instead of a reference to a color catalog.

## Syntax

### catalog

```json
{
  "table": "Agents",
  "fields": {
    "Code":  { "type": "string", "length": 16, "unique": true },
    "TaxId": { "type": "string", "length": 20 }
  }
}
```

The platform adds `Id`, `Name`, `Memo`, `Void`, `IsSystem`, the row version and the stamps. Writing any of them in `fields` is an error.

| Trait | What it gives |
|-------|---------------|
| `folders` | A folder tree; the platform adds the `Folder` field. An element lies in exactly one folder; the list is two-pane — tree on the left, content on the right |
| `tags` | A `Tags` collection in the model, a tag filter in the list, colored chips on screen |

Owner fields — a subordinate catalog:

```json
"fields": {
  "Agent":   { "type": "owner",   "target": "/catalog/agent" },
  "Company": { "type": "company", "target": "/catalog/company" }
}
```

A window onto another catalog's table — a second catalog with its own screen:

```json
{
  "storage": "/catalog/agent",
  "fixed": { "IsCustomer": true }
}
```

| Key | Description |
|-----|-------------|
| `storage` | Whose table. Such a catalog declares no fields |
| `fixed` | Narrows the list and the field browse to records with this value and fills it in a new record. Without `fixed` the window shows the same records as the table owner |

### enum

```json
{
  "table": "VatRates",
  "model": "VatRate",
  "fields": { "Rate": { "type": "percent" } },
  "values": [
    { "id": "20", "name": "20%", "Rate": 20 },
    { "id": "0",  "name": "0%",  "Rate": 0 }
  ]
}
```

A field references it like a catalog: `"VatRate": { "type": "enum", "target": "/enum/vatrate" }`. The platform adds `Id` (the code), `Name`, `Memo`, `Order`, `Void`; own columns go in `fields`, and each value fills them by a key with the column name.

### state

```json
{
  "table": "OrderStates",
  "values": [
    { "id": "new",       "name": "New",       "color": "tan",    "role": "Initial" },
    { "id": "confirmed", "name": "Confirmed", "color": "blue",   "role": "InProgress" },
    { "id": "closed",    "name": "Completed", "color": "green",  "role": "Success" },
    { "id": "cancelled", "name": "Cancelled", "color": "orange", "role": "Failure" }
  ]
}
```

| Role | Meaning | How many |
|------|---------|----------|
| `Initial` | A new record starts here | exactly one |
| `InProgress` | The cycle goes on | any |
| `Success` | Reached the goal | exactly one |
| `Failure` | Ended without reaching it | any |

A column of type `state` says the record has a life cycle. The set is named after the entity whose states these are: `state/order`.

### autonum

One file without subfolders — `autonum/metadata.json`, the registry of all numberings of the application:

```json
{
  "autonums": {
    "invoice": { "name": "Invoices", "pattern": "INV-{yy}/{nnnnn}", "period": "year" },
    "waybill": { "name": "Waybills", "pattern": "W-{yyyy}/{nnnnn}", "period": "year" }
  }
}
```

| In the pattern | What is substituted |
|----------------|---------------------|
| `{n}` … `{nnnnn}` | The counter; the number of letters is the width with leading zeros. Exactly one |
| `{yy}`, `{yyyy}`, `{mm}`, `{qq}` | Year, month, quarter — from the document date, not from the moment of saving |
| `{p}` | The company prefix — a field of type `prefix` in the company catalog |

`period` — when the counter starts over: year, quarter, month, or never. How a document gets its number: [Documents](https://docs-llm.a2v10.com/meta/document.md).

### profile

One file in the root — `profile/metadata.json`, no folders under it:

```json
{
  "fields": {
    "Company": { "type": "company", "target": "/catalog/company" },
    "Store":   { "type": "ref", "target": "/catalog/store" }
  }
}
```

Each field is a slot. Nothing but `fields` is written; the table is given by the platform. Slots are read by the `profile` source of [initial values](https://docs-llm.a2v10.com/meta/fields.md) of record fields and of [report](https://docs-llm.a2v10.com/meta/report.md) filters:

```json
"initialValues": {
  "Company": { "source": "profile", "value": "Company" },
  "StoreTo": { "source": "profile", "value": "Store" }
}
```

## Example

An item catalog with folders and tags, and an agent contract owned by an agent:

```json
{
  "table": "Items",
  "traits": [ "folders", "tags" ],
  "fields": {
    "Article": { "type": "string", "length": 32, "unique": true },
    "Unit":    { "type": "ref", "target": "/catalog/unit" },
    "VatRate": { "type": "enum", "target": "/enum/vatrate" }
  }
}
```

```json
{
  "table": "Contracts",
  "fields": {
    "Agent": { "type": "owner", "target": "/catalog/agent" }
  },
  "rules": { "required": [ "Name", "Agent" ] }
}
```

## Notes

### catalog

- `table` is always written: the table is not derived from the folder name.
- Deleting a record does not erase it but sets `Void`: the record stays where it is referenced but is no longer offered for selection.
- `IsSystem` — a read-only record: its card opens without the right to change it.
- A code is an ordinary `string` field with `length`. `unique` checks for a duplicate during input; there is no unique index in the database yet.
- Folders: search flattens the tree into a plain result; moving an element is a change of one field. A non-empty folder cannot be deleted or voided — it is refused with a message, not cascaded. A folder carries only a name and cannot be a value: a reference from a document does not accept a folder.
- Tags: one tag dictionary per database, but a tag belongs to one model — agent tags and item tags are different even if named alike. The platform keeps the dictionary; no endpoint is written for it.
- Owner: a document where an agent is chosen offers only that agent's contracts, and saving checks the same. The owner field in the document is found by the same `target` — first next to the reference (in the row), then in the header.
- A contract without an owner is shared — offered to any agent. Where that makes no sense, make the owner required with `rules.required`. The owner can be changed.
- `owner` exists only in a catalog. `company` in a catalog is an owner too: a store belongs to its company, and a document of the company does not offer other stores. A store without a company is shared by all.
- Not available: a hierarchy where a node is a full element (`hierarchy` today only adds a `Parent` column, without a tree — use `folders` for navigation); attachments in a catalog (`attachments` works in a document; a catalog card is a dialog without a toolbar).

### enum and state

- The order of values is the order in the array.
- `name` omitted — the caption is taken from localization by the key `@VatRate.20`.
- The list is the whole truth about the set. A value removed from the list is not deleted from the database but disabled: records that carry it keep it, but it is no longer offered. `"void": true` does the same.
- Own columns let a value carry data: the rate travels with the reference, and a row can use `VatRate.Rate`.
- "Completed" means `Success` or `Failure`; it is not declared separately.
- The color draws the state as a badge in the list; written in lower case. Without a color the state is shown as a plain caption.
- A state column gives two list filters: the state itself and its role ("all open").
- Transitions between states are not declared yet.

### autonum

- A period requires its place in the pattern: a yearly reset under a pattern without a year would issue the same number twice.
- The counter is split by company if the document table has a `Company` column. The prefix is only the look of the number; the column splits.
- A key removed from the file keeps its counter: when returned, it continues rather than starting from one.

### profile

- `value` is the slot name. The slot and the field must have the same domain and `target`, otherwise a load error. An unfilled slot gives an empty field.
- Reference slots are chosen from their own catalog, as on a card. Nothing opens another user's profile.
- `/profile` is not a URL and is not written in the menu.
- Without a profile file the `/_profile` page has only personal settings — name, language, theme — and the `profile` source becomes a load error.
- Organization settings without a carrier (rounding rule, default VAT rate) have nowhere to be declared today.

## Hints

- Exact format: [metadata.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/metadata.md) (sections `catalog`, `Owner`, `fixed`), [kinds.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/kinds.md) (traits, `enum`, `state`, `autonum`, `profile`).
