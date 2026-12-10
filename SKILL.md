---
name: powerfx
description: "How to validate Microsoft Power Fx expressions with the official engine through the powerfx-validator MCP server (one tool: powerfx_validate — parse + type check, nothing is ever executed). Use whenever a task writes, reviews, edits or debugs a Power Fx formula — canvas apps, Dataverse formula columns, Copilot Studio topics, custom Power Fx hosts, or Power Fx expression fields in designer-authored app configurations — even if the user never says \"Power Fx\". Covers declaring the symbols a formula may reference (records, tables, option sets), locales (es-ES semicolon/comma separators), expected result types and structural checks, behavior formulas (Set/Collect/Patch) via validationMode, and reading the status and diagnostics the tool returns."
license: MIT
---

# Using the Power Fx validator

`powerfx-validator` is a read-only MCP server holding the official Microsoft Power Fx engine. Its one tool, `powerfx_validate`, answers the question you would otherwise answer by pasting a formula into Power Apps Studio and reading the red underline: is this formula syntactically and type-correct against the symbols it may use, and what type does it return? It parses and binds — it never executes anything, so validating a formula can never touch data or state.

**Default to it whenever a task produces or edits a Power Fx formula**, in any host: canvas apps, Dataverse formula columns, Copilot Studio, a custom engine embedding PowerFx.Interpreter, or designer-authored expressions in low-code app platforms. Validate each formula *before* writing it into an app or config file, the same way you compile C# before shipping it.

## The one tool, and how to call it

| Runtime | Call |
|---|---|
| Claude Code | `mcp__powerfx-validator__powerfx_validate` |
| OpenCode v2 (Code Mode) | from `execute`: `tools["powerfx-validator"].powerfx_validate({ ... })` — bracket notation; the hyphenated server name keeps its hyphen, so `tools.powerfx_validator...` does not exist |

| Parameter | Default | Meaning |
|---|---|---|
| `formula` | required | The Power Fx expression (8,000 characters by default) |
| `schemaJson` | none | `{"symbols":{...}}` declaring the names the formula may reference |
| `locale` | `"en-US"` | BCP-47 locale; changes the separators the parser accepts |
| `expectedType` | none | Enforce the result type: a type name or a JSON type definition |
| `maxDiagnostics` | 10 | Hard cap 20 |
| `includeInvariant` | `false` | Also return the locale-invariant canonical form of the formula |
| `validationMode` | `"expression"` | `"behavior"` to check Set/Collect/Patch and chained statements |

The response carries `valid`, `status`, `validationScope` (`expression` or `behavior`), the inferred `returnType`, `diagnostics` (severity `Error` / `Warning` / `Schema` / `Internal`, character offsets `start` inclusive and `end` exclusive), and `invariantFormula` when requested.

## Read status, not just valid

`valid` is `true` only when the formula was checked and accepted. `status` says why:

| status | meaning | what to do |
|---|---|---|
| `valid` | Checked, no errors | Ship it; `returnType` tells you what it produces |
| `invalid` | Proven wrong — syntax, type, or a request-input problem such as a locale .NET cannot resolve (code `invalid-locale`) | Fix the formula (or the request) from the diagnostics |
| `unsupported` | Checked, but every error is an unresolved reference (`ErrUnknownFunction`, `ErrUnimplementedFunction`, `ErrInvalidName`) | Not proof of an app error: the formula may use host-specific symbols or functions, or misspell a name. Declare the missing symbols in `schemaJson`, or switch `validationMode` |
| `schema-error` | The `schemaJson` / `expectedType` JSON was invalid; the formula was **not** checked | Fix the JSON and re-validate |
| `internal-error` | Server-side failure; the formula was not checked | Retry; if it persists, check the server's stderr log |

A proven violation dominates: a formula with both a verifiable error and an unknown name is `invalid`, not `unsupported`. Never treat `unsupported` as a pass — it means the validator cannot prove anything either way.

## Declare the symbols the formula may reference

`schemaJson` is metadata only (types, never data):

- Scalars: `"Text"`, `"Number"`, `"Decimal"`, `"Boolean"`, `"Date"`, `"DateTime"`, `"DateTimeNoTimeZone"`, `"Time"`, `"Guid"`, `"Color"`, `"Hyperlink"`, `"UntypedObject"`, `"Blob"`, `"Blank"`
- Records and tables: `{"type":"Record"|"Table","fields":{...}}`, nestable
- Option sets: `{"type":"OptionSet","options":[...]}`

Example (verified against the server):

```json
{
  "symbols": {
    "Threshold": "Decimal",
    "Order": {
      "type": "Record",
      "fields": {
        "Total": "Decimal",
        "Lines": { "type": "Table", "fields": { "Sku": "Text", "Qty": "Number" } },
        "Status": { "type": "OptionSet", "options": ["Draft", "Open", "Submitted"] }
      }
    },
    "Status": { "type": "OptionSet", "options": ["Draft", "Open", "Submitted"] }
  }
}
```

With that schema: `Sum(Order.Lines, Qty)` is `valid`, returnType `Number`; `Order.Status = Status.Submitted` is `valid`, returnType `Boolean`. Note the option-set shape: the option-set *symbol* is used only through dot access to its values (`Status.Submitted`), and option values live in fields typed as that option set. Comparing the option-set symbol itself (`Status = Status.Submitted`) is a type error, and a bare option name (`Status = Submitted`) is not recognized.

A project can also carry a standing schema: `powerfx.schema.json` in the working directory (path set by `POWERFX_SCHEMA_PATH`), loaded at server startup. An inline symbol replaces a same-named project symbol **as a whole** (case-insensitive) — there is no partial field merge.

## Host objects: stub, then check the rest

Real formulas reference things the engine has never heard of — `ThisItem` in a gallery row, `Screen1`, `App.ActiveScreen`. Undeclared, a dotted host reference comes back `invalid` with an `ErrInvalidName` at the identifier **and derived errors at every dot after it** (`ErrInvalidDot`, comparisons against `Error`): `If(ThisItem.Price > 100, "High", "Low")` reports the unknown `ThisItem` plus a cascade. Do not read past the first diagnostic — declare a stub for the host object and re-validate; the cascade disappears and the rest of the formula genuinely type-checks:

```json
{ "symbols": { "ThisItem": { "type": "Record", "fields": { "Price": "Number" } } } }
```

→ `valid`, returnType `Text`. Nested host graphs work the same way (`App` as `{"type":"Record","fields":{"ActiveScreen":{"type":"Record","fields":{"Name":"Text"}}}}`), and built-in enums such as `Color.Red` need no declaration. A bare unknown name with no dots (`GhostVariable + 1`) is `unsupported` rather than `invalid` — the dot operator is what turns the unresolved reference into a proven error. Whatever survives stubbing — `ErrUnimplementedFunction` on canvas-host functions like `Navigate` or `Notify` — is an engine limitation, not a formula error.

Every example in this skill was executed against the live server; [references/executed-calls.md](references/executed-calls.md) records the full matrix with verbatim results. Re-run it after an engine or server bump to spot behavior drift.

## Locales

The locale changes what the parser accepts: `en-US` separates arguments with `,` and writes decimals with `.`; `es-ES` uses `;` and `,`. The same text is a different formula per locale — `Sum(1,5; 2,5)` is `valid` in `es-ES` (two-and-a-half plus two-and-a-half) and `invalid` in `en-US`. Always validate with the locale the formula will be authored in. Diagnostic messages come back localized. Pass `includeInvariant: true` to also get the canonical form worth storing: `Concatenate("a"; "b")` in `es-ES` returns `invariantFormula` `Concatenate("a", "b")`.

## Enforce the result type

`expectedType` checks what the formula *returns*, not just that it parses:

- A type name (`"String"`/`"Bool"` are accepted aliases; `Decimal` satisfies a `"Number"` check): `Text(1)` under `expectedType: "Number"` is `invalid` with `ErrExpectedRVTypeMismatch` naming both types.
- A JSON type definition, for structural checking: `Table({a:1})` under `{"type":"Table","fields":{"a":"Text"}}` is `invalid`, with the diagnostic naming the first mismatching field.

## Behavior formulas

`Set`, `Collect`, `Patch` and chained statements are not part of expression mode — `Set(Threshold, 500)` there is `unsupported` ("'Set' is a recognized but not supported function"). Pass `validationMode: "behavior"` to check them: `Set(Threshold, 500)` is `valid` (returnType `Void`), and so is a chain such as `Set(A, 1); Collect(B, {x: A}); Patch(C, First(C), {y: A})`. Behavior mode still only parses and binds — nothing is ever executed.

## Limits

Defaults (server-side overrides via `POWERFX_*` environment variables; invalid values are ignored): formula 8,000 characters; schema and expectedType JSON 256 KB; 200 symbols; 500 fields per merged schema; nesting depth 16; 500 options per option set; diagnostics 10 by default, hard cap 20.

## Workflow, and when the server is absent

Author → validate → fix, per formula: draft it, validate with the schema of the symbols it may use (plus `expectedType` when the target property demands a specific type, and `validationMode: "behavior"` for `OnSelect`-style formulas), fix from the diagnostics, re-validate. When generating many formulas — for example wiring event triggers into app configuration files — validate each one before writing it into the config.

If the server is not connected, fall back to Microsoft's Power Fx formula reference at `https://learn.microsoft.com/en-us/power-platform/power-fx/formula-reference-canvas-apps` and manual checking, and say so. No official equivalent server exists: Microsoft's canvas-apps plugin validates formulas only as part of whole-app authoring against a live Power Apps Studio session, not as a standalone check.
