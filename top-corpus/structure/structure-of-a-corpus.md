# The structure of a corpus

**This file is about structure only.** What licenses that limit is the
distinction below, which is why it comes first.

## Structure and content

**Established.** A corpus has two theories, and they are separate.

**Its structure** is what makes it a corpus: the directories it has, the marks
its sections carry, how it stands to other corpora. **Structure is inwardly
directed**, concerned with the well-formedness of a corpus rather than with any
subject.

**Its content** is what it asserts about its subject matter. **Content is
outwardly directed** and is about whatever the corpus is about.

**Nothing implies across the boundary.** No structural claim implies a content
claim, and no content claim implies a structural one. **Each theory closes under
implication separately.**

**Three consequences follow, and they are why the distinction is bootstrap.**

- **The two live in separate directories**, `{structure/}` and `{content/}`, so
  the boundary is visible rather than remembered.
- **A contradiction in one does not reach the other.** The damage is partitioned
  by construction rather than by an argument about relevance.
- **Structure is a type system and content is a theory.** Type checking is
  decidable and logical consequence is not, which is why structural checks are
  cheap and content checks need a reader.

### Subject matter is a sum

> **Specialized.** This section assumes type vocabulary. **The plain statement
> above is sufficient**, and a reader who never needs the distinction never needs
> this.

**Subject matter is a sum with two variants, structure and content.** It is a
proper sum, not an untagged one: **the discriminator is the directory.** A claim
in `{structure/}` is structural and a claim in `{content/}` is content, and
nothing else has to be consulted.

**So use *subject matter* where either variant will do, and name the variant
where it matters.** *Findings holds verifiable facts about the subject matter*
is correct as written, a Finding being able to concern either.

**Defining a variant by the sum is the error to avoid.** Saying that a claim is
content *because it is about the subject matter* says nothing, both variants
being about it.

**The two variants are radically lopsided in practice.** `{structure/}` holds
claims about corpora, so **almost every corpus has an empty one**, and the top
corpus is close to the only one that ever fills it. **The symmetry of the two
directory names is misleading**: an author who expects both to fill will put
things in `{structure/}` that are not about corpora at all.

**The boundary blocks implication, not citation.** Content claims are marked by
standing, which is structural, so content cites structure constantly. **A
cross-directory citation is not a violation.**

**The top corpus asserts almost no content.** Its subject matter is corpora, and
claims about corpora are structural. See `../content/` for the little it does
assert.

## What a corpus must have

**Established.** Four things, of which the first carries the weight.

**A `{CORPUS.md}` at the directory root.** Its presence is what marks the
directory as a corpus, and nothing about its contents is consulted to establish
that. **Its contents are the corpus's finding aid**, and no other document
carries that name.

**A `{structure/}` directory.** The corpus's structural theory. **Permitted to
be empty.**

**A `{content/}` directory.** The corpus's content theory. **Permitted to be
empty.**

**An `{interpretation/}` directory.** Every reading in which this corpus is one
end: readings from its theories onto other bodies, and the reading from the top
corpus onto it that makes it valid. **Permitted to be empty**, and a corpus that
has just been declared has none.

**An entry holds alignments as well as misalignments**, so that agreement need
not be rederived on every encounter. **A reading that records only where two
bodies disagree makes the reader establish agreement afresh every time**, which
is the cost the directory exists to avoid.

**The names are fixed**, so that a scan can find them and a `{CORPUS.md}` need
not say where they are. **The directories are required even while empty**,
because an empty directory says *none yet* where a missing one says nothing at
all.

**Formally this is well-formedness**, defined in
`[self structure/correctness.md *]`.

### The name `{CORPUS.md}` is settled

**Established, 2026-08-30. Two independent arguments support it, from directions
that do not touch**, which is a better position than either alone.

**The mechanical argument.** One artifact satisfies both the marking and the
finding aid, and **the split between its name and its contents is what makes
that work**: presence is decidable by a scan in constant time, without opening
anything, while whether the contents are adequate is not decidable that way at
all. That is well-formedness and validity, arriving before either word had been
applied to it.

**The communicative argument.** **It communicates to humans**, who meet the word
at the moment they meet the thing. **It locks the word *corpus* to this material
and prevents drift entirely**, which is worth doing in a few places and no more.
**Filenames of this kind are a scarce resource**, and spending one here is
apposite.

It sits beside `{AGENTS.md}` where a repository has one, and they do not
compete: `{AGENTS.md}` carries instructions to an agent, `{CORPUS.md}` is the
corpus's own identity and finding aid.

## `{CORPUS.md}` declares, and declares nothing about quality

**Established.** The point most likely to be misread. `{CORPUS.md}` is a
**self-declaration of being a corpus**. It is not a declaration of being a good
one, and no part of it is checked by anything at the time it is written.

**A badly written one degrades rather than fails.** In the limit it is
equivalent to the empty corpus: the one that places no restrictions and is
therefore satisfied by everything. **That is a real position and not an error
state.**

## What `{CORPUS.md}` should carry

**Open.** A first attempt.

**A subject statement, first, whose job is to let a reader decline to read.**
Most corpora in a workspace are irrelevant to any given task, and this file
earns its place by making that determination cheap.

Then:

- **Enough to find things, and no more. This is a finding aid, not an index.** A
  complete listing becomes a non-local maintenance burden as the directories
  grow into trees, and every addition anywhere then obliges an edit here.
- **What the marks mean.** **Stating them and incorporating them by reference
  have the same meaning**, and either is allowed.
- **What reads on this corpus**, which for most corpora is the top corpus and
  nothing else.
- **The files required for its own bootstrap.** Each corpus enumerates its own;
  the top corpus's listing is not a template.

Nothing needs to say where `{structure/}`, `{content/}` and `{interpretation/}`
are, the names being fixed.

## Open questions

- **Whether the subject statement belongs in frontmatter** as well as prose, so
  a scan can report subjects without reading. That buys something only once the
  number of corpora is large.
- **Whether a corpus may contain another corpus.** Nothing here forbids it and
  nothing requires it.
- **Whether the top corpus is the only corpus needing self-reference.** It is
  not, if a subcorpus relation ever exists. **Not ripe, and laid aside.**
