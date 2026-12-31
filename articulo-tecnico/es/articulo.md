# Artículo técnico: edición base para agentes de IA en proyectos pequeños

Edición Base 1.0.1 (2026-12-31). Licencia: gratis para usar, no es código abierto — ver `../../LICENSE.es.md`.

> Autoría y declaración: proyecto propio de ghostbar, asistido por Shadow,
> una IA Muse (Muse Spark). La edición base es gratis para usar (no es código abierto); la edición
> completa sigue en beta, no está incluida en este repositorio ni disponible
> públicamente, y no tiene fecha ni precio anunciados.

## El problema

Un agente de IA puede entregar un programa pequeño con los tests en verde y
aun así fallar con la primera entrada rara: un BOM, un monto `NaN`, una fecha
imposible o dos archivos que quieren el mismo nombre. La edición base existe
para ese tramo: proyectos pequeños, de un solo propósito y un solo usuario,
en local, con Rust, Python 3.13 y Python 3.14.

## Qué hace la base, en alto nivel

La base ordena el trabajo en construir, medir, hacer una revisión básica de
casos de entrada y entregar con límites declarados. Conserva la primera
versión con su huella para comprobar que las correcciones no rompen el
resultado ya bueno. No es un instalador ni un servicio: es un paquete de
documentos que se entrega al agente, sin cuenta ni clave API.

## Resultados medidos

| Proyecto de prueba | Verificación | Medición |
|---|---|---|
| Rust — gastos CSV | 11/11 tests, clippy limpio | 100.000 filas en 0,093 s de mediana |
| Python 3.13 — gastos, logs y Excel | 9/9, 10/10 y 15/15 tests | 100.000 filas/líneas medidas; fórmulas Excel verificadas en LibreOffice |
| Python 3.14 — gastos y renombrador | 15/15 y 16 tests | 100.000 filas y 10.000 archivos medidos |

En los tres lenguajes la revisión básica encontró fallos reales aunque los tests ya pasaban: desbordamientos, `NaN`/`Infinity`, fechas imposibles, inyección de fórmulas y una sobrescritura por destinos duplicados, entre otros. Esa es la evidencia central: tests verdes no bastan, ni siquiera en un proyecto pequeño.

## Ventajas y compensaciones

Frente a pedir código sin método, la base deja evidencia: tests, medición,
huella y límites escritos. Frente a un proceso completo, es deliberadamente
más ligera y rápida, a cambio de cubrir menos: revisión básica, no auditoría
profunda ni validación independiente. Esa compensación es el punto: para un
script local sería desproporcionado cargar todo el proceso, y para pagos o
multiusuario la base se queda corta a propósito.

## Límites

- No cubre pagos, multiusuario, tiempo real, datos sensibles, exposición
  pública ni sistemas críticos de archivos, búsqueda, mensajería o
  recuperación. Si aparece algo de eso, toca escalar de edición.
- Formatos estrictos, una moneda implícita en los ejemplos de gastos y memoria según la implementación. Las mediciones son de proyectos concretos en una máquina concreta; no prometen el mismo resultado en otro proyecto o equipo.
- Los resultados son de estos proyectos y esta máquina; no hay promesa de
  resultado para otro proyecto.
- No se promete soporte individual ni plazos de corrección. Las mejoras
  llegan desde el feedback de quienes la prueban, por GitHub Issues, sin
  datos personales ni credenciales.

## Uso

La base se puede descargar y usar en proyectos propios, incluso comerciales,
y copiar o adaptar para uso propio, sin vender ni redistribuir el paquete en
sí ni presentarlo como obra propia, y sin garantía. La edición completa, en
beta, queda fuera de estos términos.

## Conclusión

La base no promete que el agente acierte siempre; promete algo comprobable:
que el resultado se mide, que los bordes obvios se revisan aunque los tests
pasen y que lo no comprobado se declara. En las pruebas, eso bastó para
encontrar y corregir fallos reales antes de entregar.
