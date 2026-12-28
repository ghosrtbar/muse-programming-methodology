# Task manager (Rust) — report

[Español](rust-task-manager.es.md)

Rust sample, standard library only, zero dependencies.

## Usage

```
./gestor-tareas [--archivo RUTA] agregar "título" [--prioridad baja|media|alta]
./gestor-tareas [--archivo RUTA] listar
./gestor-tareas [--archivo RUTA] editar ID ["nuevo título"] [--prioridad P]
./gestor-tareas [--archivo RUTA] completar ID
./gestor-tareas [--archivo RUTA] eliminar ID
./gestor-tareas ayuda
```

It uses `tareas.json` in the current directory by default. Titles
may be 1 to 200 characters.

## Figures

| Moment | Lines | Tests | Result |
|---|---:|---:|---|
| First version | 444 | 4/4 | reference demo recorded |
| After review | 529 | 4/4 | same demo output; 20 parallel adds with no loss |
| Adjusted version | 522 | 4/4 | same demo output |
| Later recovery improvement | 547 | 5/5 | same demo output |

Additional evidence: concurrency of 5 rounds × 20 processes with no
loss (21/21 tasks in every round), automatic recovery after the
lock owner's death in 0.002 s, and a corrupt JSON file rejected
without being overwritten.

## Known limits

- On network filesystems, inter-process locking may not exclude
  across machines.
- Deleting the highest-id task and adding another reuses that id.
- Persistence through a power cut is not fully guaranteed.
