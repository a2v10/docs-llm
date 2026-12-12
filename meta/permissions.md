# Metadata Permissions

> Rights in the metadata layer — the role dictionary in `app.json`, the `grants` block on each endpoint, the `useGrants` switch, and a menu derived from rights. .NET Core only.

## Overview

Rights are declared once — on the endpoint. The menu does not declare them but derives them, and they are checked not by the menu but by the generated SQL. The author writes two things: the role dictionary of the application in `app.json` and the `grants` block in the endpoint file.

The object of a right is the endpoint. Every document is a separate URL, so rights per document come by themselves. An operation has no rights: switching an operation is an `edit` of the document; whoever needs different rights for different behaviors needs different documents. An enum, a numbering and a print form have no URL and no rights. Rights do not spread through references: a document shows the agent name even without rights on the agent catalog, but choosing an agent opens its catalog and needs `view` on it.

The check stands in the text of every generated SQL batch — list, card, save, delete, post. The author writes nothing; the check line is generated from `grants`. Because the check is inside the batch, a [custom screen](https://docs-llm.a2v10.com/meta/forms.md) does not remove it.

Role assignments are data, not description: the user list is unknown at development time. The administrator keeps them on the system screen `/admin/user`; the application writes only a menu item with `"endpoint": "/admin/user"`. The screen creates users, assigns roles, blocks and deletes them. The administrator cannot block or delete themselves or remove the `Admin` role from themselves.

## Syntax

### Roles — app.json

```json
{
  "useGrants": true,
  "roles": {
    "Accountant":  { "Name": "Accountant" },
    "Storekeeper": { "Name": "Storekeeper", "Memo": "Store: waybills and transfers" }
  }
}
```

| Key | Description |
|-----|-------------|
| `useGrants` | Turns the checks on. Without `true` there are no checks |
| `roles` | Role key → `Name`, `Memo`. The key is the identity, PascalCase like a field name |
| `Memo` | The zone of the role. Always write it: it decides whether to grant the role on a new endpoint, not the neighbor files |

Two roles exist in every application and are not written in `roles`:

| Role | What it is |
|------|------------|
| `Admin` | Passes everything. Its rights do not depend on what deploy writes — fixing a broken deploy is the admin's job. Not written in `grants` |
| `Everyone` | Every user has it without assignment. Written in `grants` like an ordinary role: `"Everyone": ["view"]` opens the endpoint to all |

### grants — on the endpoint

```json
{
  "storage": "/document",
  "grants": {
    "Storekeeper": [ "view", "create", "edit", "post" ],
    "Accountant":  [ "view", "post", "unpost" ]
  }
}
```

The key is a role, the value is a list of verbs. The verb set is closed:

| Verb | Where it makes sense |
|------|----------------------|
| `view` | everywhere there is a URL |
| `create`, `edit`, `delete` | catalog, document |
| `post`, `unpost` | a document with posting |

### Menu — a workplace section

A first-level section in `menu.json` can also name whose workplace it is:

```json
{
  "title": "Accounting",
  "roles": [ "Accountant" ],
  "items": [ ]
}
```

## Example

A catalog open to everyone for reading, edited by the storekeeper:

```json
{
  "table": "Stores",
  "grants": {
    "Everyone":    [ "view" ],
    "Storekeeper": [ "view", "create", "edit", "delete" ]
  }
}
```

## Notes

- A role key has one spelling: `accountant` is a load error. Verbs are lower case: `"View"` is a load error.
- Only deploy writes roles. The admin assigns roles to users but does not change the dictionary: a role created by the admin would have no right — a right is given only by a line in the file.
- There is no renaming: another key is another role. A role removed from the map stays in the database disabled, because assignments reference it; returned — the assignments are in place.
- There is no "all" shorthand: the set it names would grow with every new verb, towards more access. Three to six words in a list are cheaper.
- There is no `deny`. A user's roles are united: not granted means forbidden.
- `grants` is not layered: a document over the shared table writes its own rights; the root `document` does not give them.
- An endpoint without a line for a role is closed to that role. Completeness of `grants` is not checked yet by loading or by `a2 meta validate`: a forgotten line shows as an access refusal in production. Write `grants` complete at once.
- Migration path: deploy fills the rights table the same way regardless of `useGrants`, so mark up the whole application, review the result, and turn it on with one line. No deploy is needed for that.
- There is no "allow everything" default anywhere. Turned on with no rights — only the admin works.
- A refusal is an error, not emptiness: a list without the right shows "no access", not "no records".
- Save is `edit` if the record is already in the table, otherwise `create`. Create based on needs `create` on the document and `view` on the source.
- A record always belongs to its URL, even without `useGrants`: through the URL of one document you cannot open or change a document of another, although they lie in one table.
- There is no rights cache: a changed assignment works from the next request, without signing in again.
- Rights are not written on a menu item: an item leads to an endpoint and is visible when there is `view` on it. A section is visible while it has something to show.
- `roles` on a menu section is a different question from a right. The organizations catalog is open to `Everyone`, otherwise a storekeeper could not choose the organization in a waybill — and without `roles` this one item would keep the Accounting section visible to the storekeeper.
- The menu is not protection. An item missing from the menu is still reachable by URL and from a browse field. Only `grants` protects.
- Toolbar buttons are not hidden yet: a user sees Post without the `post` right and gets a refusal after pressing it.
- A "which store" restriction (the `boundary` key) can be declared and assigned, but the platform does not apply it yet. Today rights answer only "what may be done".

## Hints

- Exact format: [permissions.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/permissions.md).
