# Forms and Custom Screens

> The `forms` block of `metadata.json` — a declarative layout of the list, browse and card screens — and materialization, which turns a generated view or template into an editable file while the data stays with the metadata layer. .NET Core only.

## Overview

The platform builds the screens of an endpoint itself, from the fields and their domains. When the default layout does not fit, the `forms` block describes it declaratively, and XAML is generated from the description. Forms exist for catalogs, documents, journals, the chart of accounts and ledgers; reports are drawn by the report engine.

A form names only what exists in the model: a field, a property with `$`, a lookup channel (`Item.Article`). An unknown name is an error when the endpoint loads, not on the first page open; `a2 meta validate` shows it with the form name.

When the forms language is not enough, the generated screen can be taken as text — XAML or a template — and edited by hand. The data stays with the metadata layer: SQL, deploy and commands are generated as before. The screen is materialized, not the data. Each step costs more than the previous one:

| What | Where | What you lose |
|------|-------|---------------|
| `forms` | `metadata.json` | Nothing. Names are checked against the model at load: a typo breaks the endpoint instead of drawing an empty field |
| own view | `.vxaml` + `model.json` | The load check. XAML binds to data by strings: a renamed field silently shows empty. Only `a2 view validate` checks it |
| own template | `.template.ts` + `model.json` | [Rules and Properties](https://docs-llm.a2v10.com/meta/rules.md). Required fields, properties and `inherit` are compiled into the generated template; a rule added to `metadata.json` later never reaches the handwritten copy |

So `forms` comes first. Materialize only for what the forms language does not have; every materialized file stops receiving what the platform learns later.

## Use When

| Task | What to do |
|------|------------|
| hide or add a field, rearrange groups | `forms` |
| own button, popup, conditional visibility, irregular layout | materialize `view` |
| an event handler, a computation absent from the rules | materialize `template` |
| complex SQL for one action | an ordinary model with procedures on that action, see [model.json Overview](https://docs-llm.a2v10.com/model/overview.md) |

## Do Not Use When

- Choosing a control — it is derived from the field domain (flag — checkbox, reference — selector, memo — multiline, date — calendar). Wanting a control in a form means the wrong domain; fix it in [Fields and Domains](https://docs-llm.a2v10.com/meta/fields.md).
- Making a field required — that is a rule, see [Rules and Properties](https://docs-llm.a2v10.com/meta/rules.md).

## Syntax

### Forms

| Form | What it is |
|------|------------|
| `index` | The list page |
| `browse` | The same list in a browse dialog — wherever the record is referenced |
| `edit` | The record card: a page (`"is": "page"`) or a dialog (`"is": "dialog"`) |

### edit

```json
"forms": {
  "edit": {
    "is": "page",
    "body": [
      { "is": "group", "axis": "rows", "labelAt": "left",
        "fields": [ "Number", "Date" ] },
      { "is": "group", "axis": "rows",
        "fields": [ "Agent", "StoreTo" ] },
      { "is": "tabs", "elements": [
        { "is": "tab", "scope": "Rows",
          "fields": [ "Item", "Qty", "Price", "Sum" ] }
      ] },
      { "is": "group", "fields": [ "Memo" ] }
    ]
  }
}
```

| Node | Description |
|------|-------------|
| `body` | Nodes from top to bottom |
| `group` | Record fields. Without `axis` they go in a column; with `"axis": "rows"` — in a row, wrapping when they do not fit. `labelAt` — caption on top (default) or `left`. Groups nest through `elements` |
| `tabs` | A tab strip; takes the free height, so a field after it lands at the bottom of the card |
| `tab` | A row collection (`scope`). A collection with row kinds — two keys: `"scope": "Rows", "kind": "Stock"`. Without `fields` the tab shows the whole row |
| `taskpad` | The side panel — a slot next to `body`: `"taskpad": { "is": "taskpad", "elements": [ { "is": "group", "fields": [ "Company" ] } ] }` |

### index and browse

```json
"forms": {
  "index": {
    "body": [
      { "is": "dataGrid", "fields": [ "Number", "Date", "Agent", "Total" ] },
      { "is": "pager" }
    ],
    "taskpad": { "is": "taskpad",
      "elements": [ { "is": "filters", "filters": [ "Period", "Agent" ] } ] }
  }
}
```

| Node | Description |
|------|-------------|
| `dataGrid` | The set and order of columns. Sorting and search are always there and are not declared |
| `pager` | Pages; a list is always read page by page |
| `filters` | The filter panel in `taskpad`. Filters are derived from fields: `Period` (document, journal, ledger), every reference field, the operation field, tags. There is no filter by date, string or number. A form can hide a filter but not invent one |

### Materialization

```text
a2 meta materialize catalog/agent edit view
a2 meta materialize catalog/agent edit template
```

| View | Files written |
|------|---------------|
| `view` | `edit.view.vxaml` (page) or `edit.dialog.vxaml` (dialog) |
| `template` | `edit.template.ts` and `edit.d.ts` |

The command does not edit `model.json` — it returns a fragment that you merge (or create the file from):

```json
{
  "model": "$meta",
  "dialogs": {
    "edit": { "view": "edit.dialog" }
  }
}
```

`"model": "$meta"` means "data from the metadata layer of this folder". It is a fourth value of the [`model`](https://docs-llm.a2v10.com/model/overview.md) key next to the empty string, a procedure model name and `$sql:`, and it is inherited from the root to the action as always.

## Example

A document with its own card XAML, list and browse still generated. The folder:

```text
document/waybillin/
  metadata.json
  model.json
  edit.view.vxaml
```

`model.json`:

```json
{
  "model": "$meta",
  "actions": {
    "edit": { "view": "edit.view" }
  }
}
```

The `edit` action takes its view from the file and generates the template; `index` and `browse` are not named, so they are generated entirely. From here the view is ordinary [XAML](https://docs-llm.a2v10.com/xaml.md).

## Notes

### Forms

- An undeclared form is built by default. A declared form replaces the default entirely — writing a form means building it from scratch; it is not merged with the default.
- A document over the shared table takes the root's forms until it declares its own. Its own card does not change its list, and vice versa.
- There are no widths, spans or column counts in the language: "three columns" happen by themselves when a row has three fields and the window is wide enough. The width comes from the domain: a memo stretches, a date does not.
- A field without `set` or with `sqlAs` is read-only; the rest is editable. The editability of the whole record comes with the server response (rights, state); there is no separate view form.
- Standard commands — post, unpost, document movements, print, create based on — appear by themselves when the document has `post`, print forms or `basedOn`. A standard command cannot be switched off.
- A filter removed from the panel disappears from the screen but does not limit the data: the query width does not depend on the form.
- An irregular form is not described in this language, and there are no loopholes like a XAML fragment inside JSON.

### Materialization

- The action is `index`, `browse` or `edit`. One file kind per call.
- The command never overwrites. A file exists — refusal. To materialize again, delete the file and run it once more. The exception is `edit.d.ts`: these are model types, overwritten every time and never edited by hand.
- `browse` runs the template of `index`: materialize `index template` and name it under `browse`.
- What is written is exactly what the platform has just rendered — the same generator. The first diff after your edit shows only your edit.
- `view` and `template` are taken separately: what is written comes from the file, what is missing is generated.
- A procedure model on one action (`"model": "Agent"`) over a root `$meta` — that action has left the metadata layer completely: procedures and its own screen.
- Next to the screen, `model.json` keeps everything it could always do: popups, commands, reports.
- The state is visible from the files. No `model.json` — everything is generated. An action with `"view"` — own `.vxaml` is the screen, `metadata.json` is the data. An action with `"template"` — own `.template.ts` is the behavior. There are no "generated" marks in files: a file exists — it is materialized and free to edit.
- There is no rollback command, because the state is the files. Delete `edit.dialog.vxaml` and remove `"view"` from `model.json` — the platform generates the screen again. A file without a key is dead: the platform does not read it.
- Rights are checked in the text of the generated SQL, not in the screen, so a custom screen does not remove them, see [Metadata Permissions](https://docs-llm.a2v10.com/meta/permissions.md).

## Hints

- After materialization the files are ordinary [XAML](https://docs-llm.a2v10.com/xaml.md) and a [client template](https://docs-llm.a2v10.com/template.md).
- Exact format: [forms.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/forms.md), [materialize.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/materialize.md).
