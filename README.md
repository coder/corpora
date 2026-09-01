# Corpora

A corpus about corpora: what one is, how it is authored, how its claims are
marked by standing, and how one corpus reads on another.

## What is in this repository

Three things.

- **`corpus/`** is the corpus itself. Its `CORPUS.md` is this repository's
  self-declaration, so the corpus reads on itself like any other.
- **`tools/`** holds checks on corpora: well-formedness, soundness and validity.
  Those concepts span all corpora, which is why the checks live here rather than
  beside any one body. Some are performed by a program and some by a reader;
  both are checks.
- **`corpus/interpretations/`** holds readings of this corpus onto other bodies
  and onto itself. It sits inside `corpus/` because that is where a corpus's
  interpretations always live, under a fixed name.

`drafts/` holds material heading for one of the above that has not settled.
`prompts/` holds prompts that prime a reader for a task, as distinct from
checks, which produce a finding.

## Why it is public

A corpus that cites this one, in a repository anyone can read, produces
citations that resolve for its authors and dangle for every other reader.
Public readability is therefore a constraint on this repository from its first
commit, and a constraint on what may be written into it.

## Status

Created 2026-08-30. Nothing has been triaged in. The structure above is a
declaration of what belongs here, not a description of what is here.
