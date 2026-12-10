# Validation examples

All results below come from the live `powerfx-validator` server using
[`powerfx.schema.json`](powerfx.schema.json). The full verified matrix lives in
[`../references/executed-calls.md`](../references/executed-calls.md).

## Expression mode

| Formula | Result |
|---|---|
| `Sum(Order.Lines, Qty)` | `valid`, returns `Number` |
| `Order.Status = Status.Submitted` | `valid`, returns `Boolean` |
| `If(ThisItem.Price > 100, "High", "Low")` | `valid`, returns `Text` (with the `ThisItem` stub declared) |
| `Text(1)` with `expectedType: "Number"` | `invalid` — `ErrExpectedRVTypeMismatch` |
| `Sum(1,5; 2,5)` in `es-ES` | `valid` — 2.5 + 2.5 |
| `Sum(1,5; 2,5)` in `en-US` | `invalid` — the same text is a different formula per locale |

Option sets are used only through dot access to their values (`Status.Submitted`).
Comparing the option-set symbol itself, or using a bare option name, is a type
error.

## Behavior mode

Behavior functions are rejected in expression mode. Pass
`validationMode: "behavior"` to check them (parse + bind only, nothing executes):

| Formula | Result |
|---|---|
| `Set(Threshold, 500)` | `valid`, returns `Void` |
| `Set(A, 1); Collect(B, {x: A}); Patch(C, First(C), {y: A})` | `valid` when `A`, `B`, and `C` are declared |

## Reading the status

`valid` is `true` only when the formula was checked and accepted. Otherwise read
`status`: `invalid` (proven wrong), `unsupported` (unresolved references only —
declare the missing symbols and re-validate), `schema-error` (the schema JSON is
wrong; the formula was not checked), or `internal-error` (retry).
