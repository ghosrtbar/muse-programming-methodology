# Rust inventory manager — report

[Español](rust-inventory-manager.es.md) · [Back to the demo](../README.md)

A Rust sample, standard library only, zero dependencies: products
with ID, name, price and quantity, stock in/out with a movement
history, search by ID or name, and data in a JSON file. No
duplicate IDs, no negative quantities, no stock-out above stock.

## Figures

| Moment | Lines | Tests | Result |
|---|---:|---:|---|
| First version | — | 9/9 | reference demo output recorded |
| Final version | 996 + 74 integration | 10/10 | same demo output |

Review found 10 groups of real failures in code whose tests were
already green, including two security issues, fixed with
regression tests and without changing the demo output.

With 10,000 products and 10,000 movements: listing in ~37 ms and
~12.5 MiB of memory; a measured optimization cut loading from
~102 ms to ~35 ms with the same output.

Honest note: the first version was not preserved, so there is no
direct before/after code comparison; and independent validation
is still pending before claiming solidity.

## Known limits

- Name search does not normalize accents.
- Every change rewrites the whole JSON file.
- History stores the instant in seconds, with no time zone.

The runnable code is in the
[Rust demo](https://github.com/ghosrtbar/muse-rust-programming-methodology).
