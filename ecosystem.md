# The beta ecosystem — a representative sample

[Español](ecosystem.es.md) · [Back to the demo](README.md)

This is not a single skill. It is a small ecosystem, currently in beta: several pieces
with distinct jobs, connected so that each one covers a failure the
others cannot see. This page shows how it is organized and what
each part is for. It does not show how each part works inside, and
the complete knowledge is not published here.

![Ecosystem layers](assets/ecosystem.svg)

## The layers

| Layer | What it is | Why it exists |
|---|---|---|
| Agent environment | An AI agent that can read files, run code and run tests | Without execution, the method can be understood but its results cannot be demonstrated |
| Method core | Five support skills that work as one unit | Each covers a different way code goes wrong; removing one leaves a blind spot |
| Execution resources | A project template and shared check scripts | So every project starts measurable instead of improvised |
| Language adapters | One specialized complement per language/version: Rust, Python 3.13, Python 3.14 | The method is language-agnostic; the tools and pitfalls are not |
| Evidence | Runnable samples and measured reports | Claims you can check instead of promises |

## The five support skills, by function

| Piece | Its job in the ecosystem |
|---|---|
| Minimal code | Keeps the solution as small as the problem allows |
| Systematic debugging | Finds causes instead of patching symptoms |
| Refuting reviewer | Tries to prove the work wrong before delivery |
| Simplify without changing | Removes weight while preserving the measured result |
| Efficiency | Spends effort where it changes the outcome |

No piece is optional decoration: the reviewer needs something
measurable to refute, simplification needs a result worth
preserving, and debugging needs a minimal case to reason about.
That is why they ship together as one base package rather than as
separate downloads.

## How the packages relate

- **Base package** — the method core plus execution resources. On
  its own it is not a product: it has no language to apply itself to.
- **Language complement** — one adapter (Rust, Python 3.13 or
  Python 3.14). On its own it does not work either: it depends on
  the base.
- **Minimum installable unit** — base + one complement + the
  language toolchain, in an agent environment that can execute.

## Organized by function and language

Each language version separates three functions: the methodology
explains, the process executes, and the criteria evaluate.
Spanish and English each have their own self-contained package;
neither depends on the other. Removing the methodology or the
criteria still leaves a usable package; the process is the part
that executes.

## What is not in any package

Two things cannot be packaged: the accumulated criterion from
building and testing all of this, and the memory of what was tried,
what failed and what was approved. A new agent with the packages
starts from the method; it does not start from that experience.
That difference is part of what the beta is.

## See it working

The three demonstrations are the evidence layer, published:

- [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology)
- [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology)
- [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology)

The beta ecosystem: coming soon.

## License

No license is granted for this sample: all rights reserved.
