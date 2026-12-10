# Power Fx Skill

[![Skill](https://img.shields.io/badge/Agent%20Skill-Markdown-2563eb)](#install)
[![MCP](https://img.shields.io/badge/MCP-powerfx--validator-7c3aed)](https://modelcontextprotocol.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Language-US%20English-lightgrey)](#)

Teach a coding assistant to validate Microsoft Power Fx formulas with the official engine **before** they reach an app. This repository holds a single agent skill: it directs the assistant to check every formula through the `powerfx-validator` MCP server — parse plus type check, with rich diagnostics, and **nothing is ever executed**.

Works wherever Power Fx appears: Power Apps canvas apps, Dataverse formula columns, Copilot Studio topics, custom hosts embedding the Power Fx engine, and designer-authored expressions in low-code app platforms.

> **Contents:** [Why](#why) · [How it works](#how-it-works) · [What the skill teaches](#what-the-skill-teaches) · [Requirements](#requirements) · [Install](#install) · [Usage](#usage) · [Reading the result](#reading-the-result) · [Repository layout](#repository-layout) · [Limits](#limits-worth-knowing) · [License](#license)

## Why

A formula that only *looks* right fails at runtime. This skill enforces a compile-before-you-ship habit:

| Without the skill | With the skill |
|---|---|
| Formula pasted into an app, errors found by trial and error | Agent validates first, fixes from structured diagnostics |
| Host references (`ThisItem`, screens) guessed at | Stub-and-check workflow declares host objects explicitly |
| Locale separators assumed | Validated in the authoring locale (`en-US` vs `es-ES`) |
| `Set` / `Collect` / `Patch` unchecked until clicked | Behavior mode bind-checks event formulas statically |

## How it works

```mermaid
sequenceDiagram
    participant U as User / task
    participant A as Agent (skill loaded)
    participant M as powerfx-validator MCP
    U->>A: "Write a formula that ..."
    A->>A: Draft formula + declare symbols<br/>(stub host objects)
    A->>M: powerfx_validate(formula, schemaJson,<br/>locale, expectedType?, validationMode?)
    M-->>A: valid · status · returnType · diagnostics
    alt invalid
        A->>A: Fix from diagnostics
        A->>M: Re-validate
    end
    A-->>U: Write the checked formula into the app/config
```

## What the skill teaches

- **When to validate** — any task that writes, reviews, edits, or debugs a Power Fx formula, even when the request never says “Power Fx”.
- **How to call the validator** in Claude Code and OpenCode v2 (Code Mode), parameter by parameter.
- **Symbol declaration** — scalars, records, tables, and option sets, inline or via a project `powerfx.schema.json`.
- **Host-object stubbing** — declare `ThisItem`, `App`, screen names, and similar host symbols so the rest genuinely type-checks instead of cascading false errors.
- **Locales** — `en-US` (`,` / `.`) versus `es-ES` (`;` / `,`), plus the locale-invariant canonical form worth storing.
- **Result types** — `expectedType` enforcement by name or by structural JSON definition.
- **Behavior formulas** — `Set`, `Collect`, `Patch`, and chained statements through `validationMode: "behavior"` (bind-only; still never executed).
- **Status reading** — `valid`, `invalid`, `unsupported`, `schema-error`, `internal-error`: never treat `unsupported` as a pass.

Every example in the skill was executed against the live server; the full matrix with verbatim results is in [`references/executed-calls.md`](references/executed-calls.md).

## Requirements

| Requirement | Notes |
|---|---|
| `powerfx-validator` MCP server | Provides the single tool `powerfx_validate`. The skill needs a registered, running instance. |
| Assistant with skills + MCP | Claude Code, OpenCode v2, or any host that reads `SKILL.md` folders and speaks MCP over stdio. |
| Schema for real formulas (recommended) | Declare the symbols your expressions may reference — inline, or in a project `powerfx.schema.json` (start from [`examples/`](examples/)). |

The server is local and read-only: it holds no data, makes no network calls, and cannot modify app state.

## Install

This repository root **is** the skill folder. Copy it (or clone it) into your assistant's skills directory as `powerfx`:

```text
<your-project>/.claude/skills/powerfx/
    SKILL.md
    references/executed-calls.md
    examples/
```

For a user-wide install, use the equivalent global skills folder of your host (for example `~/.claude/skills/powerfx/`). Both Claude Code and OpenCode v2 discover skills in `.claude/skills`.

Then register the `powerfx-validator` MCP server in the same project or globally. Minimal shape:

```json
{
  "mcpServers": {
    "powerfx-validator": {
      "command": "<path-to>/powerfx-validator",
      "args": [],
      "env": { "POWERFX_SCHEMA_PATH": "powerfx.schema.json" }
    }
  }
}
```

`POWERFX_SCHEMA_PATH` must resolve **inside** the project working directory. Ship a `powerfx.schema.json` at the project root (copy [`examples/powerfx.schema.json`](examples/powerfx.schema.json)) or pass symbols inline with `schemaJson`.

## Usage

1. Draft the formula.
2. Declare the symbols it may reference; add stubs for host objects such as `ThisItem`.
3. Validate **before** writing the formula into an app or config file — the same way you compile C# before shipping it. Set `locale` to the authoring locale, `expectedType` when the target property demands a type, and `validationMode: "behavior"` for `OnSelect`-style formulas.
4. Fix from the diagnostics; re-validate until `status` is `valid`.

When generating many formulas (for example wiring event triggers into app configuration files), validate **each one** before writing it.

If the server is not connected, fall back to Microsoft's [Power Fx reference](https://learn.microsoft.com/en-us/power-platform/power-fx/formula-reference-canvas-apps) and manual checking — and say so. Never claim a formula is correct without checking it.

## Reading the result

| `status` | Meaning | Next step |
|---|---|---|
| `valid` | Checked and accepted; `returnType` says what it produces | Ship it |
| `invalid` | Proven wrong (syntax, type, or request problems) | Fix from `diagnostics` |
| `unsupported` | Only unresolved references — not proof of an app error | Declare missing symbols, or switch `validationMode` |
| `schema-error` | The schema JSON was invalid; the formula was **not** checked | Fix the JSON, re-validate |
| `internal-error` | Server-side failure; the formula was not checked | Retry; check server stderr if it persists |

## Repository layout

```text
powerfx-skills/
├── SKILL.md                          the skill itself (frontmatter + instructions)
├── references/
│   └── executed-calls.md             verified call matrix with verbatim server results
├── examples/
│   ├── powerfx.schema.json           starter schema to copy into a project
│   └── formulas.md                   annotated validation examples
├── README.md
└── LICENSE
```

## Limits worth knowing

- Formulas are **parsed and type-checked, never executed**. Host functions the engine does not know (`Navigate`, `Notify`, `SubmitForm`, …) come back as `unsupported`, not as errors. Delegation and connector semantics cannot be checked offline.
- Default server limits: formula 8,000 characters, schema JSON 256 KB, 200 symbols, 500 fields, nesting depth 16, 20 diagnostics max. The skill lists the full set.
- Diagnostics come back localized; pass `includeInvariant: true` to also receive the canonical, locale-invariant form worth storing.

## License

MIT. See [LICENSE](LICENSE).

---

<footer>
  <p><strong>Ricardo Lopez Celani</strong><br />
  <a href="mailto:rlopez@consuldata.com.ar">rlopez@consuldata.com.ar</a></p>
</footer>
