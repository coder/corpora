# Corpora

A corpus about corpora: what one is, how it is authored, how its claims are
marked by standing, and how one corpus reads on another.

## What is in this repository

- **`top-corpus/`** is the corpus nothing is above. It defines what a corpus is,
  and every corpus is necessarily subject to it.
- **`standard-concept/`** is a corpus of concepts that are common and widely
  reused without being about corpora as such. The top corpus reads onto it, as
  it does onto any corpus.
- **`top-corpus/tools/`** holds checks on corpora: well-formedness, soundness and validity.
  Those concepts span all corpora, which is why the checks live here rather than
  beside any one body. Some are performed by a program and some by a reader;
  both are checks.
- **`top-corpus/interpretation/`** holds readings of this corpus onto other bodies
  and onto itself. It sits inside `top-corpus/` because that is where a corpus's
  interpretations always live, under a fixed name.

`top-corpus/drafts/` holds material heading for one of the above that has not settled.
`top-corpus/prompts/` holds prompts that prime a reader for a task, as distinct from
checks, which produce a finding.

## Status

Created 2026-08-30. **The structure above declares what belongs where**, which
does not depend on how much is in any of it.
