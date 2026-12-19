---
name: jsontron
description: Use when writing or integrating Jsontron schemas and validation in .NET with JsonSchema.Net (rules, assert, report, let keywords, MetaSchemas.Register, Dialect.Jsontron, EvaluationResults).
---

# Jsontron for .NET

`Jsontron` adds Schematron-style business rule keywords (`rules`, `assert`, `report`, `let`) with [jq](https://jqlang.org) expressions (evaluated in-process by `JQLite`) to `JsonSchema.Net` (`.NET 10+`, Native AOT and trimming compatible).

## Setup and Registration

Call `Jsontron.MetaSchemas.Register()` once at startup before building any schema:

```csharp
using System.Text.Json;
using Json.Schema;

// Once per process (idempotent): extends Dialect.Default and BuildOptions.Default.
Jsontron.MetaSchemas.Register();

var schema = JsonSchema.FromText(schemaJson);
var result = schema.Evaluate(doc.RootElement, new EvaluationOptions { OutputFormat = OutputFormat.List });
```

- **Name collision**: `Json.Schema` also defines `MetaSchemas`. Qualify `Jsontron.MetaSchemas.Register()` or alias it (`using JsontronSchemas = Jsontron.MetaSchemas;`).
- **Custom `BuildOptions`**: pass them to `Jsontron.MetaSchemas.Register(options)` before calling `JsonSchema.FromText(text, options)` or `JsonSchema.Build(element, options)`.
- **`$schema` declaration**: schemas can explicitly declare `"$schema": "https://www.schemastore.org/jsontron-0.2.json"` (exposed as `Jsontron.Dialect.Id` and `Jsontron.MetaSchemas.JsontronId`; `Jsontron.Dialect.Jsontron` is Draft 2020-12 plus the four keywords).
- **Public types**:
  - `Jsontron.MetaSchemas`: `Register(BuildOptions? = null)`, `JsontronId`, `Jsontron` (the loaded meta-schema `JsonSchema`).
  - `Jsontron.Dialect`: `Id`, `Jsontron`.
  - `Jsontron.Vocabulary`: `Id`, `Jsontron`.
  - `Jsontron.Keywords`: `RulesKeyword.Instance`, `AssertKeyword.Instance`, `ReportKeyword.Instance`, `LetKeyword.Instance` (standard `IKeywordHandler`s that participate in `if`, `not`, `anyOf`, `oneOf`, `allOf`, `properties`, `items`, `$defs`, `$ref`).

## Keywords and Authoring

All four keywords on a schema object form one rule set:

- **`rules`**: non-empty array of rule objects `{ "context": "<jq>", "asserts"?: [...], "reports"?: [...], "let"?: {...}, "id"?: "..." }`.
  - `context` is evaluated with `.` set to the schema object's instance; each output is a context node. Empty output is vacuously valid.
  - At least one of `asserts` or `reports` (non-empty array of item objects) is required.
- **`assert`**: shorthand for a rule with `"context": "."`. Accepts:
  - `"<jq>"` (failure text is the expression text as written)
  - `{ "test": "<jq>", "message"?: "...", "id"?: "...", "flag"?: "..." | "role"?: "..." }`
  - a non-empty array of strings or objects.
  - Fails when `test` is **not** jq-truthy (`false`, `null`, or empty stream).
- **`report`**: inverse of `assert` (and `reports` inside a rule); same forms as `assert`. Fails when `test` **is** jq-truthy.
- **Merging**: if `assert` or `report` coexists with `rules` on the same schema object, its items merge into the first rule with `"context": "."` (or a new trailing `"context": "."` rule) and evaluate once under the owning keyword (`rules` > `assert` > `report`).
- **`let`**: non-empty object mapping variable names (`[A-Za-z_][A-Za-z0-9_]*`, `root` reserved) to jq expressions.
  - Allowed at schema level (`.` = instance; visible across all rules, contexts, rule `let`s, tests, messages) and rule level (`.` = context node; runs after `context`, shadows schema-level bindings).
  - Evaluates in document order; binds the first stream result (`null` if empty).
- **Variables & jq context**:
  - `.` is the instance (in `context` / schema `let`) or the context node (in `test`, `message`, rule `let`).
  - `$root` is always bound to the full document root at every schema location.
  - `JQLite` implements a portable jq 1.8 profile (`?`, `//`, `try` recommended for optional or variably typed fields).
- **Messages and labels**:
  - Omitting `message` reports the literal `test` string.
  - A `message` not starting with `"` is wrapped as a jq string supporting `\(...)` interpolation (escape as `\\(` in JSON).
  - A `message` starting with `"` (after leading whitespace) is evaluated as a jq expression as-is (first result formatted as string; empty string on `null`, empty stream, or error).
  - Optional `id` (rules and items) and `flag` or Schematron alias `role` (mutually exclusive on items) prefix failures as `[<rule id>][<item id>][flag=<value>] <message>`.

## Build Errors and Evaluation Results

- **Build-time checks**: invalid keyword shapes and invalid jq syntax or unknown jq functions throw `Json.Schema.JsonSchemaException` during `JsonSchema.FromText` / `FromFile` / `Build`. Expressions are compiled once and reused. Unbound `$name` references fail at evaluation time, not build time.
- **Reading errors**:
  - Each failing assert or report produces its own child `EvaluationResults` entry under the owning keyword (`rules`, `assert`, or `report`).
  - `InstanceLocation` is the location of the instance the schema object applies to (not the context node); `EvaluationPath` ends with `/<keyword>`.
  - `OutputFormat.List` flattens results into `result.Details` (check `detail.Errors?.TryGetValue("rules" | "assert" | "report", out var message)`).
  - `OutputFormat.Hierarchical` nests failures under the schema object's result.
  - `OutputFormat.Flag` stops at the first failing rule set without building messages.
- **Runtime jq errors**: a jq error in `let`, `context`, or `test` stops that rule set and reports a single error containing the `JQLite` error text.
- **Performance**: for large arrays, prefer a parent/array `rules` rule with `context` over a per-item rule under `items` that reads `$root`.
