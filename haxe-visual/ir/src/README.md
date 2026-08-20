# ir/src/ — the typed IR (intended; scaffold empty)

OWNS (intended, from the Constitution):
The typed intermediate representation: node kinds, action data, the document
application type, gates, refusals, and the parsed form. In the canonical
sibling this is `kernel/ir/Ir.hx` (`NodeKind`, `ActionData`, `App`, `Gate`,
`Refusal`, `Parsed`), `Lisp.hx`, `Sect.hx`, `Ser.hx`, `Repair.hx`, `Parse.hx`.
Here the folder exists with child subdirs `primitives/`, `compose/`, `emit/` —
but they are empty. No source, no entry file, no test, no build config
(`.hxml`), no commit.

REFUSES:
- Will not invent exported names or gates that do not exist on disk. Any name
  above is the sibling's, cited as the intended authority, not a claim that
  this folder implements it.

INTERFACE (intended):
Neighbors import the IR types — `Ir.NodeKind`, `Ir.ActionData`, `Ir.App`,
`Ir.Gate`, `Ir.Refusal`, `Ir.Parsed` — the way `ui/`, `golem/`, and `sync/`
do in the sibling. Until a source file lands, there is nothing to import.

DONE-LIST:
`NOT PROVEN` — every layer:
- No source files, no tests, no gate scripts, no `.hxml`/build config, no git
  commit. The only authority is the Constitution's car-part definition and the
  sibling's `kernel/ir/` (the canonical implementation this folder is meant to
  mirror). Fast logic proof — `haxe -cp ir/src --main tests.TestIr --interp`
  (~0.1s) — cannot run because there is no `TestIr` and no build. A README in an
  empty scaffold is a promise of intent, not a claim of work.
