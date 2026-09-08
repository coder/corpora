# How the bootstrap works

**Derived.** Commentary on the two bootstrap files,
`[self logic/bootstrap.md *]` and `[self structure/bootstrap.md *]`, neither of
which carries commentary of its own.

## Why the entries are gathered rather than left where they belong

**A corpus's terms rest on one another, and an entry resting on one defined
three files away cannot be checked by reading.** The dependencies are visible
only when the entries are adjacent and ordered.

**Gathering them removes forward references rather than resolving them.** A
forward reference arises when a passage uses a term the reader meets later; in a
file laid out in dependency order there is no later to meet it in.

**A bootstrap removes the forward references that lie along it and no others.**
A document deferring its content to another document is a dependency among
documents rather than among the entries, and gathering the entries does not
reach it.

**This file carries the explanations so that the other need not.** The
separation is the point: a reader checking the order should not have to sort
argument from content while doing it.

## The order is a partial one, laid out as a line

**The two files present one walk of a partial order.**
Completeness and structure preservation are independent of each other, as are a
mark and a well-formed corpus, and a source and a target. **Nothing requires the
sequence they appear in**, and a different walk of the same order would be
equally correct.

**So file order is a presentation and the `Uses` lines are the content.** They
name the entries they depend on rather than numbering them, **because a number
records a position and a position is not what an entry depends on.** Numbering
would also go stale on any insertion, where a name goes stale only when the
thing is renamed, which is a change worth an edit anyway.

**Calling it a line invites the reader to expect a unique order where there is
none**, which is the reading the `Uses` lines prevent. See
`[self structure/language-extension.md "Both extend the language, and both order the same way"]`.

## A forward reference is not a cycle

**A cycle is found by looking at what each entry uses; a forward reference by
looking at the page.** Reading straight through will not tell them apart, which
is why the entries are laid out by dependency rather than by what reads best.

**No reading order dissolves a cycle.** If two entries each used the other,
neither could be stated against anything prior, and at least one would have to
be rewritten. **Where two notions genuinely require each other the response is
to introduce them in one step**, which is a cycle not had rather than a cycle
resolved. Both points are argued at
`[self structure/language-extension.md "A cycle is ill-formedness, not a difficulty about order"]`.

## The suspicion the arrangement is meant to answer

**A fresh reader suspects a cycle**, because a corpus is spoken of as what the
top corpus reads on while reading on is defined as determining that something is
a corpus.

**That appearance comes from taking a consequence for a definition.** *A corpus
is what the top corpus reads on* is a consequence of a well-formed corpus and
reading on and is not either of them. **Written as a definition it would close
the loop**, and neither bootstrap file writes it that way.

**The top corpus reading onto itself is self-application, not circularity.** It
is a fixed-point condition on a relation already defined at reading on, which is
what bootstrapping means here.

## What is in the file, and what is not

**Marks are in the chain and not merely a prerequisite for reading.** A mark is
there because a well-formed claim uses it: a claim is well-formed partly by the
marks it carries, and a theory is made of claims. **Scattering hides a
dependency of this kind**, a mark looking like something a reader needs early
rather than something a definition rests on.

**A term used inside another term's definition has to be named separately**, or
no `Uses` line can name it. Completeness and structure preservation are entries
for that reason rather than because either is of interest alone.

**A valid claim is not here.** It is defined at
`[self structure/correctness.md "The formal definitions"]` and nothing in the
chain uses it, the claim level and the corpus level being parallel rather than
sequential. **An entry no other entry uses does not belong in a bootstrap**,
however true it is.

## Why the logical bootstrap cites nothing

**An outgoing citation puts part of the chain somewhere else**, which is the
condition the gathering exists to remove. **`[self logic/bootstrap.md *]`
therefore cites nothing at all**, and pays for that in duplication.

**The structural bootstrap cites the logical one and nothing else.** That is not
the condition the rule guards against. **The two stand in a strict order**,
logic before structure and never the reverse, so no citation between them can
close a loop. What the rule forbids is a citation that could be part of one.

**Nothing prevents other files citing into either**, and the entries they hold
are cited from their topical homes rather than repeated there.
