# Correctness: well-formed, valid, sound

**Definition, Established.** This file stipulates rather than asserts; evaluate
it for fitness rather than for truth.

Three ways a thing can be right, doing work the others do not. **All three are
borrowed**, and the borrowings are given below the informal definitions and
above the formal ones. **Each is fully defined in "The formal definitions" at
the foot of this file**, and the informal statements here are sufficient for
ordinary use.

**Each applies at more than one level**, and the levels are given together
rather than in separate files. **A term used loosely at one level is then used
loosely at the other in plain view**, and a local declaration about a word
covers both definitions at once instead of being made twice.

## Well-formed

**Something is well-formed when it has the shape the rules require**, and
whether it does can be told from the thing alone, without consulting anything
else.

- **A claim** is well-formed when its sentence has the required shape and it
  carries the marks a claim must carry.
- **A corpus** is well-formed when its directory has the required contents.

## Valid

**Something is valid when it is well-formed and what it depends on is really
there.** Telling requires going and looking, so a thing can be well-formed and
not valid, **and the two failures have different causes and different repairs.**

- **A claim** is valid when the things it names exist and are as it says.
- **A corpus** is valid when it carries a sound reading of itself from the top
  corpus.

## Sound

**A reading is sound when whatever the source proves is true of the target.**

**This one applies at a single level**, being a property of a map between bodies
rather than of either body. It is why soundness is the only one of the three
needing two things present to state at all.

## Where they are borrowed from

**Well-formed** and **valid** come from Hilbert and Ackermann, *Grundzüge der
Theoretischen Logik*, 1928, where a well-formed formula is a string matching the
formation rules and a valid formula is one true under every interpretation.
**The sense of *valid* here is narrower** than the borrowed one.

**Sound** comes from Kurt Gödel's doctoral dissertation of 1929, published 1930,
where soundness is the property that what a system proves is true.

## The formal definitions

**Established.** **Each definition below is stated in a bootstrap file,
`[self logic/bootstrap.md *]` or `[self structure/bootstrap.md *]`, and is not
restated here.** What follows cites
one and expands it, saying what the bare definition leaves open to more than one
reading. **No expansion changes the sense of what it expands**, and an expansion
that did would be a defect rather than a refinement.

> **Specialized.** This section assumes proof theory and model theory. Nothing
> above requires either, and the informal statements are sufficient for ordinary
> use.

**An interpretation**, `[self logic/bootstrap.md "An interpretation"]`.

**An interpretation is structural or content, taking its kind from the theory
that is its source.** The discriminator is the corpus's own layout: a source in
`{structure/}` or a source in `{content/}`. **The subject matter of a structural
theory is another corpus; the subject matter of a content theory is whatever
that content is about**, for example, a body of code.

**So the restriction on reading onto a corpus is a consequence, not a
stipulation.** Only a corpus with a non-empty structural theory can do it, and
almost none has one.

**A sound interpretation**,
`[self logic/bootstrap.md "A sound interpretation"]`. **Its two conditions
together give the model-theoretic one**, that whatever the source proves is true
in the target under the map.

**A well-formed claim**, `[self logic/bootstrap.md "A well-formed claim"]`.
**Decidable from the claim and the mark definitions alone.**

**A valid claim.** A well-formed claim whose named terms are defined and whose
cited locations resolve. Requires the things it names to be present.
**Stated here rather than cited**, nothing in the bootstrap using it.

**A well-formed corpus**,
`[self structure/bootstrap.md "A well-formed corpus"]`. **Decidable from the
directory alone**, with no other corpus present and nothing opened.

**A valid corpus**, `[self structure/bootstrap.md "A valid corpus"]`. **Requires
both bodies**, so no scan decides it.

## References

The borrowings above are
`[ref-1928-Hilbert.Ackermann-GrundzugeTheoretischenLogik *]` and
`[ref-1929-Godel-UberVollstandigkeitLogikkalkuls *]`.
