# Task manager (Python) — report

[Español](python-task-manager.es.md)

Python sample, standard library only, zero dependencies:
`agregar/listar/editar/completar/eliminar/ayuda`, `--archivo RUTA`
and `--prioridad baja|media|alta`. Titles may be 1 to 200
characters.

## Figures and evidence

- 221 lines of program and 68 of tests.
- Tests: 5/5 on Python 3.13 and 5/5 on Python 3.14.
- The same demo produced the same output on both versions.
- Concurrency: 20 processes × 5 rounds, 21/21 tasks with no loss
  in every round.
- Corrupt JSON: clear error and the file left intact.
- Automatic recovery after the lock owner's death: 0.06 s.

## Limits

- The inter-process locking used is Unix; Windows would need
  another route.
- On network filesystems it may not exclude across machines.
- Deleting the highest-id task and adding another reuses that id.
