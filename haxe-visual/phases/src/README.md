# phases/src/ — the change-spec / phase registry (intended; scaffold empty)

OWNS (intended, from the Constitution):
The machine-readable change registry that drives every spec-gated mutation:
changes, specs, archive. In the canonical sibling this is `openspec/`
(`config.yaml`, `changes/`, `specs/` — each change names its falsifier; each
spec names the gate that would flip it). Here the folder exists with child
subdirs `discover/`, `design/`, `emit/`, `migrate/` — but they are empty. No
source, no entry file, no test, no build config (`.hxml`), no commit.

REFUSES:
- Will not invent exported names or gates that do not exist on disk. Any name
  above is the sibling's, cited as the intended authority, not a claim that
  this folder implements it.
- Will not let prose stand as proof — a spec is a gate, not a sentence.

INTERFACE (intended):
Every other car-part is a consumer: a change under `discover/` or `design/`
gates an edit elsewhere; the change id is the correlation id that ties intent
to the diff. Until a change file lands, there is nothing to consume.

DONE-LIST:
`NOT PROVEN` — every layer:
- No source files, no tests, no gate scripts, no `.hxml`/build config, no git
  commit. The only authority is the Constitution's car-part definition and the
  sibling's `openspec/` (the canonical implementation this folder is meant to
  mirror). This folder is the spec registry, not code with a mechanical
  pass/fail — its "gate" is whether each named falsifier's script exits 0, and
  none exist yet. A README in an empty scaffold is a promise of intent, not a
  claim of work.
