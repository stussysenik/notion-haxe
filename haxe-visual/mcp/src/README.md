# mcp/src/ — the golem / orchestration seam (intended; scaffold empty)

OWNS (intended, from the Constitution):
The orchestration shell: the proposer, the scorecard, the offline strategy,
the MCP bridge. In the canonical sibling this is `golem/` (`Golem.hx`
`shots`/`make`/`pick`, `Gen.hx`, `Score.hx`, `tests/TestGolem.hx`) plus the
provider wire in `kernel/golem/`. Here the folder exists with NO child subdirs
at all — not even empty ones. No source, no entry file, no test, no build
config (`.hxml`), no commit.

REFUSES:
- Will not invent exported names or gates that do not exist on disk. Any name
  above is the sibling's, cited as the intended authority, not a claim that
  this folder implements it.

INTERFACE (intended):
Neighbors call `Golem.make`/`shots`/`pick`, run `Gen` and `Score` as Haxe
tools. Until a source file lands, there is nothing to import.

DONE-LIST:
`NOT PROVEN` — every layer:
- No source files, no tests, no gate scripts, no `.hxml`/build config, no git
  commit, no child subdirs. The only authority is the Constitution's car-part
  definition and the sibling's `golem/` (the canonical implementation this
  folder is meant to mirror). Fast logic proof — `haxe -cp kernel -cp . -cp
  mcp/src --main golem.tests.TestGolem --interp` (~0.1s) — cannot run because
  there is no `TestGolem` and no build. A README in an empty scaffold is a
  promise of intent, not a claim of work.
