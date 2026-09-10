# Marks on sections

**Definition, Established.** This file stipulates rather than asserts. **It
carries a mark it defines below**, which is a forward reference within one file
and not a cycle.

**A mark qualifies a section.** Sections carry marks answering different
questions: **how much to believe this**, and **what you need in order to read
it.**

## Standing is a qualifier

**Established, 2026-09-08.** **A standing says with what force a passage is
advanced.** It adds nothing to what the passage says and is not a claim of its
own.

**The word is borrowed from `[ref-1958-Toulmin-UsesArgument *]`**, where a
qualifier is the element of an argument stating the strength conferred on a
claim. **The borrowing stops at the word and the role**, and no scheme comes
with it.

**Qualification is treated formally in modal logic, and no modal logic is
adopted here.** That field has not converged as first-order logic has, so there
is no standard system to take as
`[ref-1928-Hilbert.Ackermann-GrundzugeTheoretischenLogik *]` was taken for
well-formedness. **Adopting one would commit this corpus to axioms about how
standings compose**, and it has none: that `Definition, Findings` is incoherent
was noticed rather than derived.

## What a section is

**A section is a heading together with everything under it, up to the next
heading at the same level or above.** So a section contains its subsections.

**A mark reaches everything in its section, subsections included.** A subsection
may carry its own mark, which **overrides for its own extent** and does not
change what surrounds it. **The default site of any mark is the section it
appears in**, and a mark on the file's top heading reaches the whole file.

## How a mark is written

**Definition, Established.**

**A mark is a bold span containing marks and nothing else**, comma-separated,
with an optional date last, ending in a period. **Commas throughout**: no other
separator carries a meaning.

    **Established.**
    **Definition, Established.**
    **Established, 2026-09-01.**
    **Derived, Work in progress.**

**Nothing else goes inside the span.** Commentary on why the mark was chosen
follows it, outside the bold, as ordinary prose.

**The date is written `YYYY-MM-DD` and applies to the mark as a whole**, not on
any component of it. **It says when the mark was applied**, which is the one
reading that holds for every mark: when the position was decided, when the fact
was verified, when the draft was begun.

**`Findings` requires a date** where every other mark merely permits one. See
`[this "Findings carry a date, and their weight decays"]`.

**A mark is the first content of the section it qualifies.** A section may carry
several, and they sit together at its head; nothing but a mark precedes them.

### Why the form is narrow

**So that a mark can be recognised.** These documents use bold constantly, and a
bold span containing prose cannot be told from emphasis by anything but reading
it. **A rule a tool cannot apply is a rule nothing enforces**, which is the
condition every other convention here is written to avoid.

**Measured rather than supposed.** Before the form was fixed, a search for bold
spans beginning with a mark's name returned four false positives in this corpus
alone: two sentences *about* marks, and two beginning "Definitions". **Under the
form above both classes disappear by construction.**

### What is not a mark

**A sentence naming marks**, however emphasised. *A definition may be
Established, Open or Disputed* names three and marks nothing.

**Bold emphasis that begins with a mark's name.** *Definitions accumulate
downward* is not a Definition mark.

### A mark that needs to say more

**This applies where a mark is unusable without saying what it stands on**, and
to nothing else. `Specialized` must name what it assumes or a reader cannot act
on it; `Contained vocabulary` must list the terms it contains.

**Put the mark in the bold span and the rest outside it, within a blockquote.**

> **Specialized.** This section assumes order theory.

**The blockquote is what carries the extra**, so the bold span stays exactly a
mark and the reader still gets the qualification the mark alone cannot give.

**A date is not such a case.** It is part of the mark, so it goes inside the
bold span with the rest of it. **Nothing that has a place in the span is moved
out to a blockquote.**

### Combinations that are incoherent

**Some marks cannot both hold, and a span carrying two of them is a defect
rather than a strong claim.**

**`Definition, Findings` is the clearest case.** A definition stipulates and
cannot be false; a Finding reports something verified and could have come out
otherwise. **A section is one or the other.**

**`Findings` combines badly with the other standing levels for the same
reason.** Whether it belongs on that scale at all is open, and is set out in
`[this "Whether Findings belongs on this scale"]`.

### How a mark is defined

**Two forms, and both are syntactic.**

**A mark on its own** is defined by a heading `## Mark: <name>`.

**Several parallel marks forming one scale** are defined by a heading
`## Mark-Group: <name>`, with one bold-opened list item per mark inside it.
**The group heading is what scopes the list**: a bold-opened list item elsewhere
is an ordinary list.

**A gloss may sit between the heading and the list**, describing the group as a
whole. It is optional, and it is not part of any definition.

**The defining list is the first contiguous one.** Items after it, however
written, are not definitions. **So a group can say more about its marks after
defining them** without the further prose being read as a further mark.

**Both are precise, and that is the requirement.** Before these forms were
adopted, the marks defined by ordinary headings could not be told from the
ordinary headings beside them, and the list items were bounded by nothing but
the accident that no other list in the file opened in bold.

**The point is that a mark's definition be findable, not that there be one
form.** A tool reads both patterns and gets every mark and nothing else.

## Mark-Group: Epistemic standing

**How much to believe a section.** Five levels.

- **Established** holds positions that have been decided.
- **Derived** holds reasoning built on those positions, offered for challenge
  rather than settled.
- **Findings** holds verifiable facts about the subject matter.
- **Open** holds questions not yet answered.
- **Disputed** holds positions that conflict.

**Do not treat Derived, Open or Disputed content as decided.**

**Standing also says what would be given up last**, which position yields when
two cannot both stand.

### Disputed sits below Open

A section marked Open holds no answer; one marked Disputed holds answers that do
not agree. **The second is strictly worse**: an unanswered question misleads
nobody, and conflicting answers will each look usable on their own.

**Look for contradictions.** That is the instruction the mark carries, and it is
not recoverable from the word, which is why it is defined here rather than left
to a reader's guess.

**The mark is a boundary.** A disputed section is where a local inconsistency
may live, and marking it is what keeps the rest from being assumed to carry the
same inconsistency. **Reasoning outward from a disputed section may carry it**,
so what rests on one should be traced rather than trusted.

**A dispute is resolved by deciding, not by aging.** Unlike a Finding, it does
not become weaker with time; it stays exactly as it is until someone settles
it.

### Findings carry a date, and their weight decays

**A Finding asserts something verifiable about the subject matter at a time. The
subject matter moves and the Finding does not.**

**An undated Finding is a defect**, not an inconvenience: nothing about it says
whether it is still true, so it cannot be assessed at all.

**Weight a Finding highly only if it is fresh enough for its subject.** How
fresh is enough depends on how fast that subject moves. **A Finding old enough
to doubt should be rechecked rather than relied on or deleted.**

**This corpus has almost none, and that is expected.** Findings are verifiable
facts about a subject matter, so **a corpus about a codebase is full of them**
and a corpus about corpora is not: its subject does not move underfoot the way a
codebase does. **The mark is heavily used in corpora about code**, which is
where it earns the dating rule above.

### Whether Findings belongs on this scale

**Open, 2026-09-03.**

**The other four levels say how decided a position is.** Established, Derived,
Open and Disputed are points on one axis: what warrant a position has, and how
readily it would be given up.

**A Finding is not a position.** It reports something observed and verifiable
that could have come out otherwise, and *how decided is it* is not a question
that applies to it. **An observation is not held more or less firmly; it is
checked or stale.**

**Three things point the same way.** It combines incoherently with `Definition`,
per `[this "Combinations that are incoherent"]`. It combines badly with the
other four levels for the same reason. And **it is the only level that requires
a date**, which suggests it is measuring something the others do not.

**A fourth observation, weaker than those.** No section in this corpus carries
it. That is not evidence on its own, the absence having an explanation that does
not depend on this question, but it does mean the level has never been exercised
here.

#### The proposal: a second axis, shared with Definition

**Not adopted. Recorded so it can be examined.**

**`Definition` and `Findings` belong on one axis of their own**, and their
incompatibility is exclusivity on that axis rather than an ad hoc rule.

**The axis has three values, and can be stated two ways.** The first names how a
section came into being; the second names what it is. They pick out the same
three.

| how it came to be               | what it does | mark         |
|---------------------------------|--------------|--------------|
| the writing process             | asserts      | *(unmarked)* |
| a performative act of declaring | stipulates   | `Definition` |
| tools applied to subject matter | reports      | `Findings`   |

**Performative is Austin's sense**: a definition does not describe a term as
existing, it makes it exist.

**The unmarked value is the common case**, which is why nothing marks it.
**That is a stated default rather than an absence left to interpretation**, and
the difference matters here because this corpus otherwise treats a silence as a
defect.

##### What supports it

**The corpus already says the second half and never joined it up.**
`../tools/README.md` states that **a check produces a finding about the
material**, written of the directory and in lowercase, with no reference to the
mark. **The axis predicts they are the same thing**: a Finding is what a tool
applied to subject matter produces.

**That gives the mark a producer** and supplies a better account of its absence
here than the one recorded above: **no tool exists yet.**

**It predicts every combination we have.** `Definition, Findings` is incoherent,
being two values of one axis. `Definition, Established` is fine, and is in use
eight times. `Definition, Open` is fine, and is in use. **And `Findings,
Derived` is fine**, which a code-research section would carry: it reports what
tools found, and reasons from it.

**It explains the date.** An observation has a time and a position does not, so
the requirement attaches to the kind rather than to a level on a scale of
settledness.

##### What it does not settle

**Provenance and content can come apart.** A section written by hand about what
a tool found: the tool produced the fact, the writing produced the section. A
section citing a measurement made elsewhere is a report whose provenance is
writing.

**The suggestion is that provenance name the axis and what the section does
resolve those cases**, so that how it came to be is the usual guide rather than
the definition. **That is a choice and not a consequence**, and stating it is
what would keep the edge from being decided differently twice.

##### What remains open

**Whether the axis is right**, and whether three values exhaust it.

**Whether the unmarked default should stay unmarked**, given that every other
absence here is required to be made present.

**What the axis is called.** It has no name in either framing.

**Whether `Derived` is also mixed**, which is set out in
`[this "Whether Derived names one thing or two"]`.

### Whether Derived names one thing or two

**Open, 2026-09-03.**

**Its definition has two clauses that answer different questions.** *Reasoning
built on those positions* says where the content came from. *Offered for
challenge rather than settled* says how settled it is. **The comma joins them
and the sentence reads as one thing.**

**So the question is whether the first clause defines or merely describes.**

**If it defines**, `Derived` is a provenance value and the scale is contaminated
in the same way `Findings` is, and moving `Findings` alone would treat one
symptom of a general defect.

**If it describes**, `Derived` is a standing value whose sections happen usually
to contain reasoning, the wording is loose, and tightening it changes nothing
else.

**One piece of evidence favours the second, and it is the case that raised the
axis.** A code-research section carries `Findings, Derived`: it reports what
tools found and reasons from it. **If both were provenance values they would be
exclusive and that combination would be a defect**, which it plainly is not. So
`Derived` is not a provenance value, and its first clause describes.

**What that would leave.** A standing scale of four whose values are about
settledness alone, once `Findings` moves off it and `Derived`'s wording is
tightened. **Whether *offered for challenge rather than settled* is then
distinct enough from `Open` to be its own value is a further question**, and one
this corpus has never had to answer, every use of `Derived` here having gone
unchallenged.

## Mark: Definition

**What kind of section this is, which is not how much to believe it.** A
definition **stipulates**; it does not assert.

**So the epistemic scale does not apply to it.** A definition has no truth value
and cannot be challenged as false. **Evaluate it for fitness, not for truth**:
it can carve badly, collide with a term already in use, or be unusable, and
those are the ways it fails.

**It is a different axis from standing, not a value on it.** A definition may be
**Established**, **Open** or **Disputed**, and all three are meaningful:
settled, proposed, or two candidates for one term. **A mark combining with every
value on an axis is not a value on that axis.**

**An unmarked definition is a defect**, because unmarked and stipulated then
look alike, which is what the marks exist to prevent.

## Mark: Specialized

**What a reader needs in order to read a section, which is not an epistemic
question.** A specialized section states what it assumes.

**Its terminology does not escape it**, so nothing outside becomes unreadable by
skipping it.

**But skipping is not licence to reason past the summary.** A specialized
section is often where the precise statement lives, with a looser one outside.
**Where the two appear to differ, the specialized section governs**, and the
summary must not be extended by inference beyond what it says. A reader who
needs to go further needs the section.

**The mark describes what the section assumes, not who may read it.** A human
lacking the assumption may be unable to read it. **An agent will usually be able
to, and should still consider skipping**, because context spent on precision
that is not required is context unavailable elsewhere.

**The two marks are independent.** A specialized section may be Established; an
Open section may need nothing.

## Mark: Contained vocabulary

**A further mark, on the same footing.** A section may declare vocabulary that
appears nowhere but in sections declaring themselves specialized. **The
declaring section is a kind of site rather than the only one**, which is what
distinguishes this from a term confined to one section. See
`[self structure/local-terminology.md "Two strengths, and both are wanted"]`.

## Marks not defined here

**A mark not defined here is defined in
`[self logic/additional-marks.md *]`.** Those qualify the state of a
document rather than the standing of a claim, and their instructions are
recoverable from the words, which is why they are not in the bootstrap.

**If you meet a mark defined in neither, that is a defect.** Report it, and
**keep reading**: an undefined mark is an error in the corpus and not a reason
to stop.

**Say what you took the mark to mean, and make that guess part of the report.**
A report that an unknown mark appeared tells the author nothing about how it was
read. One carrying the reader's construal tells them whether the name conveyed
what they meant, which is what has to be repaired.

**A guess offered as a guess carries no authority**, and that is what separates
reporting a construal from adopting the mark. Acting on an undefined mark as
though it were defined is the thing to avoid, not forming a view about it.
