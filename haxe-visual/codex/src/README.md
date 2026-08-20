# codex/src/ — the adapter / generated-runtime seam (intended; scaffold empty)

OWNS (intended, from the Constitution):
The replaceable web and integration seam: browser adapters, generated
runtimes, CLI. In the canonical TypeScript seam this is `ts/adapters/`; in the
Haxe workbench the closest analog is the emit surface `kernel/emit/` plus the
evaluator `kernel.eval.Web`. Here the folder exists with child subdirs
`contract/`, `format/` — but they are empty. No source, no entry file, no test,
no build config (`.hxml`), no commit.

REFUSES:
- Will not invent exported names or gates that do not exist on disk. Any name
  above is the sibling's, cited as the intended authority, not a claim that
  this folder implements it.

INTERFACE (intended):
Neighbors import the adapter contract and the format types. Until a source file
lands, there is nothing to import.

DONE-LIST:
`NOT PROVEN` — every layer:
- No source files, no tests, no gate scripts, no `.hxml`/build config, no git
  commit. The only authority is the Constitution's car-part definition and the
  sibling's emit/evaluator surface (the canonical implementation this folder is
  meant to mirror). Fast logic proof cannot run because there is no test and no
  build. A README in an empty scaffold is a promise of intent, not a claim of
  work.
