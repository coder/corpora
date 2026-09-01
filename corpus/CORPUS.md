# Corpus: corpora

**Subject.** What a corpus is, how one is authored, how its claims are marked by
standing, and how one corpus reads on another. Read this corpus when the
question is about corpora themselves. **Any question about a particular subject
matter belongs to the corpus for that subject, not to this one.**

**This file is a self-declaration.** It asserts that this directory is a corpus.
It does not assert that the corpus is any good, and nothing here has been
checked by anything.

## Files required for a complete bootstrap

**Read these to be able to read the rest of this corpus.** Anything not listed
can be read on demand.

1. **`CORPUS.md`**, this file. The declaration, what is here, where things go,
   and this listing.
2. **`standing.md`**. The four levels, without which the marks on every section
   are uninterpretable.
3. **`correctness.md`**. Well-formed, valid and sound. What a corpus is, is
   stated in those terms.

**Incomplete, and knowingly so.** `correctness.md` uses `top corpus` and the
`from`/`onto` convention, both defined in `../drafts/corpus-relationships.md`.
**A root file resting on a draft is backwards**, and it is tolerated while those
are drafts. **The bootstrap is not complete at the time these are committed.**

## What is here

- `standing.md` defines the four levels of standing.
- `correctness.md` defines well-formed, valid and sound.
- `claims/` holds this corpus's theorems.
- `interpretations/` holds readings of this corpus onto other bodies, and onto
  itself.

## Where things go

**Definitions go in this corpus's root. Theorems go in `claims/`**, unless a
theorem is required for a definition, in which case it goes in the root beside
what it grounds.

## Standing

Defined in `standing.md`.

## What reads on this corpus

**Nothing other than itself.** This is the top corpus, so it has no outgoing
reference to another corpus.

**It reads on itself**, which is why it carries a `CORPUS.md` like any other.
**Reading on is reflexive**, so this is the ordinary case rather than a
peculiarity of being the top corpus: every corpus reads on itself. See
`claims/ordering-on-corpora.md`.
