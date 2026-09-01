# Ordering on corpora

> **Specialized.** This file uses order-theoretic vocabulary throughout. The
> authoritative list of confined terms, and the scope question this file raises
> about it, are in `../../drafts/corpus-relationships.md`, "Where the name is
> borrowed from".

**Work in progress.** Claims are stated; the arguments are sketched.

## Reflexivity

**Claim.** Every corpus reads on itself.

**Sketch.** *Reads onto* asserts that a sound interpretation exists from source
to target. The identity map from a corpus's terms onto themselves is complete,
every requisite being its own image, and preserves structure trivially. So the
interpretation exists.

**Consequence.** The top corpus reading on itself is the ordinary case rather
than a peculiarity of being the top corpus. It carries a `CORPUS.md` for the
same reason every corpus does.

## Transitivity

**Claim.** If A reads onto B and B reads onto C, then A reads onto C.

**Sketch.** Composition. **What needs showing is that composition preserves both
conditions**: that a composite of complete maps is complete, and that a
composite of structure-preserving maps preserves structure. Neither is checked
here, and completeness under composition is the one I would expect to need care,
since an image in B need not be a requisite of B.

## Together: a preorder

**Claim.** Reading on is reflexive and transitive, so it is a preorder on
corpora.

**Not an order.** Antisymmetry is not claimed: two distinct corpora may read
onto each other. Whether that happens, and what it would mean, is open.

## Change, and what governs retraction

**Open, and the connection is recorded rather than developed.**

The edges between corpora are the **addition and deletion of statements and
definitions**, and those are the operations of belief revision: expansion,
contraction, and revision. **Alchourrón, Gärdenfors and Makinson, 1985**, whose
subject is the ordinary one here, texts changed over time toward a goal.

**Contraction is underdetermined**, so a selection function is needed to choose
among the ways of restoring consistency, and the standard one is epistemic
entrenchment: what would be given up last. **Standing is that ordering**, per
`../standing.md`, which records it as a consequence held pending a home.

**One selector among several.** Entrenchment is a partial order, so the pairs it
leaves incomparable are where a second selector is required. That is structural
rather than a caution.

## Further ordering questions, not developed here

Two orders on corpora, by extension and by constraint, which reverse each other;
whether meet and join exist; whether the region of inconsistent corpora has a
greatest element. All are in `../../drafts/corpus-relationships.md`.

## Work in progress

**Citations here are drafted, not bibliographic**, on the same footing as those
in `../correctness.md`, and belong in the references section planned there.
