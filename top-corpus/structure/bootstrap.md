# The bootstrap

**Definition, Established.** Each entry is available once the entries it uses
are available. Nothing here uses anything from outside this file.

## A mark

A word or short phrase qualifying a section, drawn from a fixed vocabulary, and
saying of that section what kind it is or how much to believe it.

Uses: nothing.

## A well-formed corpus

A directory with a `{CORPUS.md}` at its root, and `{structure/}`, `{content/}`
and `{interpretation/}` directories.

Uses: nothing.

## A well-formed claim

A sentence in the corpus's language, carrying a standing mark, and carrying a
Definition mark where it stipulates.

Uses: a mark.

## A theory

The definitions and claims of a body.

Uses: a well-formed claim.

## An interpretation

A map from a theory onto a target: from the definitions and claims of one body
onto aspects of another.

Uses: a theory.

## A source

The theory an interpretation maps from.

Uses: an interpretation.

## A target

What an interpretation maps onto.

Uses: an interpretation.

## Completeness

Every requisite of a source definition has an image.

Uses: an interpretation, a source, a target.

## Structure preservation

The relationships among the abstract terms hold among their images.

Uses: an interpretation, a source, a target.

## A sound interpretation

An interpretation that is complete and preserves structure.

Uses: an interpretation, completeness, structure preservation.

## Reading on

An interpretation whose source is a corpus's structural theory and whose target
is another corpus.

Uses: a well-formed corpus, an interpretation, a source, a target.

## A valid corpus

A well-formed corpus carrying a sound interpretation from the top corpus onto
itself.

Uses: a well-formed corpus, a sound interpretation, a target, reading on.
