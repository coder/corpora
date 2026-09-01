# Installing the top corpus into a target corpus

**Draft, 2026-08-31.** How a corpus declares that the top corpus constrains it,
and what has to be in place for that to mean anything.

## Names used here

**The top corpus** is the corpus nothing is above, held in the repository
`coder/corpora`. It is the **source**: it is read from.

**The target corpus** is the corpus being installed into. It is the **target**:
it is read upon. **It is the corpus that consumes the top corpus**, and it lives
in some other repository. It is called the target corpus throughout, including
where it is newly created, since *new* describes its age rather than its
position.

**These instructions are for a target corpus that has none of this yet**, and
are written on the presumption that whoever follows them has little prior
experience. In that case there is exactly one source and one target, and the
unsettled questions about how corpora relate at large do not reach this page.

**`example_corpus/`** stands for the target corpus's directory.

## Two things are installed, and they are of equal rank

**Reading**, so that an agent working in the target repository knows which
corpora bind it and can read them.

**Tools**, so that changes to the target corpus can be **validated by machine**.
The tools depend on definitions in the top corpus, but that dependence does not
make them ancillary: a corpus whose changes cannot be checked is in a worse
position than one nobody can read, because the first fails silently.

Both are required. Only the first is drafted below.

## Before either: check out the repository

**`coder/corpora` is a repository. `../corpora` is a filesystem path.** They are
not interchangeable, and every instruction below depends on which is meant.

1. **Clone the repository `coder/corpora`** somewhere on the machine where the
   target repository is worked on.
2. **Note the working directory of that checkout.** That path is what the
   declaration below must name.

**Predicate.** The path written into the target repository must be the working
directory of a checkout of `coder/corpora`. **It is satisfied when
`<path>/corpus/CORPUS.md` exists and declares the top corpus.** A path that
names some other directory, or a directory that is not a checkout, fails it.

`../corpora` is a convention for a sibling checkout and is used as the example
below. It is not a requirement.

## Part one: reading

Add this to the target repository's `CLAUDE.md`.

```markdown
## Corpora

Before editing any file under a corpus directory listed below, read that
corpus. Before writing new corpus material, or extending an interpretation,
read the top corpus as well.

- **The top corpus**: checked out at `../corpora`. It constrains the corpora
  in this repository. Read `../corpora/prompts/startup.md` first.
- **The corpora in this repository**:
  - `example_corpus/`: one line saying what subject it covers.

A directory is a corpus when it has a `CORPUS.md` at its root. That file says
what the corpus covers, so you can decide whether to read further.

If the checkout is absent, say so and continue. Checks depending on it skip
rather than fail.
```

**Two sentences were removed from an earlier version of this block**: that a
directory is a corpus when it has a `CORPUS.md` at its root, and that the file
says what the corpus covers. **Both are general facts held in the top corpus**,
so a copy here would be a second thing to maintain in every repository that
installs. **The block does not need them, because it enumerates the corpora.** A
reader told which directories are corpora has no use for a rule that recognises
one. See `../corpus/claims/enumeration-and-predicate.md`.

**Requirements the added text must satisfy.**

**There should be one line for the target corpus**, giving its directory and the
subject it covers. This is local knowledge: nobody outside the target repository
can write it, and it changes when that repository changes.

**Ensure the path satisfies the predicate above.** It names a filesystem
location, never the repository name.

**Ensure the block names `CORPUS.md` rather than describing it.** A file name
can be acted on; a description of a file's role cannot.

**The block should carry no content that is true elsewhere.** In particular it
should not reproduce anything from the top corpus's own `CORPUS.md`. A copy
becomes a second thing to maintain, and then a wrong thing, in every repository
holding one.

## Part two: tools

**Not yet started.**

What it has to cover: how the target repository obtains the programs under
`tools/`, how it invokes them over its own corpus directories, and how they are
pinned so that a check means the same thing twice.

## Degrading when the checkout is absent

**A missing checkout should produce a statement of absence, not a failure.**
Someone who has not cloned `coder/corpora` should be told plainly that something
is unavailable and left able to work.

**The same holds for tools**: a check whose tool is missing should skip and say
so.

## Confirming the installation took

**Open.** No mechanical check exists. By hand:

1. An agent starting in the target repository can name the corpora binding it,
   without being told.
2. It can name the checkout path, the path satisfies the predicate, and the
   startup file has been read before corpus work.
3. Removing the checkout produces a statement of absence rather than an error.

**A check for the first two would suit `tools/`**, being a question about
whether an installation is well-formed rather than about any subject matter.

## Open questions

- **Whether `prompts/startup.md` is one file or one per level.** Levels nest,
  level 2 including all of level 1, which argues for one progressive document
  entered at a level rather than several duplicating a common half.
- **Whether the path should be a variable rather than a convention.** A variable
  survives a move to a managed checkout without editing consumers; a convention
  is one less thing to explain. It matters once the checkout stops being a
  sibling.
- **Installing where a repository already holds several corpora**, which this
  page does not cover. That case wants one line for each of them, on the same
  ground as the single one above: the list is local knowledge that nobody
  outside the repository can write.
- **Where the tutorial ends and the corpus begins.** This document is
  instructional prose about using a corpus, which is a different genre from a
  corpus's own positions, and it is not obvious it belongs in the same tree.
