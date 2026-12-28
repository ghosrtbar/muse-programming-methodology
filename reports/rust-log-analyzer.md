# Log analyzer (Rust) — report

[Español](rust-log-analyzer.es.md)

Rust sample, standard library only, zero dependencies.

## What it does

Reads a log with lines `2026-12-27T10:00:00 LEVEL message`
(`INFO`/`WARN`/`ERROR`/`DEBUG`) and summarizes total, valid and
malformed lines, counts per level, time range and most frequent
error messages. Text output or `--json`; `--top N` accepts 1 to 100
(default 5).

## Figures

| Moment | Lines `src/` | Tests | Reference-case output |
|---|---:|---:|---|
| First version | 447 | 11/11 | recorded |
| After review | 671 | 18/18 | identical |
| Adjusted version | 636 (−5.2%) | 18/18 | identical |

Measured performance: 2,000,000 lines / 72 MB in 0.35 s using
11 MiB of memory, with exact counts. A single 200 MB line was
processed with 11 MiB.

## Usage example

```console
$ ./analizador-logs ejemplo.log
Total: 12
Válidas: 10
Malformadas: 2
Por nivel:
  INFO: 3
  WARN: 2
  ERROR: 4
  DEBUG: 1
Rango: 2026-12-27T09:59:00 .. 2026-12-27T10:07:00
Top errores:
  3 x conexión rechazada
  1 x timeout al leer "datos"
```

## Limits

- Strict format: no time zone or fractional seconds, levels in
  uppercase only.
- Very long lines count as malformed, and the error summary tracks
  a bounded number of distinct messages, warning if exceeded.
- Pipe input and multi-GB files were not tested.
