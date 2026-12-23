# Agent instructions

## Live documentation (asbuilt)

Before you start, run `asbuilt brief`: where the project stands and how old that is, what changed since, which
notes to trust and which to read. `asbuilt brief <words or paths>` finds the notes about a task.

Notes under `docs/vault/` are bound to the code they mention (names in backticks). A pre-commit gate blocks
any commit that changes code a note mentions until the note is reconciled: edit the note and commit
again (the commit stamps it), or if it is still right run `asbuilt ack <note> ... -m "<why>"` and commit.
New and edited notes are stamped by the commit that contains them; nothing else to run. `asbuilt affected`
lists the notes your uncommitted changes touch; `asbuilt coverage` shows which claims are checked.

In notes, name the code a sentence is about: `getProjects()`, `Box.area`, `<ProjectCard />`,
`package.json#scripts.build`. Where several files define a name, write `path/to/file.py#name`. A path to a
module of up to 600 lines binds the whole file, so every change to it asks; a path to a larger one binds only
its default export, and a path to a JSON or TOML file only says that the file exists. When you write that
something isn't there yet, say until when: "no export yet, until `run_export()`". The commit that adds it
then asks about that line.

Write notes in `docs/vault/` (see `docs/vault/Home.md` for the layout); commit them and they are stamped. Session logs go in `Sessions/` and are never checked.
