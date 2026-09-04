# Scope and local terminology

**Draft, 2026-08-31.** What a scope is in a corpus file, and the two different
things a scope is used for. They were previously written as one and are not.

## Scopes

**Open.** A list that is probably incomplete.

A declaration applies within a scope, and the scopes available are roughly:

- **the file**, which is the default;
- **a section**, meaning a heading and everything under it until the next
  heading at the same level or above;
- **a paragraph**.

**The default is the file the declaration appears in.** A narrower scope must be
stated. **A wider one is not available**, because a declaration reaching past
its own file is no longer local, and something reaching every file is ordinary
terminology and belongs in the terminology section.

## The first use: a local sense, so the ordinary one survives outside

**Established.** A word is given a meaning this passage needs, and **its
ordinary meaning is preserved everywhere else.** The declaration exists to
protect the outside from the inside.

**Example.** `opposite` already names the reversed end of a citation, defined in
`[self structure/citation.md "The opposite of a citation"]`, and borrowed there
from the category-theoretic sense of reversing an arrow. It is also the natural
word for the reversed member of a pair of relationships between corpora. Those
are unrelated uses, neither is wrong, and **neither should be renamed to avoid
the other.** The definition needing the second declares it local, and the
collision does not occur.

**Why this beats the alternatives.** Renaming spends a good word to protect a
distant use, and good words are the scarce thing. Qualifying at every use is
verbose at every site rather than once at the one that needs it. Relying on
context is what produces the collision, since the reader carrying the other
meaning is exactly the reader who will not notice.

## The second use: containment, so the vocabulary does not escape

**Established.** A different purpose from the first. Here the concern is not
that a word means something else outside. It is that **the vocabulary should not
appear outside at all.**

**The example is `lattice` and the mathematical terminology around it.** A
formal definition may need those words. **A reader who has never met that
vocabulary should never encounter it**, and a passage that lets it leak imposes
a prerequisite on everyone downstream.

**The membership of that set is not restated here.** It is kept in one place,
`[self structure/corpus-relationships.md "Where the name is borrowed from"]`,
because three copies of a list drift and a tool is specified over exactly this
set.

### Two strengths, and both are wanted

**Definition, Established.**

**Contained.** The term may appear in **any section that declares itself
specialized and cites the authoritative list.** The purpose is served, because a
reader who skips declared sections meets the vocabulary nowhere. **The scope is
a kind of site, not a particular one.**

**Purely local.** The term may appear **only in the section that declares it**,
and no specialized declaration elsewhere admits it.

**Purely local is for a term coined for one definition.** A coinage that stays
in one place costs nothing; **a coinage that spreads incurs a definition debt**
and becomes vocabulary whether or not anyone decided it should. Confining it is
how that is prevented rather than noticed later.

**The check differs with the strength.** A contained term escapes when it
appears outside every declared section; **a purely local term escapes the moment
it appears anywhere but its own**, which is a narrower question and a cheaper
one.

**So a contained term is not redefined outside its scope, it is absent from
outside its scope.** Where the idea is still needed there, a plain word carries
it and cites the confined definition. `top corpus` in ordinary use is exactly
that: a borrowed name, with the borrowing explained where it is defined and
nowhere else.

## How the two differ

**Derived.** The first says *this word means something else here*. The second
says *this word belongs only here*.

**They can apply to one term at once.** `top` is contained, and within the
section that contains it, its two technical senses need a further local
distinction. Nothing forbids that, and it is a sign the passage is doing
something a reader would not expect to meet elsewhere.

## Form

**Open.** A declaration should be visible where the term is defined and should
say what it does not reach:

> Within this definition, *opposite* means the reversed member of the pair
> below. It is unrelated to the opposite of a citation.

**Whether this wants a syntactic mark** rather than prose is not settled. Prose
is not a boundary anything can enforce, and a local declaration is exactly the
kind of thing a tool could check for and a reader could miss.

## What counts as an escape, and what does not

**Derived.** A contained term is forbidden **outside its scope in use**, where
the word contributes its meaning to the sentence. Two appearances are not uses
and are permitted anywhere:

- **A mention**, where the word is talked about rather than deployed. **The mark
  is already in use in these files: backticks.** A contained term inside them is
  being named; the same term bare is being used. **The rule cannot exhibit its
  own counter-example**, since writing a bare use to illustrate one commits it.
- **A prerequisite notice**, whose job is to warn a reader what a passage
  assumes. **A warning that cannot name what it warns of is useless.**

**Both marks are syntactic**, so for a term of distinctive form the check stays
mechanical: **a contained term appearing outside every declared section, or a
purely local term appearing outside its own**, not backticked and not inside a
declared notice, is an escape.

## A contained term must not appear in a heading

**Established, 2026-08-31, and it removes most of the problem rather than
excusing it.** Headings are a citation surface, so **a contained term in a
heading is carried into every document that cites the section.** Containment
defeats itself the moment anything points at it.

**Found by measurement.** Six of fourteen appearances outside scope existed only
because the term sat in the cited heading. Renaming removed all six, where a
citation exception would have preserved them and called them permitted.

**Prefer removing the cause to widening the exception.**

## Checking containment

**Derived.** Whether a declaration was respected is a different question from
what a declaration looks like, which is why this is not part of "Form".

**Containment is the more checkable of the two.** A tool can ask whether a
contained term appears outside its scope. Whether a local sense was respected is
a question about meaning and is not decidable that way.

**This qualifies the claim just made.** A first attempt at that
check, 2026-08-31, returned mostly false positives. **`meet`, `join`, `order`,
`top` and `bottom` are ordinary English words**, so a search for them finds
prose with nothing to do with the contained sense, and a search cannot tell a
**use** from a **mention** in the rule that does the containing.

**What is needed is to decide which sense a word carries**, ordinary or
mathematical, **and that depends on the context it sits in rather than on its
form.** A search has no access to context, so a search cannot make the
determination.

**But such terms are not thereby unenforceable. They are more expensive to
check.** Eric, 2026-08-31. **Expense sets frequency, not possibility**: a cheap
check runs every time, an expensive one runs occasionally, or when something is
noticed.

### Two classes of check, differing in cost

**Distinctive form.** `lattice`, and `extension` in its technical sense. A
search decides it, so the check is cheap and can run on every change.

**An ordinary word carrying a technical sense.** `meet`, `join`, `top`,
`bottom`. Only a reader working in context decides it, so the check is expensive
and runs occasionally, or on suspicion.

**`preorder` belongs to the first class** and was omitted when these were
written: distinctive in form, so a search decides it.

**Both are checks and both belong in `../tools/`.** They differ in what performs
them and how often they run, not in what they are for. **Where an instrument
lives follows from what it does rather than from what runs it**, and dividing
them by mechanism would be confusing mechanism for purpose.

**Demonstrated rather than supposed.** A review of these drafts on 2026-08-31
made exactly this determination in context, separating uses of a contained term
from mentions of it inside the rule that contains it, which is the distinction a
search cannot draw.
