# Corpus: the top corpus

**A corpus is a body of claims about some subject matter, held in a directory
that a `{CORPUS.md}` at its root declares to be one.**

**This corpus's subject matter is corpora themselves**: what one is, how one is
authored, how its claims are marked, and how one corpus stands in relation to
another. Read it when the question is about corpora. **Any question about a
particular subject matter belongs to the corpus for that subject, not to this
one.**

**This file does two things, and they are different in kind.**

**Its presence declares that this directory is a corpus**, which is what makes
it one. **The declaration says nothing about whether the corpus is any good**,
and nothing here has been checked by anything.

**Its contents are this corpus's finding aid. A finding aid tells a reader where
in a body to go, and whether to go at all.** What else that means, how it
differs from orientation and from an entry point, and whose interest is served
by keeping this file short, are in
`[self structure/corpus-structure.md "Navigation"]`.

## Files required for a complete bootstrap

**Read these to be able to read the rest of this corpus.** Anything not listed
can be read on demand.

**Read in this order. The order is not arbitrary and there is no cycle in it**,
which is set out below.

1. **`{CORPUS.md}`**, this file. The declaration, what is here, and this
   listing.
2. **`./structure/marks.md`**. What a section is, and the marks that qualify
   one. **Every section in every corpus is qualified by a mark, whether or not
   it carries one of its own**, since a mark reaches every subsection beneath
   it.
3. **`./structure/structure-of-a-corpus.md`**. **The distinction between
structure and content**, without which `{structure/}`, `{content/}` and the
marks are uninterpretable, and what a corpus must have.
4. **`./structure/correctness.md`**. Well-formed, valid and sound. **Read the
   definition of a well-formed corpus first**; it is a predicate on a directory
   and depends on nothing else.
5. **`./structure/corpus-relationships.md`**. Reading on, refinement, the
   content relations, and the naming of the two ends. **Read to the first marked
   specialized section**; the rest is not bootstrap.
6. **`./structure/local-terminology.md`**. Scope, and the two things a scope is
   used for. **Cited by `[self structure/marks.md *]` and
   `[self structure/corpus-relationships.md *]`**, which declare contained
   vocabulary.

**`./structure/content-of-a-corpus.md`** defines what a claim is and what
content is. **It is not in this corpus's bootstrap**, this corpus asserting
almost no content, and **it is in the bootstrap of any corpus that has some.**

### There is no reference cycle, and here is the order

**A fresh reader will suspect one**, because a corpus is spoken of as what the
top corpus reads on, and reading on is defined as determining that something is
a corpus. **That appearance comes from taking a consequence for a definition.**

The definitions run in a line:

1. **A well-formed corpus** is a directory with `{CORPUS.md}`, `{structure/}`,
   `{content/}` and `{interpretation/}`. **This needs no other corpus, no
   interpretation, and no relation.** It is decidable by looking.
2. **Reading on** is defined using the predicate above. The predicate does not
   use it.
3. **A valid corpus** is defined using both. Neither uses it.

**"A corpus is what the top corpus reads on" is a consequence and not a
definition.** Written as one it closes the loop; nothing here writes it that
way.

**Forward references remain, and a forward reference is not a cycle.** The two
are easy to confuse and the difference is what this section turns on.

**A forward reference is apparent**: a file uses a term the reader meets later,
so the text feels circular while being read. **A cycle is actual**: a definition
consumes itself, and no reading order dissolves it.

**Every apparent case here is a forward reference**, and each is flagged where
it occurs. `./structure/correctness.md` defining a valid corpus with *from* and
*onto*, named later in `[self structure/corpus-relationships.md *]`, is one
such; `./structure/marks.md` deferring contained vocabulary to
`./structure/local-terminology.md` is another. **Neither is counted, because the
count is not the point: what matters is that the definitions themselves form a
line.**

**The top corpus reading onto itself is self-application, not circularity.** It
is a fixed-point condition on an already-defined relation, which is what
bootstrapping means here.

## What else is here

**The bootstrap above lists what must be read. This names what else a reader is
likely to want**, and nothing named there is repeated here.

**It is not complete, this file being a finding aid and not an index.**
`{structure/}` holds more than is named below, and **the way to see all of it is
to list the directory**, which costs nothing and stays true.

- `{structure/}` holds this corpus's structural theory: the language for
  describing corpus structure, and the claims that hold of it.
- `{content/}` holds its content theory. **This corpus asserts almost nothing
  about arbitrary subject matter, which is the point of it**, so this directory
  is not expected to accumulate. Only
  `./content/drawing.md`, the direction conventions for diagrams, **attached to
  the corpus definition because a drawing is a standard way of communicating
  about corpora and the orientation is arguably part of what *top* means.**
- `{interpretation/}` holds readings of this corpus onto other bodies, and onto
  itself.
- `{references.md}` holds every external work this corpus cites, in one file so
  that a reader of any other file need not load them.
- Within `{structure/}`, beyond the bootstrap: `./structure/citation.md`,
  **copied from another repository and to be replaced by a
  definition-by-reference**; `./structure/content-of-a-corpus.md`,
  `./structure/additional-marks.md` for marks qualifying a document's state, and
  `./structure/corpus-structure.md` for how a corpus is arranged and why. **The
  last is needed to build or maintain a corpus, not to read one.**

## Marks

Defined in `[self structure/marks.md *]`.

## What reads on this corpus

**Nothing other than itself.** This is the top corpus, so **no corpus is above
it and it cites no other corpus.**

**That is a claim about corpus-to-corpus citation and nothing wider.** It cites
works outside the corpus system freely, and must: the borrowings in
`[self structure/correctness.md *]` are citations to Hilbert and Ackermann and
to Gödel. **"No outgoing reference" would be too strong**, and would also invert
the arrow, this corpus being the source for every corpus and so the tail of
many.

**It reads on itself**, which is why it carries a `{CORPUS.md}` like any other.
**That is a peculiarity of this corpus rather than of the relation**: reading on
requires the source to define corpus-hood, and only this corpus does. See
`[self structure/corpus-relationships.md "Only a corpus that defines corpus-hood can be a source"]`.
