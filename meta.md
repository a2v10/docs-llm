# Metadata

> Endpoints described by one `metadata.json` file — the platform builds tables, queries, screens and client rules from it, with no XAML, SQL or TypeScript. .NET Core only.

- [Metadata Overview](https://docs-llm.a2v10.com/meta/overview.md): What metadata.json is, the closed set of kinds, the file as a difference from defaults, traits, packages, metadata next to classic endpoints
- [Catalogs, Enums and Profile](https://docs-llm.a2v10.com/meta/catalog.md): The list kinds — catalog with folders, tags, owner and storage windows; enum, state and autonum kept in the file; per-user profile slots
- [Documents](https://docs-llm.a2v10.com/meta/document.md): The shared document table, operations, numbering, rows and row kinds (details), creating one document from another (basedOn)
- [Posting, Journals and Ledger](https://docs-llm.a2v10.com/meta/posting.md): The post block and name matching, storno, posting procedures, journal columns, the chart of accounts and double-entry ledger
- [Metadata Reports](https://docs-llm.a2v10.com/meta/report.md): A window onto a journal or ledger — groups, filters, measures, required filters, the report types including ledger reports
- [Fields and Domains](https://docs-llm.a2v10.com/meta/fields.md): Field types as business domains, field keys, NULL versus zero, initialValues sources, presentation
- [Rules and Properties](https://docs-llm.a2v10.com/meta/rules.md): required, when, inherit, vat, computed properties and lookup channels — compiled into the client template
- [Forms and Custom Screens](https://docs-llm.a2v10.com/meta/forms.md): The forms block for list, browse and card layouts; materializing a view or template with "model": "$meta"
- [Metadata Permissions](https://docs-llm.a2v10.com/meta/permissions.md): Roles in app.json, grants on endpoints, the useGrants switch, rights checked in generated SQL, menu derived from rights
- [Metadata Deployment](https://docs-llm.a2v10.com/meta/deploy.md): The a2 tool, validation stages, the three SQL scripts, deploy and deploy --full, an add-only database evolution
- [Example: Warehouse](https://docs-llm.a2v10.com/meta/example.md): A complete stock application — catalogs, VAT enum, four documents over one table, stock journal, turnover report
