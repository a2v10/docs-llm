# Fields and Domains

> The `fields` block of `metadata.json` — a field type is a business domain that decides the SQL column, editor, check and display; plus `initialValues`, `presentation` and what the platform adds itself. .NET Core only.

## Overview

The `fields` block declares the fields of a record: the field name maps to a description of its shape. The base fields of the kind (`Id`, `Name`, `Date`, the deleted flag, …) are not written — the platform adds them, and declaring them a second time is not allowed.

A field type is not a SQL type but a domain: a value with a business meaning. The domain decides the column type, the editor on the form, the check, and the display in the list. So the domain is chosen by meaning — `amount` for a sum, `qty` for a quantity — and `string` or `integer` is written only when no domain fits. If the behavior of a domain is not wanted, do not take that domain: there are no flags that switch it off.

A field has few keys, on purpose. What to show on a form is the `forms` block; required, visibility and value from a reference are the `rules` block; a client-computed value is the `properties` block (see [Rules and Properties](https://docs-llm.a2v10.com/meta/rules.md)); the initial value is the `initialValues` block.

## Syntax

```json
"fields": {
  "Article": { "type": "string", "length": 32, "unique": true },
  "Unit":    { "type": "ref", "target": "/catalog/unit" },
  "Price":   { "type": "price" }
}
```

| Key | Description |
|-----|-------------|
| `type` | The domain. Omitted — `string` |
| `length` | String length in characters; `-1` — unlimited. Omitted — 255 |
| `precision`, `scale` | For `decimal`; defaults 19 and 4 |
| `target` | Where a reference leads — the endpoint path, always with a leading slash |
| `unique` | The form checks for a duplicate during input. No unique index is created in the database |
| `maxSize` | Only for `image`: the largest file in KB |
| `sqlAs` | A T-SQL expression over the columns of its own record: the database computes the column. Nobody writes such a field; the form shows it read-only |
| `synonyms` | Other names of the field for the model ("article"). The platform does not read it |

### References

| Domain | What it is |
|--------|------------|
| `ref` | Reference to a catalog or a document: `"target": "/catalog/agent"`. Chosen in the target's browse dialog |
| `enum` | A value of a closed set: `"target": "/enum/vatrate"`. Chosen from a list |
| `state` | A life-cycle state: `"target": "/state/order"`. Drawn as a colored badge |
| `company` | The company on whose behalf accounting is kept. One per record, not in rows. Splits document numbering; journal movements belong to the document's company. A posted document cannot be without a company |
| `owner` | The owner of a catalog record: a contract belongs to an agent. A document offers only the contracts of its agent and checks this on save |
| `basedOn` | The document this one was created from, see [Documents](https://docs-llm.a2v10.com/meta/document.md) |
| `account` | An account of the chart of accounts: `"target": "/accplan/national"`. Chosen from a tree |
| `user` | A platform user account (a login, not a person). A person with attributes is an application catalog; a `user` field is written on it when the person has a login |
| `image` | An image of the record: the file lies in the platform storage, the table holds only its id. Only on the card |

### Numbers

| Domain | What it is | Column | Summed |
|--------|------------|--------|--------|
| `amount` | Sum, balance, turnover | `decimal(19,4)` | yes |
| `qty` | Quantity | `decimal(19,6)` | yes |
| `price` | Unit price | `decimal(19,6)` | no |
| `percent` | A percentage as written: `20` is 20% | `decimal(19,6)` | no |
| `factor` | Dimensionless multiplier: exchange rate, conversion factor | `decimal(19,8)` | no |

Whether a value is summed is said by the domain. It decides, for example, what storno reverses in posting: sum and quantity — yes, price — no.

### Text

| Domain | What it is |
|--------|------------|
| `memo` | A note, multiline editor |
| `color` | A color. A catalog with a `color` field becomes a classifier: a reference to its record is drawn as a colored label everywhere |
| `prefix` | Document number prefix in the company catalog |

### Service

These domains are found in the table by type, so the author chooses the field name: `autonum` — the document number, `operation` — the document operation code, `rowKind` — the row kind ([Documents](https://docs-llm.a2v10.com/meta/document.md)). The journal columns `direction`, `document`, `row` are on [Posting, Journals and Ledger](https://docs-llm.a2v10.com/meta/posting.md).

### Without business meaning

`string` (default: a field without `type` is a string of length 255), `integer`, `boolean`, `date`, `dateTime`, `money`, `stream`. When exactly a SQL type is needed — `bigInt`, `decimal`, `float`, `nChar`, `varBinary`, `uniqueidentifier`.

### initialValues

```json
"initialValues": {
  "VatRate": { "source": "literal", "value": "20" },
  "Date":    { "source": "context", "value": "today" },
  "Store":   { "source": "profile", "value": "Store" },
  "DueDate": { "source": "sql",     "value": "dateadd(day, 30, getdate())" }
}
```

| source | value |
|--------|-------|
| `literal` | A constant: string, number, boolean; a date — `"yyyy-MM-dd"` |
| `context` | `today`, or `currentUser` (only for a `user` field) |
| `profile` | A field name in the user's [profile](https://docs-llm.a2v10.com/meta/catalog.md) — the user's own default |
| `sql` | A SQL expression returning the value. A reference to a catalog is written this way too: its key is known to the database, not to the file |

### presentation and displayAs

Where a record is referenced, it is shown by the `presentation` column; where it is chosen, by the `displayAs` column. Default — `Name`; for a document — the number. A currency is shown by code:

```json
"presentation": "Code"
```

## Example

A currency catalog shown by its code:

```json
{
  "table": "Currencies",
  "fields": {
    "Code":   { "type": "string", "length": 3, "unique": true },
    "Symbol": { "type": "string", "length": 8 }
  },
  "presentation": "Code"
}
```

Document fields that start with today's date and a 30-day due date:

```json
"fields": {
  "DueDate": { "type": "date" },
  "Total":   { "type": "amount" }
},
"initialValues": {
  "Date":    { "source": "context", "value": "today" },
  "DueDate": { "source": "sql", "value": "dateadd(day, 30, getdate())" }
}
```

## Notes

- A field name is letters, digits and `_`, not starting with a digit. Some names are taken by the platform (`Parent`, `RowNumber`, `Order` for a reference, …) — loading reports it with the field name.
- There are no `notNull` and `default` keys — the domain decides. A column gets `NOT NULL DEFAULT 0` when "nothing" for the domain is zero: values (`amount`, `qty`, `price`, …) and a flag (`boolean`). A reference, a date, a string, an integer are nullable: there "nothing" means no value.
- Required is another matter, declared by the `required` rule and unrelated to `NOT NULL`. On a quantity `required` means "not zero", on a flag — "checked".
- An initial value is received by everyone who creates a record through the endpoint — form, import, API.
- A field absent from `initialValues` starts as the zero of its domain or empty.
- A value the user wants to change themselves (own store) — `profile`, not a SQL function.
- `presentation` is the name of one column, not a template. A composite display — a computed column (`sqlAs`).
- The platform adds stamps itself: who and when created and changed the record, and for a document who and when posted it. Time is UTC. Forms do not show them by default.
- The row version: if the record was changed while it was open, the save is rejected as a whole. The check is on the server, so it catches the form, the API and import alike. The author writes only the error text in localization.

## Hints

- Exact format: [metadata.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/metadata.md) (sections "Field-shape", "Types", "initialValues").
