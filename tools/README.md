# Tools

Checks on corpora: well-formedness, soundness and validity.

**Those concepts span all corpora**, which is why the checks live here rather
than beside any one body. A check about a particular subject matter belongs with
that subject's corpus.

Two purposes, and the second is easy to overlook. Checks give tighter
enforcement than prose can. They also **bound context growth**: what a check
verifies, a reader need not read to confirm. That second purpose orders the
work, because the checks worth writing first are the ones whose absence costs
the most reading, which is not the same as the ones that catch the most errors.

## What belongs here

**A check produces a finding about the material.** That is what puts it here,
and it holds however the check is performed.

**Some checks are decided by a program** and **others by a reader**, and **both
belong here.**

**Why that is so, and what follows from the difference in cost**, is in
`../top-corpus/structure/local-terminology.md`, "Two classes of check, differing
in cost". **It is not restated here**, this being a directory README rather than
a place claims live.

**A prompt that primes a reader rather than producing a finding is not a check**
and belongs in `../prompts/`.

## Planned: a well-formedness check for corpus directories

**A simple script suffices.** It checks the criteria in
`../top-corpus/structure/structure-of-a-corpus.md`, "What a corpus must have", which are
deliberately cheap: each is decidable from the directory alone, without opening
another body.

Given a directory, report whether it has:

- `CORPUS.md` at its root, whose presence is what makes the directory a corpus;
- `structure/`, `content/` and `interpretation/`, each **permitted to be
  empty**.

Given a workspace, report which directories are corpora, so that a scan can find
them without reading them.

**It reports well-formedness and nothing else.** Whether a corpus is any good,
and whether it is valid, are different questions requiring another body to be
read. A directory passing this check may still be equivalent to the empty
corpus.

**Skip rather than fail when a target is absent**, in keeping with the existing
practice for checks whose subject is missing.

## Planned: a mark check

**Not yet started**, in the sense `../top-corpus/structure/additional-marks.md`
gives that phrase. Written as prose rather than as a mark, this being a
`README.md` and so exempt from marks.

**The recognition criterion it needs now exists**, in
`../top-corpus/structure/marks.md`, "How a mark is written": a mark is a bold
span containing marks and nothing else, and it is the first content of the
section it qualifies.

**Finding marks is not the easy half.** **Neither half of that criterion decides
alone.** The form does not separate a malformed mark from ordinary bold
emphasis, since these documents open paragraphs in bold constantly; the position
does not separate a mark from a sentence that happens to begin a section. **A
check using one and not the other reports noise**, which was measured before the
criterion was written.

**This is two checks, not one**, and they fall on either side of the division
stated above.

**Decided by a program, and cheap.** Report a bold span at a section head that
begins with a mark's name and is not well-formed. Report a section with no mark
of its own and none inherited. Report, for each section, which mark reaches it
and from where.

**Decided by a reader, and expensive.** Whether an inherited mark fits what the
section asserts. **A mark reaches every subsection of the section it qualifies**,
so a section acquires one by being placed under it, and **a filing error becomes
a standing error with nothing signalling the change.** Catching that means
reading what the section says, which no search does.

**The first runs on every change; the second occasionally, or on suspicion.**
