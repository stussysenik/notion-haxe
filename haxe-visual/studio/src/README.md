# studio/src/ — the GUI face / canvas / workspace (intended; scaffold empty)

OWNS (intended, from the Constitution):
The product surface: the retained canvas, the editor's pure document-to-document
moves, the drawing algebra, workspace, treatments, motion, layout. In the
canonical sibling this is `ui/` (`Main.hx`, `Shell.hx` `PageKind`, `Edit.hx`
`target`/`drop`, `Project.hx` `Hit`/`Lay`/`Flow`, `Cam.hx`, `Backend.hx`
`DrawCmd`/`Tok`, `Tools.hx`, `Hist.hx`, `Snap.hx`, `PropKind.hx`, `Dev.hx`,
`Log.hx`). Here the folder exists with child subdirs `canvas/`, `intent/`,
`preview/` — but they are empty. No source, no entry file, no test, no build
config (`.hxml`), no commit.

REFUSES:
- Will not invent exported names or gates that do not exist on disk. Any name
  above is the sibling's, cited as the intended authority, not a claim that
  this folder implements it.

INTERFACE (intended):
Neighbors import from the face — `Shell.PageKind`, `Edit.target`/`drop`,
`Project.Hit`/`Lay`/`Flow`, `Cam`, `Backend.DrawCmd`/`Tok`, `PropKind`,
`Hist`/`Doc` — the way `kernel/` and `sync/` do in the sibling. Until a source
file lands, there is nothing to import.

DONE-LIST:
`NOT PROVEN` — every layer:
- No source files, no tests, no gate scripts, no `.hxml`/build config, no git
  commit. The only authority is the Constitution's car-part definition and the
  sibling's `ui/` (the canonical implementation this folder is meant to mirror).
  Fast logic proof — `haxe -cp studio/src --main tests.TestEdit --interp`
  (~0.1s) — cannot run because there is no `TestEdit` and no build. A README in
  an empty scaffold is a promise of intent, not a claim of work.
