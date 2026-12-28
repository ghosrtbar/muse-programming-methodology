# Static site generator (Python) — report

[Español](python-static-site.es.md)

Python sample, standard library only, zero dependencies.

## Usage

```bash
uv run --python 3.13 python sitio.py construir ejemplo/contenido salida
uv run --python 3.13 python sitio.py construir contenido salida --estricto
```

Converts a Markdown subset to HTML, applies an optional template,
detects broken internal links and rebuilds only what changed.
Hidden files are not published.

## Figures

| Moment | Lines | Tests | Result |
|---|---:|---:|---|
| First version | 434 | 7/7 | example output recorded |
| Final version | 626 | 14/14 | same example output on 3.13 and 3.14 |

Measured scale with 10,001 pages and 10,000 broken links detected:

- Full build: 6.14 s and 58.4 MiB of memory.
- No changes: 0 pages rebuilt in 1.99 s.
- Changing one page body: 1 rebuilt in 2.31 s.
- Changing one page title: 201 rebuilt in 2.43 s.
- Deleting a 200-page section: 200 outputs removed in 2.08 s.
- Interrupted mid-write: no empty HTML; repeating completed the
  build.

## Limits

- Markdown is a subset: no tables or embedded HTML.
- If the incremental-build record is lost, outputs of deleted
  pages may remain.
- A power cut can lose the last writes, though it leaves no
  half-written pages.
- Hidden files are not published, even legitimate ones.
