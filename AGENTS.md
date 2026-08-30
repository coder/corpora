# Guidelines for the corpora repository

Read this before changing anything here.

## What this directory is

A defining corpus. It records positions about what a corpus is, not behaviour of
any running system, and not plans.

**It must satisfy its own definitions.** A defining corpus is itself a corpus, so
every rule stated here binds this repository. A rule tightened past the point
where the documents stating it still qualify is a defect, not a stricter
standard.

## Reference topology

- A working corpus cites this corpus.
- An interpretation cites both the corpus it reads from and the body it reads
  onto.
- **This corpus cites nothing outward.** That is what lets many bodies point at
  it while it points at none.

Cross-repository citations therefore run one direction only.

## How to read what is here

Sections are marked by standing, so that undecided material is not mistaken for
decided. The levels are inherited from the working corpus that first used them
and are expected to be restated here rather than assumed:

- **Established**: decided, and depended upon elsewhere.
- **Derived**: follows from something established.
- **Findings**: observed, and not yet built upon.
- **Open**: raised, undecided.

Standing also serves as an ordering of what would be given up last, which is why
it is load-bearing beyond navigation.

## Layout

- `drafts/` holds material heading for a permanent home that has not settled.
  The difference between a draft and the corpus proper lives in the path rather
  than in a reader's judgement.
- `prompts/` holds reading prompts for subagents. A prompt primes a reading, and
  readings are this corpus's subject, so they belong here rather than in the
  bodies being read.

## Status

Created 2026-08-30 as a skeleton, before triage. This guide describes the
intended shape so that triage has a target to sort against. It is not a record
of what the repository currently contains, which is nothing.
