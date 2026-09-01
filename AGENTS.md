# Guidelines for the corpora repository

## What this repository is

A corpus about corpora, its tooling, and its reading onto itself. It records
positions, not the behaviour of any running system.

**It must satisfy its own definitions.** This corpus is a corpus, so every rule
stated here binds `corpus/`. A rule tightened past the point where the documents
stating it still qualify is a defect, not a stricter standard.

**This file is structure rather than content**, so the rules about standing do
not reach it. It is reachable by reference from outside any corpus, and must
stay readable by someone who has read no corpus at all.

## Layout

- `corpus/` is the corpus. `corpus/CORPUS.md` declares it and is its finding
  aid; `corpus/claims/` holds its positions; `corpus/interpretations/` holds
  this corpus read onto itself and onto `tools/`. Those directory names are
  fixed for every corpus.
- `tools/` holds checks on well-formedness, soundness and validity, whether
  performed by a program or by a reader.
- `drafts/` holds unsettled material bound for one of the above.
- `prompts/` holds prompts that prime a reader for a task. A prompt that
  produces a finding about material is a check and lives in `tools/`.

These directories are listed because the declaration is part of the design.
**What each is for does not depend on how much is in it**, and a statement about
how full a directory is would be wrong the moment anything landed in it.

## Standing

Sections of a corpus are marked by standing, so that undecided material is not
mistaken for decided. **The marks are not interpretable without their
definitions.**

**Read `corpus/standing.md`.** It is short, and it holds the four levels and how
to treat each.

**The same instruction serves any corpus**, since the definitions live in one
file that other corpora cite rather than copy. A corpus in another repository
points at that file by path and gives this instruction unchanged.

## Reading one document cheaply

These documents are addressed by heading rather than read end to end. To see
what one holds without opening it, take its heading map first:

```sh
grep -nE '^#{1,6} ' corpus/claims/some_document.md
```

When the question is broad, read the whole corpus instead. Do not sample: a
partial read leaves you unable to tell whether the corpus is silent on
something or you have simply not read the part that answers it.

## Provisional terms

These are in use and not settled. Renaming them is expected, and listing them
here keeps the set finite and findable.

| Term             | Provisional because                                        |
|------------------|------------------------------------------------------------|
| `defining corpus`| All corpora contain definitions, so it does not separate.   |
| `working corpus` | Names where attention is, not a structural position.        |
| `alignment`      | Used in `corpus/interpretations/` and defined nowhere here. |
| `misalignment`   | Same, and it names a category as well as an instance.       |

**`top corpus` is the settled term** for the corpus nothing is above. It is an
arbitrarily designated name, borrowed from a technical sense defined elsewhere,
and a reader needs nothing of that sense to use it.

**Terminology needed only by one definition is declared local to that site**
rather than renamed to avoid a collision elsewhere. See
`drafts/local-terminology.md`. **The authoritative list of confined terms is
kept there and not repeated here**, in `drafts/corpus-relationships.md`, "Where
the name is borrowed from".

## Status

Created 2026-08-30 as a skeleton. This guide states the intended shape so that
triage has a target to sort against. It is not a record of what is here.
