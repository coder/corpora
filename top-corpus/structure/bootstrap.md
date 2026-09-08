# The structural bootstrap

**Definition, Established.** Each entry is available once the entries it uses
are available. **The entries it uses that are not here are in**
`[self logic/bootstrap.md *]`, **which is read first and cites nothing at all.**
This file cites that one and nothing else.

## A well-formed corpus

A directory with a `{CORPUS.md}` at its root, and `{structure/}`, `{content/}`
and `{interpretation/}` directories.

Uses: nothing.

## Reading on

An interpretation whose source is a corpus's structural theory and whose target
is another corpus.

Uses: a well-formed corpus, `[self logic/bootstrap.md "An interpretation"]`,
`[self logic/bootstrap.md "A source"]`, `[self logic/bootstrap.md "A target"]`.

## A valid corpus

A well-formed corpus carrying a sound interpretation from the top corpus onto
itself.

Uses: a well-formed corpus,
`[self logic/bootstrap.md "A sound interpretation"]`,
`[self logic/bootstrap.md "A target"]`, reading on.
