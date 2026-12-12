# Metadata Overview

> An endpoint described by one `metadata.json` file instead of model.json, SQL, XAML and a template — the platform builds tables, queries, screens and client rules from it. .NET Core only.

## Overview

An endpoint can be described in two ways. The classic way is `model.json`, stored procedures, a XAML view and a template, all written by the developer. The metadata way is one `metadata.json` file in the endpoint folder: from it the platform builds the database tables, the read and save queries, the list, card and browse screens, and the client-side rules. An endpoint with a single `metadata.json` is complete, not a stub.

The endpoint is the folder `<kind>/<name>/`. The kind is the name of the parent folder — `catalog`, `document`, `journal`, `report`, … The set of kinds is closed, and the kind decides what the platform builds. There is no `kind` key: a file cannot say anything about itself other than what its folder says. The actions (`index`, `edit`, `browse`) are given by the platform and are not declared.

The file is a difference. The platform first builds the entity by the rules of its kind, then applies what the file says. So the file holds only what differs from the defaults: `model` is the folder name (`item` → `Item`), the SQL schema is set by the kind, a record is shown by its `Name` field. One thing is always required and always explicit — where the shape of the data comes from: `table` (own table), `storage` (a table declared by another endpoint) or `surface` (for a report — what it reads). The table name is always written; it is never derived from the folder name. An empty file is an error, not "all defaults".

Both layers can live in one application. A folder with no `model.json`, or with `"model": "$meta"`, is served by the metadata layer. A folder whose `model.json` names its own model (procedures) is classic, even inside `catalog/` or `document/`.

The metadata layer is designed to be written by a model (Claude) with the `a2v10meta` skill: the person states the task, approves the structure and reads the result. These pages explain how the layer works; the exact format of every key is in the skill's norm (see Hints).

## Use When

- A catalog, document, journal or report fits one of the kinds — the platform builds everything, nothing else is written.

## Do Not Use When

- The screen needs a custom button, popup or irregular layout — keep the metadata and materialize the view, see [Forms and Custom Screens](https://docs-llm.a2v10.com/meta/forms.md).
- A single action needs complex SQL — give that action an ordinary model with procedures, see [model.json Overview](https://docs-llm.a2v10.com/model/overview.md).
- The report fits no report type — write it as code outside the metadata layer, see [Xaml Reports](https://docs-llm.a2v10.com/report.md).

## Syntax

### Kinds

| Kind | What it is | SQL schema |
|------|------------|------------|
| `catalog` | Things the user creates and edits: items, agents, stores, currencies | `cat` |
| `document` | A dated record that is posted and thereby changes journals: waybill, payment, act | `doc` |
| `journal` | Accumulation register: balances, turnovers, debts. Written only by posting a document | `jrn` |
| `report` | No data of its own — a window onto a journal or onto ledger entries | `rep` |
| `enum` | A closed set of codes kept by the developer in the file: VAT rates, price types | `enm` |
| `state` | States of one life cycle: codes plus a color and a role (initial, in progress, success, failure) | `state` |
| `autonum` | Registry of document numberings: number pattern and reset period | `doc` |
| `accplan` | Chart of accounts. Accounts are declared in the file; deploy writes them to the database | `acc` |
| `ledger` | Accounting entries on the accounts of one chart | `led` |
| `profile` | Per-user defaults: own company, own store. Filled by the user on the profile page | `usr` |

Document rows, folders, tags and the document operation registry are not kinds: the platform builds their tables itself, and they are not declared as folders.

### Root keys that every endpoint has

| Key | Description |
|-----|-------------|
| `$schema` | Path to the JSON schema, `../../@schemas/metadata-endpoint-json-schema.json#`. The editor flags a key in the wrong place or in the wrong case |
| `table` | Own table. Always written explicitly |
| `storage` | Endpoint whose table this one uses, e.g. `/document`, `/catalog/agent` |
| `surface` | Report only: the journal or ledger the report reads |
| `model` | Model name. Default — the folder name in PascalCase |
| `traits` | Extra capabilities, see below |
| `description`, `synonyms`, `triggers` | Written and read by the model (Claude): rules not derivable from the file, other names of the entity, phrases that identify it. The platform does not read them |

### traits

| Trait | Kinds | What it adds |
|-------|-------|--------------|
| `folders` | `catalog` | A folder tree: an element lies in exactly one folder, the list becomes two-pane |
| `tags` | `catalog`, `document` | Several tags per record, list filter by tags |
| `attachments` | `document` | Files of the record: the Attachments button on the document page |

### Several folders of one kind — app.json

```json
"aliases": { "document": ["sale", "purchase", "inventory"] }
```

With this, `sale/waybill/metadata.json` is a document at `/sale/waybill`. The endpoint name is the folder name and cannot repeat in two folders of the same kind.

### Host packages

```xml
<ItemGroup>
  <PackageReference Include="A2v10.Platform" Version="10.1.8677" />
  <PackageReference Include="A2v10.Metadata" Version="10.1.8677" />
  <PackageReference Include="A2v10.Metadata.Xaml" Version="10.1.8677" />
</ItemGroup>
```

All three have the same version. Registration in `Startup.cs`:

```csharp
services.UseAppMetadata()
    .UseAppMetadataXaml();
services.UsePlatform(Configuration);
```

`UseAppMetadata` serves data — read and save. `UseAppMetadataXaml` builds screens: without it data is served, but every generated page is refused.

## Example

The item catalog, `catalog/item/metadata.json`:

```json
{
  "$schema": "../../@schemas/metadata-endpoint-json-schema.json#",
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

What the platform builds from it:

- the table `cat.Items` — the base catalog fields (`Id`, `Name`, `Memo`, the deleted flag, the row version, the stamps) plus the declared fields;
- the endpoint `/catalog/item` — a list, a card, and a browse dialog wherever an item is referenced;
- `Unit` and `VatRate` — chosen from the unit catalog and from the VAT rate set;
- a new card opens with the 20% rate; name, article, unit and rate are required.

The whole application this file comes from: [Example: Warehouse](https://docs-llm.a2v10.com/meta/example.md).

## Notes

- Unrelated to the `.Metadata` procedure and the `!Metadata` marker of the classic save pattern, see [Update Model (TVP + MERGE)](https://docs-llm.a2v10.com/sql/update-model.md): the author of a metadata endpoint writes neither.
- An unknown key is skipped silently: the endpoint works, and the rule written there simply does not exist. A page that opens does not prove the description is right. Check with `$schema` in every file and with `a2 meta validate <endpoint>`, see [Metadata Deployment](https://docs-llm.a2v10.com/meta/deploy.md).
- The `@schemas` folder is put into the project by the `A2v10.App.Assets2026` package at build time; these files are not written by hand.
- A page URL is full — `/catalog/item/index/0`. The short form, the endpoint alone (`/catalog/item`), is written only in [menu.json](https://docs-llm.a2v10.com/app/menu.md).
- The database structure is derived by `a2 meta deploy`; DDL is never written by hand. Deploy only adds — it never drops, narrows or renames tables and columns.
- An application created by a model with the `a2v10meta` skill already has the packages and the registration. They are added by hand only to a classic application that gains metadata endpoints.

### Choosing a kind

- A list of things — `catalog`. But check the rest first: `enum`, `state`, `accplan` and `autonum` are lists too, with behavior of their own. If no kind fits, it is a catalog with extra fields.
- `enum` or `catalog` — who extends the set. The developer, in the file, and the logic branches on the code — `enum`. The user — `catalog`. An `enum` has no screen and no menu item: its values arrive with the record that references them.
- `state` or `enum` — whether the values have a life order (start, progress, end). Order status — `state`; VAT rate — `enum`.
- A label (role, category with a color) — a `catalog` with a field of type `color`. Several labels on one record — the `tags` trait.
- Balances, turnovers, debts — always `journal`. Nobody writes to a journal directly: it changes only by posting a document, and it is read by reports.
- A node that carries only a name, for navigation — `folders`. A node with its own attributes (group VAT rate, accounting account) is not a folder but a group: a separate catalog and a reference to it.

## Hints

- Markers in the skill's norm: 🚧 — the form is decided but the platform does not execute it yet, never write it into an application; 🟡 — a preliminary decision, the form may still change; `(version >= N)` — works from build N of the `A2v10.Metadata` package (`10.1.8667` → `8667`); an older build skips the construct silently.
- Exact format, in the `a2v10meta` skill norm: [metadata.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/metadata.md) (file format, fields, types, documents, posting), [kinds.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/kinds.md) (kinds and traits with their defaults), [rules.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/rules.md), [forms.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/forms.md), [cli.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/cli.md).
