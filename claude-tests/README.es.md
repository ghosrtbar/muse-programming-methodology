# Pruebas de Claude — CSV Inspector

[English](README.md)

Una prueba independiente de la metodología por otro agente: Claude
aplicó el proceso escrito a un programa nuevo que no había visto,
un inspector de CSV en Python (solo biblioteca estándar). Esta
carpeta es una presentación recortada de esa prueba: qué se
construyó, resultados medibles y limitaciones declaradas. La
metodología en sí no se detalla aquí.

## Qué se construyó

Una herramienta de consola que lee un CSV, informa de filas mal
formadas, filas duplicadas, campos vacíos y números inválidos, y da
estadísticas de las columnas numéricas.

## Resultados medibles

| | Resultado |
|---|---|
| Tamaño final | 139 líneas (primera versión: 128) |
| Pruebas | 11/11 en verde |
| Escala | 1.000.000 de filas en unos 4,8 s, 110 MiB |
| Hallazgos de revisión | 4 fallos reales en la primera versión, cada uno con una prueba que fallaba antes y pasa después |
| Salida conservada | idéntica en los 6 conjuntos de datos de desarrollo |

Los cuatro fallos: el informe se creaba con permisos restrictivos,
la salida podía reemplazar un destino especial (FIFO/dispositivo),
un campo muy largo rechazaba todo el archivo y los errores de CSV
no indicaban la línea.

## Limitaciones, declaradas en el propio informe

- Ejecutado en Python 3.12, no en el 3.13 pedido; sin probar en 3.14.
- Sin resultado de lint: el linter no estaba instalado y el informe
  lo dice en vez de inventarlo.
- Sin revisión independiente: el autor se auditó a sí mismo.
- La memoria crece con el número de filas únicas.
- Solo separador coma; campos de hasta 10 Mi caracteres.

Esa honestidad es parte del punto: lo no ejecutado se declara, no
se rellena.

## Licencia

No se concede licencia para esta demostración: todos los derechos
reservados.
