# Muse Programming Methodology — Demo

[Español](README.es.md)

A working methodology for an AI agent that programs. This central
repository gathers the three demonstration versions and their
measurable results. The complete methodology is not included.

![Process overview](assets/process-overview.svg)

## More than a skill: an ecosystem

The methodology is several connected pieces, not one file. See
[how the ecosystem is organized](ecosystem.md) — layers, what each
part is for, and how the packages depend on each other.

## The problem

AI-generated code usually works on the happy path and fails at the
boundaries. Later "improvements" can also silently change a result
that was already approved. Green tests prevent neither failure.

## The three demonstrations

| Version | Samples | Headline result |
|---|---|---|
| [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology) | task manager, log analyzer | 2M log lines in 0.35 s using 11 MiB; identical output after review |
| [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology) | task manager, static site generator | 10,001 pages in 6.14 s; 0 rebuilt with no changes |
| [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology) | task manager, static site generator | same demo output as 3.13, verified on both |

In every case the review found real failures in code whose tests
were already green, and the measured result was preserved.

## Reports

- Rust task manager: [English](reports/rust-task-manager.md) · [Español](reports/rust-task-manager.es.md)
- Rust log analyzer: [English](reports/rust-log-analyzer.md) · [Español](reports/rust-log-analyzer.es.md)
- Python task manager: [English](reports/python-task-manager.md) · [Español](reports/python-task-manager.es.md)
- Python static site generator: [English](reports/python-static-site.md) · [Español](reports/python-static-site.es.md)

## Limitations, honestly

- Review does not replace fuzzing, human review or testing in the
  real environment.
- Applying the full process to a trivial program can be overhead.
- Comparing results requires deterministic or comparable output.
- It guarantees neither performance nor absence of failures.

## Demo vs. complete version

These demos show the problem, results and runnable samples. The
complete version contains the full methodology; it is not detailed
here.

Interested in the complete version? Open an issue in this repository.

## License

No license is granted for this demo: all rights reserved.
