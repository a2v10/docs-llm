# Metadata Deployment

> The `a2` command-line tool and how the database follows the metadata — validation, the three SQL scripts, `a2 meta deploy` and `--full`, and what deploy does to an existing database. .NET Core only.

## Overview

The platform derives the database structure from the metadata. DDL is not written by hand, and there are no versioned migrations (`001_add_email.sql`, `002_rename.sql`): deploy and migration are one sequence that brings the database in line with `metadata.json`. Whether it creates a table or adds a column to a table released long ago depends only on what is already in the database. A change made bypassing deploy is invisible to it, and the divergence stays forever.

One command-line tool does everything, in the form `a2 <object> <action>`. The answer is always JSON `{success, data, error}`: the tool is read by a model, not by a person. It runs from the application root.

`deploydatabase.sql` is not a side effect of deploy but its result. The same text is first written to the file, then executed. So the developer debugs literally what will run at the customer's, and there is no separate "build a release" step: the file is committed and always correct.

Deploy moves one way — it only adds. Nothing that holds data is ever removed. Data changes (recompute sums, fill a new column with a computed value, split a field) are not described by the declaration; they are ordinary handwritten SQL in `app.sql`.

## Syntax

### Commands

| Command | What it does |
|---------|--------------|
| `a2 app config` | Whether the application is metadata-driven, its modules and folders |
| `a2 meta list` | URLs of all endpoints with `metadata.json` |
| `a2 meta validate <endpoint>` | Builds one endpoint and reports an error. Writes nothing, does not read the database |
| `a2 meta deploy` | Brings the database in line with the metadata |
| `a2 meta materialize` | Writes a generated screen to a file — [Forms and Custom Screens](https://docs-llm.a2v10.com/meta/forms.md) |

### Installation

`a2` is a global .NET tool, the package [A2v10.CLI](https://www.nuget.org/packages/A2v10.CLI) on NuGet. It needs the .NET SDK, is installed once per machine and serves all applications on it.

```powershell
dotnet tool install --global A2v10.CLI
dotnet tool update --global A2v10.CLI
a2 --version
```

### Validation stages

`a2 meta validate document/waybillout` does the same build the platform does on the first request — only earlier. Stages run in a chain and stop at the first error:

| Stage | What it checks |
|-------|----------------|
| `declaration` | The endpoint as the platform loads it: fields, references, forms, `post` |
| `schema` | Each key of the file against the schema of its kind: place, case, allowed values |
| `screen` | XAML and template of each form |
| `print` | The model of each print form |
| `localization` | Localization keys the dictionary writes in a different case |

### The three scripts

| File | Content |
|------|---------|
| `MainApp/_sqlscripts/deploydatabase.sql` | The schema from the metadata. Generated, not edited |
| `MainApp/_sqlscripts/app.sql` | Handwritten — assembled from the application's `keys.sql`, `logic.sql`, `init.sql` |
| `WebApp/_sqlscripts/full.sql` | Everything together: the `platformid` key type, the platform scripts, `deploydatabase.sql`, `app.sql`. This is what runs on the customer's database |

`MainApp/_sql/platformid.sql` declares the key type of the application. The author writes it once — the same type as `platformid` in `app.json` — and never changes it.

### deploy and deploy --full

| Command | When | What it does |
|---------|------|--------------|
| `a2 meta deploy` | the application changed | Generates and runs `deploydatabase.sql` (if the metadata changed), then `app.sql`. No project build needed |
| `a2 meta deploy --full` | empty database or a new platform version | Runs `full.sql` — with the platform |

### What deploy does to an existing database

| Change in the metadata | In the database |
|------------------------|-----------------|
| new endpoint, new rows | the table is created completely |
| new field | the column is added |
| field removed | the column stays |
| endpoint removed | the table stays |
| field renamed | a new column appears; the old one stays with its data — move it by hand |

## Example

A failed deploy:

```json
{
  "success": false,
  "error": {
    "message": "The object 'UNQ_Agents_Code' is dependent on column 'Code'.",
    "file": "MainApp/_sqlscripts/deploydatabase.sql",
    "lineFrom": 214,
    "lineTo": 217
  }
}
```

The message is from SQL Server as is; `lineFrom` / `lineTo` are the bounds of the batch in `file`. Fix the source, not the script: all three scripts are generated, and an edit in them disappears on the next run. A batch of `deploydatabase.sql` is `metadata.json`; a batch of the handwritten part is the `keys.sql`, `logic.sql` or `init.sql` it came from.

## Notes

- The `a2` version always equals the platform version of the application: they are updated together. Every command notices a mismatch itself and refuses, naming both versions. Update the tool every time the platform packages are updated.
- One error per run. Where the choice is closed, the message lists what is allowed (`Available: …`). There is no "whole project" scope: validate the endpoint just edited.
- `passed` does not prove that JavaScript expressions, conditions and procedure SQL work, that save and posting work, that the print form prints, or that the endpoint is in the menu. That shows only at run time.
- `--full` always goes in a pair with a build: first `dotnet build WebApp`, then `a2 meta deploy --full`. The build puts the platform scripts; without it `--full` applies the old ones.
- A new database: `--full` installs the platform and the handwritten SQL; the application tables are created by the next `a2 meta deploy`.
- During development the platform deploys metadata changes itself — on the first request after the files change. But it does not run `app.sql`: handwritten SQL reaches the database only through `a2 meta deploy`.
- Generation is deterministic: the same metadata gives the same bytes. The diff of the file in a commit is the answer to "what will this commit do to the database".
- The desired state is stored in the database itself (schema `a2meta`), so applying needs only the script — neither metadata nor the tool on the customer's server.
- Deploy is marked successful by its last step. Failed midway — running again is safe and continues from the same place.
- Edits that do not reach the database (descriptions, synonyms) do not start a deploy: `"applied": false`.
- A change of type, length or nullability of an existing column is not applied today: the column stays as it was, without a warning.
- Idempotence of handwritten data changes in `app.sql` is the author's job (`where … is null`, existence checks).

## Hints

- Exact format: [cli.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/cli.md), [validate.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/validate.md), [deploy_and_migrations.md](https://github.com/a2v10/llm/blob/master/plugins/a2v10-plugin/skills/a2v10meta/references/deploy_and_migrations.md).
