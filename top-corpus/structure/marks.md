# Marks on sections

**Definition, Established.** This file stipulates rather than asserts. **It carries a mark it defines below**, which is a forward reference within one file and not a cycle.

**A mark qualifies a section.** Sections carry marks answering different
questions: **how much to believe this**, and **what you need in order to read
it.**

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
with an optional date, ending in a period.

    **Established.**
    **Definition, Established.**
    **Established, 2026-09-01.**
    **Derived. Work in progress.**

**Nothing else goes inside the span.** Commentary on why the mark was chosen
follows it, outside the bold, as ordinary prose.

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

**Put the mark in the bold span and the rest outside it, within a blockquote.**

> **Specialized.** This section assumes order theory.

**The blockquote is what carries the extra**, so the bold span stays exactly a
mark and the reader still gets the qualification the mark alone cannot give.

## Epistemic standing

**How much to believe a section.** Five levels.

- **Established** holds positions that have been decided.
- **Derived** holds reasoning built on those positions, offered for challenge
  rather than settled.
- **Findings** holds verifiable facts about the subject matter.
- **Open** holds questions not yet answered.
- **Disputed** holds positions that conflict.

**Do not treat Derived, Open or Disputed content as decided.**

### Disputed sits below Open

A section marked Open holds no answer; one marked Disputed holds answers that do
not agree. **The second is strictly worse**: an unanswered question misleads nobody, and conflicting answers
will each look usable on their own.

**Look for contradictions.** That is the instruction the mark carries, and it is
not recoverable from the word, which is why it is defined here rather than left
to a reader's guess.

**The mark is a boundary.** A disputed section is where a local inconsistency may
live, and marking it is what keeps the rest from being assumed to carry the same
inconsistency. **Reasoning outward from a disputed section may carry it**, so
what rests on one should be traced rather than trusted.

**A dispute is resolved by deciding, not by aging.** Unlike a Finding, it does
not become weaker with time; it stays exactly as it is until someone settles
it.

**Four filenames carry no marks at all, wherever they occur**: `AGENTS.md`,
`README.md`, `CORPUS.md` and `references.md`. They act within the structure of a corpus rather
than forming part of its content, so nothing in them is a claim, **and the
absence is not a silence to be interpreted.**

**Every other file carries marks**, including files that define rather than
assert. **This is the whole of the exemption**; it is not stated anywhere else.

**Standing also says what would be given up last**, which position yields when
two cannot both stand.

### Findings carry a date, and their weight decays

**A Finding asserts something verifiable about the subject matter at a time. The
subject matter moves and the Finding does not.**

**An undated Finding is a defect**, not an inconvenience: nothing about it says
whether it is still true, so it cannot be assessed at all.

**Weight a Finding highly only if it is fresh enough for its subject.** How fresh
is enough depends on how fast that subject moves. **A Finding old enough to doubt
should be rechecked rather than relied on or deleted.**

**This corpus has almost none, and that is expected.** Findings are verifiable
facts about a subject matter, so **a corpus about a codebase is full of them**
and a corpus about corpora is not: its subject does not move underfoot the way a
codebase does. **The mark is heavily used in corpora about code**, which is where
it earns the dating rule above.

## Definition

**What kind of section this is, which is not how much to believe it.** A
definition **stipulates**; it does not assert.

**So the epistemic scale does not apply to it.** A definition has no truth value
and cannot be challenged as false. **Evaluate it for fitness, not for truth**: it
can carve badly, collide with a term already in use, or be unusable, and those
are the ways it fails.

**It is a different axis from standing, not a value on it.** A definition may be
**Established**, **Open** or **Disputed**, and all three are meaningful: settled,
proposed, or two candidates for one term. **A mark combining with every value on
an axis is not a value on that axis.**

**An unmarked definition is a defect**, because unmarked and stipulated then look
alike, which is what the marks exist to prevent.

## Specialized

**What a reader needs in order to read a section, which is not an epistemic
question.** A specialized section states what it assumes.

**Its terminology does not escape it**, so nothing outside becomes unreadable by
skipping it.

**But skipping is not licence to reason past the summary.** A specialized section
is often where the precise statement lives, with a looser one outside. **Where the
two appear to differ, the specialized section governs**, and the summary must not
be extended by inference beyond what it says. A reader who needs to go further
needs the section.

**The mark describes what the section assumes, not who may read it.** A human
lacking the assumption may be unable to read it. **An agent will usually be able
to, and should still consider skipping**, because context spent on precision that
is not required is context unavailable elsewhere.

**The two marks are independent.** A specialized section may be Established; an
Open section may need nothing.

## Contained vocabulary

**A further mark, on the same footing.** A section may declare vocabulary that
does not leave it. See `local-terminology.md`.

## Marks not defined here

**A mark not defined here is defined in `additional-marks.md`.** Those qualify
the state of a document rather than the standing of a claim, and their
instructions are recoverable from the words, which is why they are not in the
bootstrap.

**If you meet a mark defined in neither, that is a defect.** Report it rather
than interpreting it. **A guessed mark is worse than an unmarked section**,
because it carries the authority of a convention it does not belong to.
