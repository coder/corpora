# Relationships between corpora

**Draft, 2026-08-31.** Two relationships, the vocabulary for their two ends, and
what is and is not settled about the structure they generate.

> **This file uses specialized vocabulary.** The section "Where the name is
> borrowed from" assumes order theory. **Nothing outside that section requires
> it**, and the terms needed in ordinary use are defined here without it.
>
> **It should be split into a formal section and an informal one**, so the
> division is structural rather than a reader's judgement. Not done.

## The two relationships

**Established.**

**Reading on**, the defining-satisfying relationship. One corpus reads on
another to determine that it *is* a corpus. The reading is an interpretation,
sound when it is complete and preserves structure.

**Refinement.** One corpus applies more narrowly than another by **adding
constraints**. Everything satisfying the refinement satisfies what it refines.

**Derived.** Both generate dependency arrows, both support intersecting ranges,
and the two commingle. So the structure is not a tree: a corpus may read on more
than one, refine more than one, and do both.

## The two ends, which is the vocabulary actually needed

**Established, and it needs none of the formal apparatus below.**

**`source` and `target` name the ends of the arrow. The source is read from; the
target is read upon.**

**Two prepositions carry the direction, and only two.** **`from` names the
source; `onto` names the target.** Both are direction-words and they are
parallel.

**Never *of*.** In English "an interpretation of" reads as authorship, as in *an
interpretation of mine*, or as subject matter, as in *an interpretation of
events*. Neither is meant.

**Never *by*.** The actor it reaches for is the analyst who posits the
interpretation, and **interpretations are not canonical**, so *by* implies
either a uniqueness that does not hold or a choice that is not the analyst's to
make.

**The verb form suppresses the interpretation; the noun form exposes it.**
**"A reads onto B"** asserts that *there exists* an interpretation from A onto
B. The existential quantifier hides the details and leaves only the direction,
which is why this is the ordinary form. **"an interpretation from A onto B"**
names the interpretation itself, and is wanted only where the interpretation is
the subject, unavoidably when defining one. In plain language the source is **above** and the target is **below**: a
corpus above constrains, a corpus below is constrained.

**The top corpus is the one nothing is above.** It reads on every corpus,
including itself, and nothing reads on it.

**`working corpus` is not a structural term and should not be used as one.** It
names **the site where the focus of the work currently is**, which is a fact
about attention rather than about structure. Two consequences follow. **A
working corpus cannot be a final one**, since the phrase says work is under way
there. And **with no single focus the term becomes ambiguous**, because nothing
determines which corpus it picks out.

**So it is the wrong word for installation**, which is about the structural
relationship between source and target and says nothing about where anyone's
attention is.

**For installing into a new corpus the structure collapses to one case.** The
top corpus is the source, the corpus being installed into is the target, and no
further vocabulary is needed.

## Where the name is borrowed from

> **Contained vocabulary. This is the authoritative list; other files cite it
> rather than repeating it.**
>
> `lattice`, `bottom`, `meet`, `join` and `extension` are used below in their
> mathematical senses and **do not leave this section.**
>
> **`order` was on this list and has been removed.** It is ordinary English, so
> containing it is unenforceable and produces false positives, and it is needed
> in the name of a file about ordering. **`meet` and `join` are the same class**
> and are retained only because nothing has needed them yet.
>
> `constraint` is contained **only in its ordering sense**, *ordered by
> constraint*. The ordinary verb *constrains* is the working vocabulary of this
> corpus and is free.
>
> **`top` is the one term that leaves**, and only as `top corpus`: an
> arbitrarily designated name, declared as borrowed from the technical sense
> defined here. **`bottom` has no such counterpart and does not leave at all.**
>
> A reader who has never met a lattice should not meet one, and nothing outside
> this section requires it. See `local-terminology.md`, "The second use:
> containment, so the vocabulary does not escape".

**Established, 2026-08-31.** **`top corpus` is a borrowed name.** Formally it
names the **top of the sublattice of consistent corpora, ordered by extension**:
every corpus satisfies it, so its extension is the largest among corpora that
are corpora at all. **The empty corpus is the bottom**, placing no restrictions
and so satisfied by everything.

**The ordering has two sides and they reverse each other.** Order by
**extension**, how much satisfies a corpus, and the top corpus is greatest.
Order by **constraint**, how much a corpus demands, and it is least, since every
refinement demands more. **These are the two halves of an antitone Galois
connection**, so the reversal is the structure rather than a defect in it.

**Within this section, therefore, name the side.** *Top by extension* and *top
by constraint* are different elements. **That obligation does not leave the
section**, which is what keeps `top corpus` usable as a plain name everywhere
else.

**Open**, and flagged rather than resolved:

- **Whether the region of inconsistent corpora has a top at all.**
- **What the meet and join are.** A least upper bound is presumably the union of
  constraints, which may be inconsistent, so whether this is a lattice or only a
  partial order is not established.
- **Whether reading on and refinement induce the same order.** They are treated
  here as one and may not be.
- **Whether the top corpus is unique.** Nothing here requires it.

## The combined arrow

**Open, and this is my reading rather than a settled one.**

> **Contained vocabulary.** *Combined arrow* names the single arrow of which the
> two relationships are the two directions. **The term is not needed outside
> this section and should not leave it.**

Taking that arrow as **constrains**, running from source to target, **reading on
is the arrow directly**: the top corpus constrains what reads on it.

**Refinement then appears reversed**, because it is conventionally stated from
the other end. *B refines A* names the same edge as *A constrains B*, said by
the lower party.

*Within this definition*, **opposite** means the reversed member of that pair.
**It is unrelated to the opposite of a citation**, which names a cited end. See
`local-terminology.md` for why the declaration is made here rather than by
renaming either use.

## Names still unsatisfactory

| Term              | Trouble with it                                            |
|-------------------|------------------------------------------------------------|
| `defining corpus` | All corpora contain definitions, so it does not separate.  |
| `working corpus`  | Names where attention is, not a structural position.       |

**`top corpus` replaces both** where a structural position is meant. It is
unambiguous to a reader who has never met the formal vocabulary, which is most
readers, and that vocabulary is confined to the section above.

**`reads on`, `refinement`, `above`, `below`, `source` and `target` are in good
shape** and are used here without qualification.
