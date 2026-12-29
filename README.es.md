# Muse Programming Methodology — Demostración

[English](README.md)

Metodología de trabajo para un agente de IA que programa. Este
repositorio central reúne las tres versiones de demostración y sus
resultados medibles. La beta no está incluida.

![Resumen del proceso](assets/process-overview.svg)

## Más que una skill: un ecosistema beta

La metodología son varias piezas conectadas, no un solo archivo.
Mira [cómo está organizado el ecosistema beta](ecosystem.es.md) — capas,
para qué sirve cada parte y cómo dependen los paquetes entre sí.

## El problema

El código generado por IA suele funcionar en el caso feliz y fallar
en las fronteras. Cada «mejora» posterior puede cambiar en silencio
un resultado ya aprobado. Que los tests estén en verde no evita
ninguna de las dos cosas.

## Las tres demostraciones

| Versión | Muestras | Resultado principal |
|---|---|---|
| [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology) | gestor de tareas, analizador de logs, gestor de inventario | 2 M de líneas en 0,35 s con 11 MiB; en inventario la revisión halló 10 grupos de fallos reales en código con tests en verde, misma salida tras corregir |
| [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology) | gestor de tareas, generador de sitios | 10.001 páginas en 6,14 s; 0 reconstruidas sin cambios |
| [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology) | gestor de tareas, generador de sitios | misma salida que 3.13, verificada en ambas |

En todos los casos la revisión encontró fallos reales en código con
tests ya en verde, y el resultado medido se conservó.

## Informes

- Gestor de tareas Rust: [English](reports/rust-task-manager.md) · [Español](reports/rust-task-manager.es.md)
- Analizador de logs Rust: [English](reports/rust-log-analyzer.md) · [Español](reports/rust-log-analyzer.es.md)
- Gestor de inventario Rust: [English](reports/rust-inventory-manager.md) · [Español](reports/rust-inventory-manager.es.md)
- Gestor de tareas Python: [English](reports/python-task-manager.md) · [Español](reports/python-task-manager.es.md)
- Generador de sitios Python: [English](reports/python-static-site.md) · [Español](reports/python-static-site.es.md)

## Probado por otro agente

El proceso escrito también lo aplicó Claude, otro agente, a un
programa nuevo: [pruebas de Claude](claude-tests/README.es.md) — un
inspector de CSV con 11/11 pruebas, 1.000.000 de filas medidas, 4
fallos reales hallados y corregidos, y sus limitaciones declaradas
en el propio informe.

## Limitaciones, con honestidad

- La revisión no sustituye fuzzing, revisión humana ni pruebas en
  el entorno real.
- Aplicar el proceso entero a un programa trivial puede ser
  sobrecoste.
- Comparar resultados exige salida determinista o comparable.
- No garantiza rendimiento ni ausencia de fallos.

## Demostración frente a la beta

Estas demostraciones muestran el problema, los resultados y
muestras ejecutables. La beta contiene la metodología. Está organizada por función —la metodología explica, el proceso ejecuta, los criterios evalúan— con paquetes separados y autónomos por idioma. No se detalla aquí y seguirá expandiéndose.

La beta: próximamente.

## Licencia

No se concede licencia para esta demostración: todos los derechos
reservados.
