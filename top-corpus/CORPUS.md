# Corpus: the top corpus

**A corpus is a body of claims about some subject matter.** **The corpus
directory holds it**, and a `{CORPUS.md}` at that directory's root is what
declares it to hold one.

**Three kinds of backticked thing appear here.** A citation, in square brackets,
with an identifier and a locator; a position every corpus has, in braces; and a
plain name, in backticks alone. **Only the first points at something to read.**
The full account is at `./structure/citation.md`, and this is not all of it.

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
2. **`./logic/bootstrap.md`**. The definitions that are not about corpora: a
   vocabulary, a claim, a theory, an interpretation with its two ends, and what
   makes one sound. **It cites nothing at all.**
3. **`./structure/bootstrap.md`**. The three that are about corpora:
   well-formed, reading on, valid. **It cites the logical bootstrap and nothing
   else**, so an apparently circular definition met later is settled across the
   two.
4. **`./logic/marks.md`**. What a section is, and the marks that qualify
   one. **Every section in every corpus is qualified by a mark, whether or not
   it carries one of its own**, since a mark reaches every subsection beneath
   it.
5. **`./structure/structure-of-a-corpus.md`**. **The distinction between
   structure and content**, without which `{structure/}`, `{content/}` and the
   marks are uninterpretable, and what a corpus must have.
6. **`./structure/correctness.md`**. Well-formed, valid and sound. **Read the
   definition of a well-formed corpus first**; it is settled by the directory
   alone and depends on nothing else.
7. **`./structure/corpus-relationships.md`**. Reading on, refinement, the
   content relations, and the naming of the two ends. **Read to the first marked
   specialized section**; the rest is not bootstrap.
8. **`./structure/local-terminology.md`**. Scope, and the two things a scope is
   used for. **Cited by `[self logic/marks.md *]` and
   `[self structure/corpus-relationships.md *]`**, which declare contained
   vocabulary.

**`./structure/content-of-a-corpus.md`** defines what a claim is and what
content is. **It is not in this corpus's bootstrap**, this corpus asserting
almost no content, and **it is in the bootstrap of any corpus that has some.**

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
  is not expected to accumulate. Only `./content/drawing.md`, the direction
  conventions for diagrams, **attached to the corpus definition because a
  drawing is a standard way of communicating about corpora and the orientation
  is arguably part of what *top* means.**
- `{interpretation/}` holds readings of this corpus onto other bodies, and onto
  itself.
- `./logic/` holds what is not about corpora: the apparatus of asserting and
  inferring, and the distinction between logical and subject vocabulary. Beyond
  the bootstrap it holds `./logic/marks.md` and `./logic/additional-marks.md`,
  the second for marks qualifying a document's state. **The directory is
  peculiar to this corpus and optional for any other.**
- `./how-the-bootstrap-works.md` is commentary on the two bootstrap files, kept
  out of them so that neither carries argument.
- `{references.md}` holds every external work this corpus cites, in one file so
  that a reader of any other file need not load them.
- Within `{structure/}`, beyond the bootstrap: `./structure/citation.md`,
  **copied from another repository and to be replaced by a
  definition-by-reference**; `./structure/content-of-a-corpus.md`,
  `./structure/subject-matter.md` for open questions about what a corpus is
  about, and `./structure/corpus-structure.md` for how a corpus is arranged and
  why. **The last is needed to build or maintain a corpus, not to read one.**

## Marks

Defined in `[self logic/marks.md *]`.

## What reads on this corpus

**Nothing other than itself.** This is the top corpus, so **no corpus is above
it and it cites no other corpus authoritatively.** It cites one informatively,
and the entry recording that is in `[self references.md *]`.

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
