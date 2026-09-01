# Correctness: well-formed, valid, sound

Three ways a thing can be right, doing work the others do not. **All three are
borrowed**, and the borrowings are given below the informal definitions and above
the formal ones. **Each is fully defined in "The formal definitions" at the foot
of this file**, and the informal statements here are sufficient for ordinary use.

## Well-formed

**A claim is well-formed when it has the shape the rules require.** Whether it
does can be told from the claim alone, without consulting anything else.

## Valid

**A claim is valid when it is well-formed and the things it names are really
there.** Telling requires going and looking, so a claim can be well-formed and
not valid, and the two failures have different causes and different repairs.

## Sound

**A reading is sound when whatever the source proves is true of the target.** Not
a property of a claim but of a map between bodies, which is why it is the one of
the three that needs two bodies to state.

## Where they are borrowed from

**Well-formed** and **valid** come from Hilbert and Ackermann, *Grundzüge der
Theoretischen Logik*, 1928, where a well-formed formula is a string matching the
formation rules and a valid formula is one true under every interpretation. **The
sense of *valid* here is narrower** than the borrowed one.

**Sound** comes from Kurt Gödel's doctoral dissertation of 1929, published 1930,
where soundness is the property that what a system proves is true.

## The formal definitions

> **Specialized.** This section assumes proof theory and model theory. Nothing
> above requires either, and the informal statements are sufficient for ordinary
> use.

**A sound interpretation.** A map from the abstract terms of a source onto
concrete aspects of a target, satisfying two conditions. **Completeness**: every
requisite of a source definition has an image. **Structure preservation**: the
relationships among the abstract terms hold among their images. Together these
give the model-theoretic condition, that whatever the source proves is true in
the target under the map.

**A well-formed corpus.** A directory with a `CORPUS.md` at its root, a `claims/`
directory, and an `interpretations/` directory. Decidable from the directory
alone.

**A valid corpus.** A well-formed corpus carrying a sound interpretation from the
top corpus onto itself. Requires both bodies, so no scan decides it.

## Work in progress

**The citations above are drafted, not bibliographic.** A references section
belongs at the foot of this file, with proper entries for Hilbert and Ackermann
1928 and for Gödel 1929/1930, and the citations above should then point at it
rather than carrying their own details.
