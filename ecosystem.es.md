# El ecosistema beta — una muestra representativa

[English](ecosystem.md) · [Volver a la demostración](README.es.md)

Esto no es una sola skill. Es un ecosistema pequeño, actualmente en beta: varias piezas
con trabajos distintos, conectadas para que cada una cubra un fallo
que las demás no ven. Esta página muestra cómo está organizado y
para qué sirve cada parte. No muestra cómo funciona cada parte por
dentro, y el conocimiento completo no se publica aquí.

![Capas del ecosistema](assets/ecosystem.svg)

## Las capas

| Capa | Qué es | Para qué existe |
|---|---|---|
| Entorno del agente | Un agente de IA que puede leer archivos, ejecutar código y correr pruebas | Sin ejecución, el método se entiende pero su resultado no se puede demostrar |
| Núcleo de método | Cinco skills de apoyo que trabajan como una unidad | Cada una cubre una forma distinta de que el código salga mal; quitar una deja un punto ciego |
| Recursos de ejecución | Una plantilla de proyecto y scripts compartidos de comprobación | Para que cada proyecto nazca medible y no improvisado |
| Adaptadores de lenguaje | Un complemento especializado por lenguaje/versión: Rust, Python 3.13, Python 3.14 | El método no depende del lenguaje; las herramientas y las trampas sí |
| Evidencia | Muestras ejecutables e informes medidos | Afirmaciones comprobables en vez de promesas |

## Las cinco skills de apoyo, por función

| Pieza | Su trabajo en el ecosistema |
|---|---|
| Código mínimo | Mantiene la solución tan pequeña como el problema permite |
| Depuración sistemática | Busca causas en vez de tapar síntomas |
| Revisor que refuta | Intenta demostrar que el trabajo está mal antes de entregarlo |
| Simplificar sin cambiar | Quita peso conservando el resultado medido |
| Eficiencia | Gasta el esfuerzo donde cambia el resultado |

Ninguna pieza es adorno opcional: el revisor necesita algo medible
que refutar, la simplificación necesita un resultado que conservar
y la depuración necesita un caso mínimo sobre el que razonar. Por
eso viajan juntas en un paquete base y no como descargas separadas.

## Cómo se relacionan los paquetes

- **Paquete base** — el núcleo de método más los recursos de
  ejecución. Solo no es un producto: no tiene lenguaje al que
  aplicarse.
- **Complemento de lenguaje** — un adaptador (Rust, Python 3.13 o
  Python 3.14). Solo tampoco funciona: depende de la base.
- **Unidad mínima instalable** — base + un complemento + las
  herramientas del lenguaje, en un entorno de agente que ejecute.

## Organizado por función e idioma

Cada versión por lenguaje separa tres funciones: la metodología
explica, el proceso ejecuta y los criterios evalúan. Español e
inglés tienen cada uno su paquete autónomo; ninguno depende del
otro. Quitar la metodología o los criterios deja un paquete
usable; el proceso es la parte que se ejecuta.

## Lo que no va en ningún paquete

Hay dos cosas que no se pueden empaquetar: el criterio acumulado
construyendo y probando todo esto, y la memoria de lo intentado, lo
que falló y lo aprobado. Un agente nuevo con los paquetes parte del
método; no parte de esa experiencia. Esa diferencia es parte de lo
que es la beta.

## Verlo funcionando

Las tres demostraciones son la capa de evidencia, publicada:

- [Rust](https://github.com/ghosrtbar/muse-rust-programming-methodology)
- [Python 3.13](https://github.com/ghosrtbar/muse-python-313-programming-methodology)
- [Python 3.14](https://github.com/ghosrtbar/muse-python-314-programming-methodology)

El ecosistema en beta: próximamente.

## Licencia

No se concede licencia para esta muestra: todos los derechos
reservados.
