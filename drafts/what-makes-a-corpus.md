# What makes a directory a corpus

**Draft, 2026-08-30.** What a directory must have to be a corpus, and why none
of it establishes that the corpus is any good.

## A note on names used here

**`example_corpus/`** stands throughout for a corpus in some other repository,
about some subject matter that is not corpora. It is a placeholder and never a
real directory.

**The top corpus** is the corpus nothing is above. **It reads on every corpus,
and nothing other than itself reads on it.** The source is read from and the
target is read upon, so the corpus above is the one doing the reading. **Reading
on is reflexive**, so every corpus reads on itself and the top corpus is not
special in that respect.

***Top* is a borrowed name**, and the borrowing is explained in `corpus-relationships.md`, "Where the name is borrowed from".

## The problem this solves

**Established.** A workspace holds any number of corpora, each directed at some
particular subject matter. That bounds context growth by topic: an agent working
on one subject need not carry the others.

**Derived.** The arrangement only pays if a corpus can be **found and identified
without being read**. A rule requiring a body to be read before its relevance is
known has already spent the context the arrangement was meant to save.

## What a corpus must have

**Established for the first, Open for the rest.** Three things, of which the
first carries the weight and is settled.

**A `CORPUS.md` at the directory root.** Its presence is what marks the
directory as a corpus, and nothing about its contents is consulted to establish
that. Its contents are the finding aid.

**Established: the name is settled and the convention will be kept**,
2026-08-30. **Two independent arguments support it, from directions that do not
touch**, which is a better position than either alone.

**The mechanical argument**, which is why the file was chosen. One artifact
satisfies both of the first two properties above, and **the split between its
name and its contents is what makes that work**: presence is decidable by a scan
in constant time, without opening anything, while whether the contents are
adequate is not decidable that way at all. **That is well-formedness and
validity, arriving before either word had been applied to it**, and it is what
the planned check in `../tools/` rests on. The name is also explicit and
collides with nothing, which is a smaller point.

**The communicative argument**, Eric's, and the reason for keeping it. **It
communicates to humans**, who meet the word at the moment they meet the thing.
**It locks the word *corpus* to this material and prevents drift entirely**,
which is worth doing in a few places and no more. **Filenames of this kind are a
scarce resource**, and spending one here is apposite.

It sits beside `AGENTS.md` where a repository has one, and they do not compete:
`AGENTS.md` carries instructions to an agent, `CORPUS.md` is the corpus's own
identity and index.

**A `claims/` directory.** The corpus's positions live there. **It is permitted
to be empty.**

**An `interpretations/` directory.** Readings of this corpus onto some other
body. **It is permitted to be empty**, and a corpus that has just been declared
has none.

**Both names are fixed**, as `tools/` is, so that a scan can find them and a
`CORPUS.md` need not say where they are.

Both directories are required even while empty, because an empty directory says
*none yet* where a missing one says nothing at all.

## Finding aid and overview, which differ by direction

**Established, 2026-09-01.** A corpus directory may hold two documents about
itself, distinguished by **the reader's initial state of knowledge** rather than
by audience.

- **`AGENTS.md` is a finding aid.** The reader starts from a **term** and wants
  the explanation. Direction: term to location.
- **`README.md` is orientation.** The reader starts from a **directory** and
  does not know what is in it. Direction: location to contents.

**Audience is the wrong axis.** These are public files, any declaration of
audience is prose, and prose binds no reader. **Direction is a property of the
reader's need** and holds whoever the reader is.

**The test for whether the split is real**: if the two would say the same
things, it is duplication and a drift surface. Two directions of learning
produce different content, so the split earns itself.

## Standing does not apply to structural documents

**Established, 2026-09-01.** `AGENTS.md`, `README.md` and `CORPUS.md` carry no
standing markers. **They act within the structure of a corpus; they are not part
of its content.** Standing attaches to claims about subject matter, and these
documents make none.

**So an error in one is a structural defect rather than a false position.**
There is nothing to retract, and the damage is to the utility of the corpus as a
whole rather than to one claim.

**For `CORPUS.md` this holds in every corpus**, not only the top one. Its
assertions are structural by definition, so epistemic status is simply
irrelevant to them.

### The exemption is stated here, not in the exempt files

**Derived, and it is the same argument one level down.** A line in `AGENTS.md`
saying *standing does not apply to this file* would itself require the reader to
know what standing is, **which is the defect it was written to avoid.** A
smaller claim, falling to the same objection.

**What only a corpus-literate reader needs belongs in the corpus. What a cold
reader needs belongs in the file.** `AGENTS.md` is reachable by reference from
outside any corpus, so an agent arriving there has no corpus context by
construction, and the file must not require any.

**The rule generalises past standing: define, do not depend.** `AGENTS.md` may
define a convention and point at things. It may not use marks, containment
declarations, or citation syntax to make itself intelligible.

## `CORPUS.md` declares, and declares nothing about quality

**Established, and the point most likely to be misread.** `CORPUS.md` is a
**self-declaration of being a corpus**. It is not a declaration of being a good
one, and no part of it is checked by anything at the time it is written.

**A badly written one degrades rather than fails.** In the limit it is
equivalent to the empty corpus: the one that places no restrictions and is
therefore satisfied by everything. **That is a real position and not an error
state**: it is the empty corpus, and `corpus-relationships.md`, "Where the name is borrowed from" says where it
sits.

## Well-formed and valid, which are different questions

**Derived.** The three properties above make a directory a **well-formed**
corpus. Determinable from the directory alone, with no other body present, by a
scan that opens nothing.

**A valid corpus carries a sound interpretation from the top corpus onto
itself**,
saying *this is a corpus, and here is how it satisfies the definition*, with
completeness and structure preservation as the evidence. That requires reading
both bodies and cannot be established by a scan.

**Both are wanted rather than one.** Scanning a workspace needs the cheap
property; relying on what is found needs the expensive one. A corpus is
well-formed on its first commit and becomes valid later, which is the ordinary
sequence.

## What `CORPUS.md` should carry

**Open.** A first attempt.

**A subject statement, first, whose job is to let a reader decline to read.**
Most corpora in a workspace are irrelevant to any given task, and this file
earns its place by making that determination cheap. A subject statement that
cannot be used to skip the corpus has failed at the thing it is for.

Then:

- **Enough to find things in `claims/`. This is a finding aid, not an index.**
  A complete listing becomes a non-local maintenance burden as `claims/` grows
  from a directory into a tree, and every addition anywhere then obliges an edit
  here.
- **What the standing markers mean.** **Stating them and incorporating them by
  reference have the same meaning**, and either is allowed.
- **What reads on this corpus**, which for most corpora is the top corpus and
  nothing else.

Nothing needs to say where `claims/` and `interpretations/` are, the names being
fixed.

## Concentrating self-reference

**Derived, 2026-09-01.** The top corpus necessarily contains self-reference, and
**concentrating it is a design goal**, with a single file as the extremal case.
Bootstrapping is hard to get right and is got right only by taking care, so
confining where care is required is worth something.

**It is weighed against legibility rather than pursued alone.** A file carrying
all of it may become too long to read, and an unreadable bootstrap is not an
improvement on a scattered one.

## Open questions

- **Whether the top corpus is the only corpus needing self-reference.** It is
  not, if a subcorpus relation ever exists: the `CORPUS.md` of a corpus defining
  itself as the top of a subcorpus necessarily refers to itself the same way.
  Eric, 2026-09-01, guessing that is the only other case. **Not ripe, and laid
  aside.**

- **Whether the subject belongs in frontmatter** as well as prose, so a scan can
  report subjects without reading. That buys something only once the number of
  corpora is large.
- **Whether a corpus may contain another corpus.** Nothing here forbids it and
  nothing requires it.
