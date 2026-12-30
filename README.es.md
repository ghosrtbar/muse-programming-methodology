# Muse Programación — Edición Base

[English](README.md)

La edición base de una metodología de programación para un agente de
IA, para proyectos pequeños, en tres lenguajes. Cada repositorio
publica su paquete base en español e inglés, listo para descargar y
usar.

## Paquetes base

| Lenguaje | Repositorio | Resultado medido principal |
|---|---|---|
| [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology) | paquete base es/en | Analizador de gastos: 11/11 tests, 100.000 filas en 0,093 s mediana |
| [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology) | paquete base es/en | Analizador de logs: 10/10 tests, 100.000 líneas en 0,72–0,96 s; reportes Excel con fórmulas vivas verificadas en LibreOffice |
| [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology) | paquete base es/en | Renombrador seguro: 16 tests, 10.000 archivos en dry-run en 0,4 s, deshacer con diario |

## El problema

El código generado por IA suele funcionar en el camino feliz y fallar
en los bordes. Las «mejoras» posteriores también pueden cambiar en
silencio un resultado ya aprobado. Los tests verdes no evitan ninguno
de los dos fallos.

Con la edición base, cada proyecto de prueba conservó su primera
versión con huella, la revisión básica halló fallos reales en código
con tests verdes y la salida de ejemplo se verificó idéntica tras las
correcciones. Los límites están declarados; no se promete ningún
resultado.

## Base vs. edición completa

La base cubre construir, medir, una revisión básica y entregar con
límites declarados, para proyectos pequeños. La edición completa
agrega auditoría profunda con baterías de ataque, segunda ronda de
revisión en contexto fresco, validación independiente, módulos por
disparador para trabajo de mayor riesgo (pagos, multiusuario, tiempo
real, archivos grandes, búsqueda, mensajería, recuperación) y
criterios completos por fase. Esas partes no se detallan aquí.

## Licencia

No se concede licencia: todos los derechos reservados.
