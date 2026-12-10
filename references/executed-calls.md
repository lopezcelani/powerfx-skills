# Executed call matrix — `powerfx_validate`

Every call below was executed against the live `powerfx-validator` server and the
response recorded verbatim. The examples in [SKILL.md](../SKILL.md) are drawn
from this matrix. Re-run the matrix after a server rebuild or a
PowerFx.Interpreter version bump and diff the responses to spot behavior
drift — the status/diagnostic model is the contract; changes here are changes
to the skill's teaching.

## Environment (first recorded run)

| Item | Value |
|---|---|
| Server | `powerfx-validator` (stdio, the standalone `powerfx-validator` MCP server) |
| Engine | PowerFx.Interpreter 1.8.1 |
| MCP SDK | ModelContextProtocol 2.4.0, Hosting 10.0.0 |
| Target | net10.0 |
| Date | 2026-11-19, Windows (win-x64) |
| Harness | OpenCode v2 Code Mode, called via `execute` |

## How to re-run

- Claude Code: `mcp__powerfx-validator__powerfx_validate` with the
  parameters shown per call.
- OpenCode v2: from `execute`, `tools["powerfx-validator"].powerfx_validate({ ... })` —
  bracket notation; `tools.powerfx_validator...` (underscored) does not exist.
- No schema file was set (`POWERFX_SCHEMA_PATH` unset), so every result below
  is from inline `schemaJson` only.

## 1. Basic expression with a schema symbol

`formula: "Threshold > 100"`,
`schemaJson: {"symbols":{"Threshold":"Decimal"}}`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Boolean","diagnostics":[]}
```

Read: symbol declared as Decimal compares to a number literal; result Boolean. EXECUTED ✅

## 2. Nested record/table, inferred return type

`formula: "Sum(Order.Lines, Qty)"`,
`schemaJson: {"symbols":{"Order":{"type":"Record","fields":{"Total":"Decimal","Lines":{"type":"Table","fields":{"Sku":"Text","Qty":"Number"}}}}}}`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Number","diagnostics":[]}
```

Read: aggregate over a nested table's column. EXECUTED ✅

## 3. Option sets — three shapes, only one is right

Schema (shared by all three): `{"symbols":{"Order":{"type":"Record","fields":{"Status":{"type":"OptionSet","options":["Draft","Open","Submitted"]}}},"Status":{"type":"OptionSet","options":["Draft","Open","Submitted"]}}}`

**3a. Option-set symbol compared to its own value — type error:**
`formula: "Status = Status.Submitted"`

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrIncompatibleTypesForEquality_Left_Right","message":"Incompatible types for comparison. These types can't be compared: OptionSet (Status), OptionSetValue (Status).","start":7,"end":8}]}
```

**3b. Bare option name — not recognized:**
`formula: "Status = Submitted"`

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'Submitted' isn't recognized.","start":9,"end":18},{"severity":"Error","code":"ErrIncompatibleTypesForEquality_Left_Right","message":"Incompatible types for comparison. These types can't be compared: OptionSet (Status), Error.","start":7,"end":8}]}
```

**3c. Option value alone — the reference form:**
`formula: "Status.Submitted"`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"OptionSet","diagnostics":[]}
```

**3d. Record field typed as the option set vs the option value — the correct comparison:**
`formula: "Order.Status = Status.Submitted"`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Boolean","diagnostics":[]}
```

**3e. Same, wrapped in If — EXECUTED with a retry after 3d's first attempt
returned `schema-error` because the submitted `schemaJson` had a stray `}`
(malformed JSON, not a concept failure — itself evidence of the
`schema-error` path):**
`formula: "If(Order.Status = Status.Submitted, \"done\", \"pending\")"`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Text","diagnostics":[]}
```

Read: the option-set symbol is used only through dot access to its values;
values live in fields typed as that option set.

## 4. Locales

**4a. es-ES separators (`,` decimals, `;` arguments):**
`formula: "Sum(1,5; 2,5)"`, `locale: "es-ES"`, `expectedType: "Number"`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Decimal","diagnostics":[]}
```

Read: two-and-a-half plus two-and-a-half; `Decimal` satisfies the `"Number"`
expectedType.

**4b. The same text in en-US — a different (invalid) formula:**
`formula: "Sum(1,5; 2,5)"`, `expectedType: "Number"`

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrOperatorExpected","message":"Expected operator. We expect an operator such as +, *, or & at this point in the formula.","start":7,"end":8},{"severity":"Error","code":"ErrInvalidArgs_Func","message":"The function 'Sum' has some invalid arguments.","start":0,"end":3}]}
```

**4c. Canonical form:**
`formula: "Concatenate(\"a\"; \"b\")"`, `locale: "es-ES"`, `includeInvariant: true`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Text","diagnostics":[],"invariantFormula":"Concatenate(\"a\", \"b\")"}
```

Read: `includeInvariant` returns the locale-invariant form worth storing.

**4d. Loosely-formatted locale tags are resolved by .NET, not rejected.**
`formula: "1 + 1"`, `locale: "not-a-locale"` → `valid` (".NET resolves many
loosely-formatted tags (e.g. 'not-a-locale' -> 'not')" — LocaleTests.cs). A
syntactically invalid name like `invalid` is rejected with severity `Schema`,
code `invalid-locale`. EXECUTED ✅ (the server unit suite pins the second half).

## 5. Expected result type

**5a. Scalar mismatch:**
`formula: "Text(1)"`, `expectedType: "Number"`

```json
{"valid":false,"status":"invalid","validationScope":"expression","returnType":"Text","diagnostics":[{"severity":"Error","code":"ErrExpectedRVTypeMismatch","message":"Type mismatch between source and target types. Expected Number; Found Text."}]}
```

**5b. Decimal satisfies a Number check:**
`formula: "1.5"`, `expectedType: "Number"`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Decimal","diagnostics":[]}
```

**5c. Structural match:**
`formula: "Table({a:1})"`, `expectedType: {"type":"Table","fields":{"a":"Number"}}`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Table","diagnostics":[]}
```

**5d. Structural mismatch names the field:**
`formula: "Table({a:1})"`, `expectedType: {"type":"Table","fields":{"a":"Text"}}`

```json
{"valid":false,"status":"invalid","validationScope":"expression","returnType":"Table","diagnostics":[{"severity":"Error","code":"ErrExpectedRVFieldTypeMismatch","message":"Type mismatch between source and record types. Field name: a Expected Text; Found Decimal."}]}
```

## 6. Behavior mode

**6a. Set in behavior mode — valid, Void:**
`formula: "Set(Threshold, 500)"`, `schemaJson: {"symbols":{"Threshold":"Decimal"}}`, `validationMode: "behavior"`

```json
{"valid":true,"status":"valid","validationScope":"behavior","returnType":"Void","diagnostics":[]}
```

**6b. The same Set in default expression mode — unsupported:**
`formula: "Set(Threshold, 500)"`, `schemaJson: {"symbols":{"Threshold":"Decimal"}}`

```json
{"valid":false,"status":"unsupported","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrUnimplementedFunction","message":"'Set' is a recognized but not supported function.","start":0,"end":19}]}
```

**6c. Chained behavior statements:**
`formula: "Set(A, 1); Collect(B, {x: A}); Patch(C, First(C), {y: A})"`,
`schemaJson: {"symbols":{"A":"Number","B":{"type":"Table","fields":{"x":"Number"}},"C":{"type":"Table","fields":{"y":"Number"}}}}`,
`validationMode: "behavior"`

```json
{"valid":true,"status":"valid","validationScope":"behavior","returnType":"Record","diagnostics":[]}
```

## 7. Status model

**7a. Pure unimplemented function — unsupported, not invalid:**
`formula: "Navigate(Screen1, Fade)"`

```json
{"valid":false,"status":"unsupported","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrUnimplementedFunction","message":"'Navigate' is a recognized but not supported function.","start":0,"end":23},{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'Screen1' isn't recognized.","start":9,"end":16},{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'Fade' isn't recognized.","start":18,"end":22}]}
```

**7b. Unknown bare symbol — unsupported:**
`formula: "GhostVariable + 1"`

```json
{"valid":false,"status":"unsupported","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'GhostVariable' isn't recognized.","start":0,"end":13}]}
```

**7c. A proven error dominates unresolved references — invalid, not unsupported**
(StatusTests pins `If(true) & Ghost`): a verifiable arity violation coexisting
with an unknown name reports `invalid`. EXECUTED ✅ (unit suite).

**7d. Malformed schema — formula not checked:**
`formula: "Threshold > 1"`, `schemaJson: "{ broken"`

```json
{"valid":false,"status":"schema-error","validationScope":"expression","diagnostics":[{"severity":"Schema","code":"invalid-json","message":"Schema JSON is not valid JSON: ..."}]}
```

EXECUTED ✅ (unit suite: `InvalidInlineSchema_IsSchemaError_FormulaNotChecked`;
one live variant observed in 3e's first attempt).

## 8. Host objects — stub, then check the rest

**8a. Undeclared dotted host reference — invalid with a cascade:**
`formula: "If(ThisItem.Price > 100, \"High\", \"Low\")"` (no schema)

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'ThisItem' isn't recognized.","start":3,"end":11},{"severity":"Error","code":"ErrInvalidDot","message":"The '.' operator cannot be used on Error values.","start":11,"end":17}]}
```

Read: first diagnostic is the real cause; everything after it is derived.

**8b. Same formula, ThisItem stubbed — valid:**
`schemaJson: {"symbols":{"ThisItem":{"type":"Record","fields":{"Price":"Number"}}}}`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Text","diagnostics":[]}
```

**8c. Nested host graph stubbed; residual errors are engine limitations, not
formula errors:**
`formula: "If(App.ActiveScreen.Name = \"Orders\" && ThisItem.Total > 0, Navigate(Screen2), Notify(\"done\"))"`,
`schemaJson: {"symbols":{"App":{"type":"Record","fields":{"ActiveScreen":{"type":"Record","fields":{"Name":"Text"}}}},"ThisItem":{"type":"Record","fields":{"Total":"Decimal"}}}}`

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrUnimplementedFunction","message":"'Navigate' is a recognized but not supported function.","start":59,"end":76},{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'Screen2' isn't recognized.","start":68,"end":75},{"severity":"Error","code":"ErrUnimplementedFunction","message":"'Notify' is a recognized but not supported function.","start":78,"end":92},{"severity":"Error","code":"ErrInvalidArgs_Func","message":"The function 'If' has some invalid arguments.","start":0,"end":2}]}
```

Read: the stubbed parts (`App.ActiveScreen.Name`, `ThisItem.Total`) no longer
appear; what is left is `Navigate`/`Notify` being unimplemented in the engine
plus the still-undeclared `Screen2`.

**8d. Control property against a built-in enum — valid with a stub:**
`formula: "Screen1.Fill = Color.Red"`,
`schemaJson: {"symbols":{"Screen1":{"type":"Record","fields":{"Fill":"Color"}}}}`

```json
{"valid":true,"status":"valid","validationScope":"expression","returnType":"Boolean","diagnostics":[]}
```

**8e. Same, undeclared — the cascade again:**
`formula: "Screen1.Fill = Color.Red"` (no schema)

```json
{"valid":false,"status":"invalid","validationScope":"expression","diagnostics":[{"severity":"Error","code":"ErrInvalidName","message":"Name isn't valid. 'Screen1' isn't recognized.","start":0,"end":7},{"severity":"Error","code":"ErrInvalidDot","message":"The '.' operator cannot be used on Error values.","start":7,"end":12},{"severity":"Error","code":"ErrIncompatibleTypesForEquality_Left_Right","message":"Incompatible types for comparison. These types can't be compared: Error, Enum (Color).","start":13,"end":14}]}
```

Read: `Color.Red` is a built-in enum and needs no declaration; only `Screen1`
had to be stubbed.
