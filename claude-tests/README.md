# Tests by Claude — CSV Inspector

[Español](README.es.md)

An independent test of the methodology by another agent: Claude
applied the written process to a new program it had not seen, a CSV
inspector in Python (standard library only). This folder is a
trimmed presentation of that test: what was built, measurable
results and declared limitations. The methodology itself is not
detailed here.

## What was built

A console tool that reads a CSV file, reports malformed rows,
duplicate rows, empty fields and invalid numbers, and gives
statistics for numeric columns.

## Measurable results

| | Result |
|---|---|
| Final size | 139 lines (first version: 128) |
| Tests | 11/11 green |
| Scale | 1,000,000 rows in about 4.8 s, 110 MiB |
| Review findings | 4 real failures in the first version, each with a test that failed before and passes after |
| Output preserved | identical on the 6 development datasets |

The four failures: output file created with restrictive permissions,
output could replace a special destination (FIFO/device), one very
long field rejected the whole file, and CSV errors did not say
which line they were on.

## Limitations, declared in the report itself

- Run on Python 3.12, not the requested 3.13; not tested on 3.14.
- No lint result: the linter was not installed, and the report says
  so instead of inventing one.
- No independent review: the author audited its own work.
- Memory grows with the number of unique rows.
- Comma separator only; fields up to 10 Mi characters.

That honesty is part of the point: what was not executed is
declared, not filled in.

## License

No license is granted for this demo: all rights reserved.
