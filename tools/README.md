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

**Some checks are decided by a program**, where the question is settled by the
form of what is written. **Others are decided by a reader**, where the question
needs context no search has access to. **Both are checks and both belong here.
Where an instrument lives follows from what it does, not from what runs it.**

**They differ in cost, and cost sets frequency.** A cheap check runs on every
change. An expensive one runs occasionally, or on suspicion.

**A prompt that primes a reader rather than producing a finding is not a check**
and belongs in `../prompts/`.

## Planned: a well-formedness check for corpus directories

**A simple script suffices.** It checks the criteria in
`../drafts/what-makes-a-corpus.md`, "What a corpus must have", which are
deliberately cheap: each is decidable from the directory alone, without opening
another body.

Given a directory, report whether it has:

- `CORPUS.md` at its root, whose presence is what makes the directory a corpus;
- `claims/`, which is **permitted to be empty**;
- `interpretations/`, which is **permitted to be empty**.

Given a workspace, report which directories are corpora, so that a scan can find
them without reading them.

**It reports well-formedness and nothing else.** Whether a corpus is any good,
and whether it is valid, are different questions requiring another body to be
read. A directory passing this check may still be equivalent to the empty
corpus.

**Skip rather than fail when a target is absent**, in keeping with the existing
practice for checks whose subject is missing.
