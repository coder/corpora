# References

**Everything outside this corpus that it cites, in one place**: external works,
and other corpora. A citation elsewhere names a key; the entry for that key is
here.

**This is the corpus's exit point.** Every citation leaving the corpus passes
through it, so **what the corpus depends on can be read off this file** rather
than gathered by scanning.

## Corpora

**No other corpus is authoritative for the top corpus.** Nothing is above it, so
every entry here besides its own is informative.

| key                       | corpus            | authority     | at                    |
|---------------------------|-------------------|---------------|-----------------------|
| `self`                    | the top corpus    | authoritative | `{<self>/}`           |
| `corpus-standard-concept` | standard concepts | informative   | `../standard-concept` |

**A corpus's own content binds it**, which is what the authority column records
for the self entry. **Every corpus cited gets a row**, and the column says of
each whether it is above the citing corpus.

**The path is relative to this file.** Moving a cited corpus is one edit here
and none anywhere else, which is the point of routing citations through a key.

## Works

**This file carries no marks.** Its entries are records rather than claims, so
standing does not apply to them. See `[self logic/marks.md *]`.

**Optional.** A corpus that cites no external work has no `{references.md}`.

**Work in progress.** The keys below were composed by hand following the shape
in `[self structure/citation.md "Keys"]`, and **have not been checked against
the generator**; two things about its behaviour are recorded there as
unverified. Fields marked `% unverified` are believed rather than checked, and
**a field marked that way should be verified before the entry is relied on**,
since a plausible-looking reference is worse than an absent one.

```bibtex
@book{ref-1928-Hilbert.Ackermann-GrundzugeTheoretischenLogik,
  author    = {Hilbert, David and Ackermann, Wilhelm},
  title     = {Grundzüge der Theoretischen Logik},
  year      = {1928},
  publisher = {Springer},                          % unverified
  location  = {Berlin},                            % unverified
}

@thesis{ref-1929-Godel-UberVollstandigkeitLogikkalkuls,
  author = {Gödel, Kurt},
  title  = {Über die Vollständigkeit des Logikkalküls},   % unverified
  year   = {1929},
  type   = {phdthesis},
  institution = {Universität Wien},                % unverified
  note   = {Published 1930; publication details unverified},
}

@book{ref-1957-Suppes-IntroductionLogic,
  author    = {Suppes, Patrick},
  title     = {Introduction to Logic},
  year      = {1957},
  publisher = {Van Nostrand},                      % unverified
  location  = {Princeton},                         % unverified
  note      = {Criteria of eliminability and non-creativity},  % unverified
}

@book{ref-1958-Toulmin-UsesArgument,
  author    = {Toulmin, Stephen E.},
  title     = {The Uses of Argument},
  year      = {1958},
  publisher = {Cambridge University Press},        % unverified
  location  = {Cambridge},                         % unverified
}

@book{ref-1962-Austin-HowDoThingsWords,
  author    = {Austin, J. L.},
  title     = {How to Do Things with Words},
  year      = {1962},
  publisher = {Clarendon Press},                   % unverified
  location  = {Oxford},                            % unverified
  note      = {Delivered as the William James Lectures, 1955},  % unverified
}

@book{ref-1980-Kripke-NamingNecessity,
  author    = {Kripke, Saul A.},
  title     = {Naming and Necessity},
  year      = {1980},
  publisher = {Harvard University Press},          % unverified
  location  = {Cambridge, MA},                     % unverified
  note      = {Delivered as lectures in 1970},     % unverified
}

@article{ref-1985-Alchourron.etal-LogicTheoryChange,
  author = {Alchourrón, Carlos E. and Gärdenfors, Peter and Makinson, David},
  title  = {On the Logic of Theory Change: Partial Meet Contraction and
            Revision Functions},
  year   = {1985},
  journaltitle = {Journal of Symbolic Logic},      % unverified
}
```
