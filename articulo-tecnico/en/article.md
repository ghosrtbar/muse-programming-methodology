# Technical article: Base Edition for AI agents in small projects

Base Edition 1.0.1 (2026-12-31). License: free of charge to use, not open source — see `../../LICENSE`.

> Authorship and disclosure: ghostbar's own project, assisted by Shadow, a
> Muse AI (Muse Spark). The Base Edition is free of charge to use (not open source); the complete
> edition is still in beta, is not included in this repository or publicly
> available, and has no announced date or price.

## The problem

An AI agent can deliver a small program with green tests and still fail on
the first odd input: a BOM, a `NaN` amount, an impossible date or two files
wanting the same name. The Base Edition exists for that stretch: small,
single-purpose, single-user local projects, with Rust, Python 3.13 and Python 3.14.

## What the base does, at a high level

The base orders the work as build, measure, run a basic review of input
cases, and deliver with declared limits. It keeps the first version with its
fingerprint so fixes can be checked against the already-good result. It is
not an installer or a service: it is a document package handed to the agent,
with no account or API key.

## Measured results

| Proof project | Verification | Measurement |
|---|---|---|
| Rust — CSV expenses | 11/11 tests, clean clippy | 100,000 rows in 0.093 s median |
| Python 3.13 — expenses, logs and Excel | 9/9, 10/10 and 15/15 tests | 100,000 rows/lines measured; Excel formulas verified in LibreOffice |
| Python 3.14 — expenses and renamer | 15/15 and 16 tests | 100,000 rows and 10,000 files measured |

In all three languages, basic review found real faults even though tests already passed: overflows, `NaN`/`Infinity`, impossible dates, formula injection and an overwrite from duplicate destinations, among others. That is the central evidence: green tests are not enough, even in a small project.

## Advantages and trade-offs

Compared with asking for code with no method, the base leaves evidence:
tests, measurement, fingerprint and written limits. Compared with a complete
process, it is deliberately lighter and faster, in exchange for covering
less: basic review, not a deep audit or independent validation. That
trade-off is the point: loading the full process onto a local script would
be disproportionate, and for payments or multiuser work the base falls short
on purpose.

## Limits

- It does not cover payments, multiuser access, real time, sensitive data,
  public exposure or critical file, search, messaging or recovery systems.
  If any of that appears, it is time to move up an edition.
- Strict formats, one implicit currency in the expense examples and implementation-dependent memory. Measurements come from concrete projects on one machine; they do not promise the same result on another project or computer.
- Results come from these projects on this machine; no outcome is promised
  for another project.
- No individual support or fix deadlines are promised. Improvements come
  from feedback by people who test it, through GitHub Issues, with no
  personal data or credentials.

## Use

The base may be downloaded and used in your own projects, including
commercial ones, and copied or adapted for your own use, without selling or
redistributing the package itself or presenting it as your own work, and
without warranty. The complete edition, in beta, is outside these terms.

## Conclusion

The base does not promise the agent will always get it right; it promises
something checkable: the result is measured, obvious edges are reviewed even
when tests pass, and what was not verified is declared. In these proofs,
that was enough to find and fix real faults before delivery.
