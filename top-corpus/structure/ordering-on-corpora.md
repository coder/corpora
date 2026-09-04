# Ordering on corpora

> **Specialized.** This file declares itself a site for the contained vocabulary
> listed in
> `[self structure/corpus-relationships.md "Where the name is borrowed from"]`,
> and uses it throughout. **A reader who has not met order theory can skip the
> whole file**; nothing outside it depends on what is here.

**Work in progress.** Claims are stated; the arguments are sketched.

## Reading on gives no ordering worth having

**Established.** This corrects an earlier claim in this file.

**Reading on is not reflexive**, because the source must possess definitions of
corpus-hood and an ordinary corpus has none. An earlier version proved
reflexivity from the identity map being complete and structure-preserving, which
establishes that *some* interpretation exists, not that a **corpus-hood**
interpretation does. **That was an equivocation between two senses of the same
phrase.**

**Transitivity is near-vacuous for the same reason.** A chain needs two sources,
and while only the top corpus defines corpus-hood there is only one. A subcorpus
definition would create another, and the question becomes live then.

**So reading on is not a preorder on corpora**, and the ordering wanted has to
be defined rather than read off this relation.

## The ordering to be defined

**Open.** Proposed in
`[self structure/corpus-relationships.md "An ordering to be defined rather than borrowed"]`:
`A ≤ B` when the structure of A is a supertype of the structure of B and the
content of A is a consequence of the content of B.

**Reflexive and transitive**, since supertyping and consequence are both, so a
preorder, and a partial order on equivalence classes.

**What still needs showing.** Whether meets and joins exist, which decides
whether it is a lattice. A least upper bound would join two structures into an
intersection type and two contents into a union, and **the union may be
inconsistent**, so existence is not free.

## Why the two halves are ordered differently

**Derived.** Structure is a type system and content is a theory. **Type checking
is decidable; logical consequence is not.**

**That predicts a measurement made before it.** Structural checks were found to
be cheap and decidable by a program, and content checks to need a reader working
in context. The division explains the observation rather than being fitted to
it.

## Change, and what governs retraction

**Open.** The connection is recorded rather than developed.

The edges between corpora are the **addition and deletion of statements and
definitions**, which are the operations of belief revision: expansion,
contraction, revision. **Alchourrón, Gärdenfors and Makinson, 1985**, whose
subject is the ordinary one here, texts changed over time toward a goal.

**These operate on content**, not on structure. Structure is governed by the
type system, and **nothing implies across the boundary**, so a contradiction in
one does not reach the other.

**Contraction is underdetermined**, so a selection function is needed to choose
among the ways of restoring consistency, and the standard one is epistemic
entrenchment: what would be given up last. **Standing is that ordering**, per
`[self structure/marks.md *]`.

**One selector among several.** Entrenchment is a partial order, so the pairs it
leaves incomparable are where a second selector is required. That is structural
rather than a caution.

## References

The AGM citation above is `[ref-1985-Alchourron.etal-LogicTheoryChange *]`,
whose entry is in `[self references.md *]`.
