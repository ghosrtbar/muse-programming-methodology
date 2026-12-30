# Muse Programming — Base Edition

[Español](README.es.md)

The base edition of a working programming methodology for an AI agent,
for small projects, in three languages. Each repository publishes its
base package in English and Spanish, ready to download and use.

## Base packages

| Language | Repository | Headline measured result |
|---|---|---|
| [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology) | base package es/en | Expense analyzer: 11/11 tests, 100,000 rows in 0.093 s median |
| [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology) | base package es/en | Log analyzer: 10/10 tests, 100,000 lines in 0.72–0.96 s; Excel reports with live formulas verified in LibreOffice |
| [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology) | base package es/en | Safe renamer: 16 tests, 10,000 files dry-run in 0.4 s, undo journal |

## The problem

AI-generated code usually works on the happy path and fails at the
boundaries. Later "improvements" can also silently change a result
that was already approved. Green tests prevent neither failure.

With the base edition, every test project kept its first version with
a fingerprint, the basic review found real faults in green-tested
code, and the example output was verified identical after the fixes.
Limits are declared; no outcome is promised.

## Base vs. complete edition

The base covers building, measuring, a basic review and delivery with
declared limits, for small projects. The complete edition adds deep
audit with attack batteries, a second review round in a fresh
context, independent validation, trigger-loaded modules for
higher-risk work (payments, multi-user, real time, large files,
search, messaging, recovery) and complete criteria per phase. Those
parts are not detailed here.

## License

No license is granted: all rights reserved.
