# The structural bootstrap

**Definition, Established.** Each entry is available once the entries it uses
are available. **The entries it uses that are not here are in**
`[self logic/bootstrap.md *]`, **which is read first and cites nothing at all.**
This file cites that one and nothing else.

**A corpus and the directory holding it are two things**, and the entries below
name them apart. **The test: what can be decided by looking at files is about
the corpus directory, and what needs the text's meaning is about the corpus.**

## A corpus

A body of claims about some subject matter, in a common subject vocabulary. A
corpus is not the directory that holds it.

Uses: `[self logic/bootstrap.md "A well-formed claim"]`,
`[self logic/bootstrap.md "The subject vocabulary"]`.

## The corpus directory

The directory holding a corpus. A `{CORPUS.md}` at its root is what declares the
directory to hold one.

Uses: a corpus.

## The top corpus

The name for the corpus this file is part of. Its corpus directory is the parent
of the one holding this file.

Uses: a corpus, the corpus directory.

## A well-formed corpus

A corpus whose corpus directory has a `{CORPUS.md}` at its root, and
`{structure/}`, `{content/}` and `{interpretation/}` directories.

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
