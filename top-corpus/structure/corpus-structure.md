# Corpus structure in practice

**How a corpus is arranged, and why.** This builds on `corpus-relationships.md`,
which says how corpora stand to one another; this says how one is put together
so that it can be used.

**None of it is required to read a corpus.** It is required to build or maintain
one, which is why it is not in the bootstrap.

## What the top corpus admits

**Established.** **Necessity against contingency.** Every corpus is *perforce* subject matter for
what the top corpus defines: well-formedness, validity, soundness, the marks.
**Those are necessary.** A concept that is merely useful, however widely, is
**contingent** and does not belong there.

**The pressure runs inward.** A widely useful concept will always have some
argument for being defined at the base, and **admitting it makes the base larger
for every corpus that must read it.** `../../standard-concept/` exists so that such
concepts have a home that is not the top corpus.

**Stated because it will never be easier to apply than now.**

## Where things go

**Established.** **A corpus's theories live in `structure/` and `content/`**, and **definitions
and claims sit together within each**, being one theory rather than two kinds of
thing. What separates the two directories is what the claims are *about*, not
whether they are definitions.

**And unless it is a short instruction a reader needs at bootstrap.** The rule
serves findability, so **bootstrap need overrides genre for something brief**. A
one-line consequence that an agent must have in order to apply a definition stays
with the definition rather than being correct and unreachable.

## Finding aid and overview, which differ by direction

**Established, 2026-09-01.** A corpus directory may hold two documents about
itself, distinguished by **the reader's initial state of knowledge** rather than
by audience.

- **`CORPUS.md` is the finding aid**, and **the only document that carries that
  name.** The reader starts from a **term or a need** and wants to know where in
  the corpus to go, or whether to go at all.
- **`README.md` is orientation.** The reader starts from a **directory** and does
  not know what is in it. Direction: location to contents.
- **`AGENTS.md` is an entry point.** Not a finding aid: it is an instruction
  saying where to go, valuable precisely because **following it requires no
  corpus context.**

### The two audiences want opposite things from a finding aid

**An agent's finding aid is a search.** It does not browse, and a term-to-location
map is largely redundant when the term is searchable. **What it cannot get by
searching is permission to skip**, its scarce resource being context rather than
search. So what it needs is: what must be read, what may be read on demand, and
what may be skipped.

**A human's finding aid is a map.** It cannot search the corpus in its head or
hold the file tree, and arrives not knowing what exists. **What it needs is
coverage**, a listing complete enough that anything present can be located from
it.

**These pull opposite ways, and one rule already picks a side.** *Enough to find
things, and no more; a finding aid, not an index* keeps `CORPUS.md` short, which
serves the agent and denies the human the index they wanted. **The rule is
correct and its audience should be stated**, because a large corpus will make
that denial felt.

**Audience is the wrong axis.** These are public files, any declaration of
audience is prose, and prose binds no reader. **Direction is a property of the
reader's need** and holds whoever the reader is.

**The test for whether the split is real**: if the two would say the same
things, it is duplication and a drift surface. Two directions of learning
produce different content, so the split earns itself.

## Standing does not apply to structural documents

**Established, 2026-09-01.** **Some filenames are exempt from marks. The list is
in `marks.md`, "Files that carry no marks", and is neither repeated nor counted
here**,
a count being a copy that goes stale the moment the list changes, as this one
did. **They act within the
structure of a corpus; they are not part of its content.**

**So an error in one is a structural defect rather than a false position.**
There is nothing to retract, and the damage is to the utility of the corpus as a
whole rather than to one claim.

**For `CORPUS.md` this holds in every corpus**, not only the top one. Its
assertions are structural by definition, so epistemic status is simply
irrelevant to them.

### The exemption is stated here, not in the exempt files

**Derived.** The same argument one level down. A line in `AGENTS.md`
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

## Concentrating self-reference

**Derived, 2026-09-01.** The top corpus necessarily contains self-reference, and
**concentrating it is a design goal**, with a single file as the extremal case.
Bootstrapping is hard to get right and is got right only by taking care, so
confining where care is required is worth something.

**It is weighed against legibility rather than pursued alone.** A file carrying
all of it may become too long to read, and an unreadable bootstrap is not an
improvement on a scattered one.
