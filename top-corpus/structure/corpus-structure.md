# Corpus structure in practice

**How a corpus is arranged, and why.** This builds on
`[self structure/corpus-relationships.md *]`, which says how corpora stand to
one another; this says how one is put together so that it can be used.

**None of it is required to read a corpus.** It is required to build or maintain
one, which is why it is not in the bootstrap.

## What the top corpus admits

**Established.** **Necessity against contingency.** Every corpus is *perforce*
subject matter for what the top corpus defines: well-formedness, validity,
soundness, the marks. **Those are necessary.** A concept that is merely useful,
however widely, is **contingent** and does not belong there.

**The pressure runs inward.** A widely useful concept will always have some
argument for being defined at the base, and **admitting it makes the base larger
for every corpus that must read it.** `../../standard-concept/` exists so that
such concepts have a home that is not the top corpus.

**Stated because it will never be easier to apply than now.**

## Where things go

**Established.** **A corpus's theories live in `{structure/}` and
`{content/}`**, and **definitions and claims sit together within each**, being
one theory rather than two kinds of thing. What separates the two directories is
what the claims are *about*, not whether they are definitions.

**And unless it is a short instruction a reader needs at bootstrap.** The rule
serves findability, so **bootstrap need overrides genre for something brief**. A
one-line consequence that an agent must have in order to apply a definition
stays with the definition rather than being correct and unreachable.

## Should have, and the cost of absence

**Established.** **A *should have* states a cost, or it is a preference wearing
a modality.** A reader given a should with no cost has two options, comply
blindly or ignore it, and both are wrong.

**Stating the cost also sorts the modality.** If the cost is nil the rule is not
a should; if the cost cannot be paid it is a must. **The rule decides itself
once the cost is written**, which is why the cost is required and not merely
encouraged.

## Navigation

**Established.** **A corpus's navigational documents get a reader somewhere.**
They do not claim anything about the subject matter, which is why **none of them
carries a mark**: a document that points has nothing to be more or less
believed.

**Three positions**, distinguished by where the reader is coming from and going
to.

| position   | document                               | modality               |
|------------|----------------------------------------|------------------------|
| **entry**  | `{AGENTS.md}`                          | should have            |
| **within** | `{CORPUS.md}` contents, `{README.md}`  | must have; should have |
| **exit**   | `{interpretation/}`, `{references.md}` | must have; may have    |

### Entry

**`{AGENTS.md}` is where a reader arrives from outside any corpus.** It is an
instruction saying where to go, **and following it requires no corpus context**,
which is what makes it an entry rather than a finding aid.

**Should have. The cost of absence**: an agent arriving from outside has no way
in, **and cannot recover one**, because recovering it would mean already knowing
the convention the file exists to convey. **The cost falls on every arrival and
is not payable by effort.**

**For a corpus reachable by reference from outside, that cost is high enough
that the modality is arguably a must.** Not settled.

### Within

**Two documents, distinguished by the reader's initial state of knowledge**
rather than by audience.

- **`{CORPUS.md}` is the finding aid**, and **the only document that carries
  that name.** The reader starts from a **term or a need** and wants to know
  where in the corpus to go, or whether to go at all.
- **`{README.md}` is orientation.** The reader starts from a **directory** and
  does not know what is in it. Direction: location to contents.

**Audience is the wrong axis.** These are public files, any declaration of
audience is prose, and prose binds no reader. **Direction is a property of the
reader's need** and holds whoever the reader is.

**`{README.md}` should have. The cost of absence**: a human arriving at the
directory infers its contents from a file listing. **Recoverable, slowly**, and
the cost falls on one reader once rather than on every arrival.

#### The two audiences want opposite things from a finding aid

**An agent's finding aid is a search.** It does not browse, and a
term-to-location map is largely redundant when the term is searchable. **What it
cannot get by searching is permission to skip**, its scarce resource being
context rather than search.

**A human's finding aid is a map.** It cannot search the corpus in its head or
hold the file tree, and arrives not knowing what exists. **What it needs is
coverage**, a listing complete enough that anything present can be located from
it.

**These pull opposite ways, and one rule already picks a side.** *Enough to find
things, and no more; a finding aid, not an index* keeps `{CORPUS.md}` short,
which serves the agent and denies the human the index they wanted. **The rule is
correct and its audience should be stated**, because a large corpus will make
that denial felt.

### Exit

**An exit points out of the corpus.**

**`{interpretation/}` points at another body**, a reading being a connection
between this corpus and something outside it.

**The exception sits here because it must**: **a self-interpretation is not an
exit.** It reads the corpus onto itself and leaves nothing. **Only a corpus that
defines corpus-hood has one**, so the exception is confined to the bootstrapping
cases.

| corpus                         | its interpretations
| exits |
|--------------------------------|----------------------------------------------------|-------|
| the top corpus                 | a self-interpretation
| none  | | another corpus-defining corpus | a self-interpretation, and its
reading as a corpus | one   | | an ordinary corpus             | its reading as
a corpus                            | one   |

**The middle row is the case that shows both**, and none exists yet.

**`{references.md}` points at external works and at other corpora.** Every
citation leaving the corpus passes through it, so **what a corpus depends on can
be read off one file.** See
`[self structure/citation.md "Citing another corpus"]`.

### `{CORPUS.md}` does something that is not navigation

**Its presence is constitutive.** A directory is a corpus because that file is
there, and no amount of navigating makes a directory into anything.

**So it does double duty**: **its presence is structural and its contents are
navigational.** That is an exception rather than a pattern, it is acknowledged
rather than tidied away, and **no other document has both jobs.**

## Standing does not apply to navigational documents

**Established, 2026-09-01.** **Four filenames carry no marks at all, wherever
they occur**: `{AGENTS.md}`, `{README.md}`, `{CORPUS.md}` and `{references.md}`.

**They are the corpus's navigational documents, and a navigational document
points rather than claims.** Nothing in them is a claim, so there is nothing for
a mark to qualify, **and the absence is not a silence to be interpreted.** The
positions they occupy are set out under "Navigation" above.

**Every other file carries marks**, including files that define rather than
assert. **This is the whole of the exemption.**

**What follows from it, and is not stated there: an error in one is a structural
defect rather than a false position.** There is nothing to retract, and the
damage is to the utility of the corpus as a whole rather than to one claim.

### The exemption is stated here, not in the exempt files

**Derived.** The same argument one level down. A line in `{AGENTS.md}`
saying *standing does not apply to this file* would itself require the reader to
know what standing is, **which is the defect it was written to avoid.** A
smaller claim, falling to the same objection.

**What only a corpus-literate reader needs belongs in the corpus. What a cold
reader needs belongs in the file.** `{AGENTS.md}` is reachable by reference from
outside any corpus, so an agent arriving there has no corpus context by
construction, and the file must not require any.

**The rule generalises past standing: define, do not depend.** `{AGENTS.md}` may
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
