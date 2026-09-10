# Formal citation

**Definition, Open, Work in progress.**

> **Copied, not yet written.** This is a copy of material developed in a
> different repository, brought here because **citation is necessary for
> interpretation and interpretation is never optional for a corpus.** Its home is
> here. **The work in progress is to replace this copy with a
> definition-by-reference**, once it is settled which body owns the general
> account and which owns the corpus-specific part. Copied 2026-09-02 from work
> held outside this repository.

## The term, and its short form

**The full term is "formal citation".** Formal in the sense of a formal grammar:
the thing conforms to a defined syntax. **"Citation" unadorned is a licensed
short form** where the context is clear, and **the bare word keeps its ordinary
sense**, any reference to a source. A formal citation is a species of that
genus.

**Defined against the reading it invites.** *Formal* also means *merely formal*,
form without substance. **That is close to the opposite of the meaning here**,
since the whole point is that a formal citation resolves and checks where a
prose reference cannot.

## The syntax is enforcement, not notation

**Every syntactic requirement is a policy goal made unavoidable.**

- Requiring a permanent identifier for the cited body enforces **name the
  materials permanently**, a path being a location and locations moving.
- Requiring an explicit whole-work locator enforces **an omission must be
  detectable**, since otherwise a whole-work citation and a damaged pinpoint are
  one string.
- Requiring a mechanism letter on a locator enforces **do not confuse mechanism
  for abstraction**, a bare number being a line, a byte, or a section.
- Delimiting carried text enforces **checkability**, a checker anchoring on the
  citation and taking the span beside it.

**This is the same principle as a mark needing a syntactic form rather than a
word in prose: prose is not a boundary anything can enforce.**

## Every citation has a formal form

**Established.** **Three places are all the places there are.** Anything a
document cites is inside this corpus, in another corpus, or outside every
corpus, and each has an identifier.

| what is cited            | identifier                          |
|--------------------------|-------------------------------------|
| something in this corpus | `self`, or `this` for the same file |
| another corpus           | a corpus key                        |
| an external work         | a work key                          |

**The three rows exhaust it**, and **that exhaustiveness is what licenses the
rule**: there is always a formal way to make a citation, so **an informal one is
a defect rather than a stylistic choice.** A prohibition without the coverage
would forbid saying things that have no formal way of being said.

**So an informal citation is a defect or a discovery, and which is not decidable
without looking.** Either a formal form was available and went unused, or **a
new kind of citable thing has appeared and the table above is incomplete.**

**A new kind will always appear informally first**, having no syntax to appear
in. **That makes informal citations the signal that the coverage has a gap**,
and it is the reason to notice them rather than merely to correct them.

### What the prohibition buys

**A citation becomes distinguishable from a mention.** A backticked filename in
prose is a name being talked about; a bracketed token points. **Nothing
distinguished them before**, so citations could not be counted, checked, or
found without a reader deciding one at a time which was which.

**They become checkable.** A formal citation either resolves or does not, and a
tool can say which. **An informal one can only be checked by reading**, so in
practice it is not checked.

**They survive a move.** `self` resolves against the corpus root, so a file
changing directory breaks none of its citations. **Four renames in this
repository have each cost a rewriting pass over relative paths**; none would
have touched a formal citation.

**And a corpus's dependencies can be read off one file**, since every citation
leaving the corpus names a key recorded in `[self references.md *]`.

### `[?]`, where a citation belongs and is not there yet

**A placeholder, and not a citation.** It occupies the position a citation will
occupy and resolves to nothing. **A checker reports placeholders as outstanding
rather than as failures**, so *every citation resolves* stays true of the
citations.

**Write `[? note]`**, where the note says why it is not a citation yet.

**Three reasons, calling for different responses.**

- **The reference has not been chased down.** That is a task, and the note
  should carry enough to finish it.
- **No syntax exists for citing this kind of thing.** That is a defect in the
  table above, and the note is the evidence for it. **These are the informal
  citations worth reading rather than correcting.**
- **The reader is not sure a citation belongs here at all.** During a pass over
  existing text, a case that could be a citation or a mention **is marked rather
  than decided.**

**The third is what makes a conversion pass safe.** Without it, every uncertain
case must be resolved by whoever is passing through, and **a judgement made
without enough context becomes a wrong conversion that looks settled.** With it,
uncertainty leaves a mark instead: the pass converts what is clear, and the rest
lands in one greppable set for someone who knows more.

**It converts an absence into a presence.** An intended citation left as prose
is invisible: nothing distinguishes *a citation is missing here* from *no
citation belongs here*. **A placeholder is greppable, countable, and can be
worked through**, and an old one says something about whether it is going to be
resolved.

## Every mention takes one of three forms

**Established.** **A name in backticks is one of three things, and its form says
which.**

| form                          | denotes                     | rigid |
|-------------------------------|-----------------------------|-------|
| `` `{structure/}` ``          | a position every corpus has | no    |
| `` `top-corpus/tools/` ``     | one thing in one corpus     | yes   |
| `` `[self <path> <where>]` `` | a passage in one corpus     | yes   |

**What separates the third from the other two is not what it denotes but what it
asks of the reader.** A citation carries an instruction it never states: *there
is more here, read it if you need more.* It offers to elaborate on the sentence
it sits in, and it places that sentence in a larger body of discourse.

**A designator asks nothing.** It names, and any purpose has to be supplied by
the prose around it. The reading list in `{CORPUS.md}` does exactly that, saying
in words what a citation would have left implicit: read this to get started.

**So a locator is not what separates them either.** A structural designator
could carry one, were a corpus ever required to have a particular section, and
it would still not be a citation.

**The three exhaust it on the same argument as the table above.** A name in a
corpus denotes either something the corpus's structure requires of every corpus,
or something particular. **There is no third thing available to denote**, so a
mention that is none of the three is a defect rather than a case the scheme
failed to anticipate.

**What this closes is the unmarked residue.** A backticked filename used to be
silent about which of these it was, so a deliberate mention and a citation
nobody had converted looked identical. **A reader could settle that and a tool
could not.**

### The name for what a citation carries

> **Specialized.** The unstated instruction is the citation's **illocutionary
> force**, in the sense of `[ref-1962-Austin-HowDoThingsWords *]`. **The plain
> statement above is sufficient**, and the term is used nowhere else in this
> corpus.

### The structural designator

**A structural designator names a position rather than a thing.** `{structure/}`
denotes the directory holding a corpus's structural theory, and **which
directory that is depends on which corpus.** The top corpus and
`standard-concept` each have one, and they are different directories.

**It is nonrigid, and that is the whole of the distinction.** The term is
borrowed from `[ref-1980-Kripke-NamingNecessity *]`, where a **rigid
designator** picks out the same object in every possible world. **A structural
designator does the opposite**: it picks out a different thing in each corpus,
as *the President* picks out a different person in each administration while
*Gödel* does not.

**The borrowing is confined to this definition.** *Rigid* and *nonrigid* are not
working vocabulary of this corpus and appear nowhere else in it.

**The test is whether the sentence survives a change of corpus.** *`{tools/}`
holds a corpus's checks* stays true of every corpus and takes braces. *The
reader is in `top-corpus/tools/`* names one directory in one repository and does
not.

**Braces go inside the code span**, `` `{CORPUS.md}` ``, never bare
`{CORPUS.md}`, and never braces placed after a code span rather than inside it.
**A code span is literal in every markdown processor**, so what is inside it
cannot be reinterpreted; **a brace immediately after a code span is an attribute
block in Pandoc**, which is exactly the position the alternative would occupy;
and the form parallels a citation, same outer shape with a different bracket, so
a reader learns one pattern and reads two.

### The rigid designator, and the rooting rule

**A rigid designator names one thing in one corpus** and is written as an
ordinary backticked path.

**It must be rooted.** **Rooting is what makes the designation rigid**, and
without it the form collapses back into the ambiguity the three-way split exists
to remove.

#### Rooted

**Definition, Established.** **A path is rooted when its first segment anchors
it to a known origin.** Two anchors exist.

- **`./` and `../`** anchor to the directory of the file the path is written in.
- **A first segment naming a top-level directory of the repository** anchors to
the repository root, as in `top-corpus/tools/`.

**A path whose first segment is neither is not rooted, however many segments it
has.** A bare filename names a file in some corpus without saying which, and a
leading directory name narrows the guess without anchoring it, since every
corpus may have a directory of that name.

**A path holding an angle-bracketed metavariable is a schema, not a
designator**, and the rule does not reach it. `<path>/top-corpus/CORPUS.md`
describes a shape to be filled in rather than naming a location, so there is
nothing for an anchor to attach to.

**The test is the first segment alone.** It can be applied without resolving the
path, consulting the filesystem, or knowing whether the target exists, **and
that is what makes it checkable**. A rule about designation that could be
applied only by looking would not be worth stating.

**A third anchor names the corpus root**, written `{<self>/}`. It is a
structural designator like any other: every corpus has a root, and which
directory that is depends on the corpus. **The angle brackets and the braces do
different jobs.** `<self>` is a schema, filled in by whichever corpus the text
sits in; the braces are what make the filled result a designator. So `<self>/`
alone is not rooted and `{<self>/}` is, and the clause above about metavariables
is untouched.

**Inside a citation the anchor is implicit.** A locator resolves against the
root of the corpus its identifier names, so a leading `/` there means the corpus
root and cannot mean the repository root. **That is why a citation survives its
file moving** and a rooted designator in prose need not.

#### What a locator may contain

**Definition, Established.** **A locator is a sequence of steps, and a step is
either a structural designator or a path.** Nothing else is admitted. **The
first step is rooted at the corpus root; each later step resolves beneath the
one before it**, so a leading `/` appears at most once and only on the first.

**`[corpus-standard-concept {content/} enumeration-and-predicate.md *]`** reads
as: that corpus, its content theory, the named file beneath it. **The first step
does not depend on how the cited corpus arranges itself**, which is the point of
allowing a designator there at all.

**This is what a corpus reference can do that a work reference cannot**, and the
reason the two are different types rather than one. **A corpus's structure is
mandated, so there are positions to address**; a work has no structure this
corpus requires, so a work reference has nothing to name but the work and a
place inside it.

**No vocabulary of exported names is defined**, and none is needed for anything
written so far. **A step is a designator or a path**, and if a case appears that
neither reaches, that is the evidence for defining more.

#### What the rule makes detectable

**Findings, 2026-09-04.** An unrooted, unbraced name is a defect by construction
rather than a case a reader must judge one at a time. Measured over both corpora
after they were brought into conformance: **98 structural designators, 34 rigid
designators rooted by prefix, 28 rooted from the repository root, 3 schemas, and
no unrooted name.**

**What that supports is exhaustiveness and little more.** All 163 mentions fell
into one of the three forms and none demanded a fourth, which is evidence the
partition covers what a corpus actually writes. **It is not evidence that the
boundaries fall in the right places**, and nothing here could be.

**The first attempt at this measurement was wrong**, and instructively so. It
counted any path holding a separator as rooted, so the corpus-relative entries
in the reading list of `{CORPUS.md}` all passed, when not one of them was
rooted. **The rule said paths must be rooted and never said what rooted meant**,
so an implementation could contradict the intent without contradicting the text.
**That is the argument for defining the term rather than illustrating it**, and
the definition above exists because leaving it out cost a false result that was
published before it was caught.

## Well-formed and valid, which are two different failures

**Not a well-formed citation.** The token fails the grammar. **Determinable from
the token alone**, with no materials present.

**Not a valid citation.** The token is well-formed and fails against the
materials: the cited body does not exist, the locator names a place past its
end, or carried text is not found where it says.

**Keeping them apart matters** because one word for a broken citation would
merge two failures with different causes, different fixes, and different people
responsible. See `[self structure/correctness.md *]`, where the same pair is
defined for claims and for corpora.

## The syntax

**A formal citation is a bracketed token: an identifier, a space, and a
locator.**

    [<identifier> <locator>]

**Every identifier is a key**, and there are three kinds. **A path never appears
as an identifier**; it appears only as a locator step.

- **`self`**, for something inside this corpus. **It resolves against the corpus
  root**, not against the citing file. **`this` is the same identifier with the
  citing file's path already filled in**, and is set out below.
- **A corpus key**, for another corpus. **What it names is recorded in
  `[self references.md *]`** and nowhere else, so a move costs one edit.
- **A work key**, for an external work. Likewise.

**The identifier is the discriminator.** It says which kind of thing is being
cited, and therefore how the locator after it is to be read.

**A locator is a sequence of steps**, each narrowing the last, and **how a step
is read depends on the identifier**.

**The steps available.**

- **`*`** names the whole of what the identifier names, and no place in it.
  **Required rather than omitted**, so that a whole-work citation and a damaged
  pinpoint are not the same string.
- **A path**, where the identifier names a corpus. It narrows from the corpus to
  a file in it, and **resolves against that corpus's root rather than against
  the citing file** — which is the opposite of a path *identifier*, and is why
  the two cannot be told apart by shape alone.
- **A heading**, in double quotes: `"The syntax"`. **This is what prose should
  use**, headings surviving edits that move every line.
- **A line locator**, `L12` or `L12-L40`. **For material that does not move**: a
  file taken as fixed, or a work whose text is settled.

**How the sequence resolves, by identifier.**

- **`self`** takes a path step first, then a within-file step:
  `[self logic/marks.md "Mark-Group: Epistemic standing"]`. **The path is
  from the corpus root**, so the same citation reads the same from any file.
- **A corpus key** takes the same shape, against that corpus's root:
  `[corpus-top-corpus logic/marks.md "Mark-Group: Epistemic standing"]`.
- **A work key** takes `*` or a within-work step.

**A step that the identifier's kind does not admit is a malformed citation**,
not a citation to be interpreted charitably.

### `this`, for a citation within one file

**Established.** **`this` is `self` with the citing file's own path already
filled in.** Written here, `[this "Keys"]` says what
`[self structure/citation.md "Keys"]` says, without naming the file.

**It is not a fourth place to cite.** The three rows above are about which body
holds the thing cited, and something in the same file is inside this corpus like
anything else. **`this` shortens the locator; it adds no destination.**

**What it buys is that a file can be renamed without editing its own
citations.** A `self` citation to the same file carries that file's path, so
moving the file breaks it, which is the cost `self` exists to remove everywhere
else.

## Line numbering

**Applies to any individual text file**, not only to material taken into
custody.

- **The first line is `L1`.**
- **A range is inclusive at both ends**, so `L12-L12` and `L12` name the same
  line.
- **A trailing newline at the end of a file does not create a final empty
  line.**
- **The count depends on the line ending convention**, so a body cited by line
  must declare one. Where it does not, line locators are not usable against it
  and a heading locator should be used instead.

## Citing an external work

**The format is biblatex**, named rather than left as "BibTeX", since BibTeX and
biblatex differ in fields and semantics and **a standard borrowed by an
ambiguous name is two standards.**

**The entry is the bibliographic record; the citation is a key plus a locator.**
biblatex carries no locator, page and section citation happening at the use
site, which is why the two are separate here.

### Keys

**A key names an external work, and its only hard requirement is that it be
unique within its corpus.** Entries live in one `{references.md}` at the corpus
root, so **that is the scope of uniqueness.**

**Collisions are ordinary, not exotic.** Two works collide when they share
authors, year, and opening title words, and **serial publications do that by
construction**: *Part I* and *Part II* differ only after the point where the key
format stops looking. **The format discards exactly the information that
separates them**, so this is designed in rather than unlucky.

**So disambiguation is routine and not a fallback.** The suffix will be used,
and the rule for it has to be one someone will actually follow.

**The shape is `ref-` followed by year, author, and the opening words of the
title**, in that order, so that a key is readable and roughly guessable:
`ref-1928-Hilbert.Ackermann-GrundzugeTheoretischenLogik`.

**`ref-` is required, and it is not about uniqueness.** It is what tells a
reader and a tool that the token is a key rather than a path, the two sharing
one slot in a citation. **It names the role rather than the tool**, so it
survives a change of format or of reference manager.

**Beyond that the shape is approximate.** A key written by hand is acceptable if
it follows the shape and does not collide. **Check the file's references section
for a duplicate and append `-2`, `-3` where there is one**, which for a
multi-part work means the part number is carried by the suffix rather than by
the title fragment.

#### Prefer the generator anyway

**Recommended and not required.** Better BibTeX in Zotero, with the active
citation key formula set to:

    'ref-' + year + "-" + authEtal2 + "-" + shorttitle(3,3) + postfix("-%(n)s")

**The reason is anticipated rather than present.** The scope of uniqueness may
widen: to a directory, to a directory tree, to the whole corpus. **Each widening
is a strictly stronger requirement**, and **generated keys satisfy all of them
already**, the generator being deterministic on the work and therefore
indifferent to where the key is used.

**A hand-written key is deterministic on its author's judgement**, so two files
may name one work two ways. **Widening the scope then costs a reconciliation**:
finding every citation of a work across the corpus and unifying them, which is
the expensive kind of fix.

**So a loose rule followed consistently costs nothing to tighten. Followed
inconsistently it costs that.**

**What the formula produces.** `authEtal2` gives one surname, or two joined by a
dot, or the first plus `.etal` for three or more. `shorttitle(3,3)` gives the
first three words of the title with each capitalised, function words such as
*the*, *of* and *der* dropped. Non-ASCII is folded away.

**Two things about it are unverified**: where numeric disambiguation starts, and
which title field `shorttitle` reads. Both want one test against a real library
before being relied on.

### Citing another corpus

**A corpus is cited by key like any other outside thing**, and the entry in
`[self references.md *]` records where it is.

**This is the corpus's exit point for corpus-to-corpus citation.** Every such
citation passes through it, so **what a corpus depends on can be read off one
file** instead of gathered by scanning every file that cites.

**`defining` is the word for the relation**, not a label on a corpus: *A is the
defining corpus for B* separates them where calling a corpus a defining corpus
does not. See `[self structure/corpus-relationships.md "The top corpus"]`.

**Nothing is above the top corpus**, so it cites no other corpus
authoritatively. **It may still cite one informatively**, and the apparatus is
exercised here rather than only by a corpus below.

### Where entries live

**In one `{references.md}` at the corpus root**, never inline and never per
file. **The argument carries the citation; the entry carries the record**, and
the two do not travel together.

**The reason is context.** A biblatex entry is a record and never an argument,
so **an agent reading a file that cites a work should not have to load the entry
for it.** One file holds them all and almost nobody opens it; a lookup greps for
the key.

**Per corpus, not per repository**, because a corpus should be movable and a
repository-level file makes it depend on its neighbours. Two corpora citing one
work carry two entries, which is a small and visible cost.

**Optional.** A corpus citing no external work has no `{references.md}`, so it
is not part of well-formedness.

**It carries no marks**, its entries being records rather than claims.

**This is also what makes keys corpus-unique rather than file-unique**, since
one namespace holds them all. **The generator recommendation stops being
anticipatory and becomes the plain way to meet a present requirement.**

### Why the `ref-` prefix survives

**It is no longer telling a key from a path.** Every identifier is a key, so
there is nothing to tell apart there.

**It tells a key from surrounding text**, which is a requirement we have that a
reference manager does not: Zotero needs only to tell one key from another.
**`self` needs no prefix**, being a reserved word that occupies the position and
nothing else.

**No terminator is needed.** An identifier appears inside `[...]` or before the
comma in `@book{key,`, and both are already delimited.

## Three kinds

**A whole-work citation** names a body and no place within it.

**A pinpoint citation** names a body and a place within it.

**A quotation** carries the cited text inline, so that a checker can compare
what is quoted against what is there.

## The opposite of a citation

**A citation runs from the citing document to the cited one. Its opposite runs
back**, borrowed from the category-theoretic sense of reversing an arrow.

**A link is a citation perfected at both ends**: recorded where it points and
where it is pointed from, so that neither end can move without the other
knowing.

> **Purely local.** *Opposite* here means the reversed end of a citation. It is
> unrelated to the use in
> `[self structure/corpus-relationships.md "The combined arrow"]`, which
> declares its own.

## Accession, which is not copied and probably belongs elsewhere

**Open.** The source material also defines **accession**: taking a body into
custody, documenting receipt, and assigning it a permanent identifier.

**Not copied, and probably a candidate for `../../standard-concept/`.** It is
generally useful and is **not about corpora**, so by the necessity criterion it
is contingent and does not belong in the top corpus.

**A citation to an external work is a special case of it.** An accession record
names a body we hold; a reference names one we do not. **The permanent
identifier is the same idea in both**, which is why keys above must be governed
the way accession identifiers are.
