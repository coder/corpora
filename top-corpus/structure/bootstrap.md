# The structural bootstrap

**Definition, Established.** Each entry is available once the entries it uses
are available. **The entries it uses that are not here are in**
`[self logic/bootstrap.md *]`, **which is read first and cites nothing at all.**
This file cites that one and nothing else.

**A corpus and the directory holding it are two things**, and the entries below
name them apart. **Some questions about a corpus are settled by its directory
alone**, well-formedness among them; others need what its text says.

## A corpus

Two theories, together with the interpretations from them. One theory is
structural, its subject matter being what makes something a corpus; the other is
content, its subject matter being whatever else the corpus is about.

Uses: `[self logic/bootstrap.md "A theory"]`,
`[self logic/bootstrap.md "An interpretation"]`.

## The corpus directory

The directory holding a corpus. A `{CORPUS.md}` at its root is what declares the
directory to hold one.

Uses: a corpus.

## The top corpus

The name for the corpus this file is part of. Its corpus directory is the parent
of the one holding this file.

Uses: a corpus, the corpus directory.

## A well-formed corpus

A corpus whose corpus directory has a `{CORPUS.md}` at its root and three
directories holding its parts: `{structure/}` its structural theory,
`{content/}` its content theory, and `{interpretation/}` the interpretations
from them. Other directories and files may appear at the root. An ill-formed
claim is part of nothing, and lying under `{structure/}` or `{content/}` does
not put it in either theory.

Uses: a corpus, the corpus directory.

## Reading on

A corpus reads onto the subject matter of its theories, by an interpretation
whose source is that theory.

Uses: a corpus, `[self logic/bootstrap.md "An interpretation"]`,
`[self logic/bootstrap.md "A source"]`.

## A valid corpus

A well-formed corpus carrying a sound interpretation from the top corpus onto
itself.

Uses: a well-formed corpus, the top corpus,
`[self logic/bootstrap.md "A sound interpretation"]`, reading on.
