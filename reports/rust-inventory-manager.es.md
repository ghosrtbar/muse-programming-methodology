# Gestor de inventario en Rust — informe

[English](rust-inventory-manager.md) · [Volver a la demo](../README.es.md)

Muestra en Rust, solo biblioteca estándar, cero dependencias:
productos con ID, nombre, precio y cantidad, entradas y salidas
con historial de movimientos, búsqueda por ID o nombre y datos en
un archivo JSON. Sin IDs duplicados, sin cantidades negativas y
sin salidas mayores que el stock.

## Cifras

| Momento | Líneas | Tests | Resultado |
|---|---:|---:|---|
| Primera versión | — | 9/9 | salida de demo de referencia registrada |
| Versión final | 996 + 74 de integración | 10/10 | misma salida de demo |

La revisión encontró 10 grupos de fallos reales en código cuyos
tests ya estaban en verde, incluidos dos de seguridad, corregidos
con tests de regresión y sin cambiar la salida de demo.

Con 10 000 productos y 10 000 movimientos: listar en ~37 ms y
~12,5 MiB de memoria; una optimización medida bajó la carga de
~102 ms a ~35 ms con la misma salida.

Nota honesta: la primera versión no se conservó, así que no hay
comparación directa de código antes/después; y una validación
independiente sigue pendiente antes de afirmar solidez.

## Límites conocidos

- La búsqueda por nombre no normaliza acentos.
- Cada cambio reescribe el archivo JSON completo.
- El historial guarda el instante en segundos, sin zona horaria.

El código ejecutable está en la
[demo de Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology).
