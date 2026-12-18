# Project rules for Claude

## What this is

RucksackSolver-Java solves the knapsack problem with dynamic programming and with an FPTAS, in Java.
It is a NetBeans project. `README.md` is the user documentation, a sibling repository holds the C#
implementation.

- `src/rucksacksolverjava/`: the sources, split into `Implementation`, `Interfaces` and `Models`.
  `Main.java` is the entry point.
- `build.xml`, `manifest.mf`, `nbproject/`: the NetBeans and Ant build files.
- `build/` and `dist/`: build output that is checked in, see the quirk below.

## Building and running

Open in NetBeans, or build with Ant:

```bash
ant jar
```

The prebuilt jar is `dist/RucksackSolverJava.jar`.

## Known quirks

- **Build output is checked into the repository.** `build/classes/**/*.class` and
  `dist/RucksackSolverJava.jar` are tracked. That is the existing state, do not delete them as a
  "cleanup" in an unrelated change, and do not expect them to match a fresh build byte for byte.
- **`nbproject/private/` is tracked too.** It holds machine specific NetBeans paths, leave it alone.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
