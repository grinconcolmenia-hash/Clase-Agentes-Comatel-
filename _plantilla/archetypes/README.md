# Recetario de arquetipos de slide — clases COLMEN IA

Cada archivo `NN-<slug>.html` es un **snippet copiable**: una `<section>` lista para
pegar dentro de `<deck-stage>` y adaptar al contenido de la clase. Todos asumen que el
deck enlaza `../../_plantilla/colors_and_type.css` y `../../_plantilla/class-system.css`.

**Cómo se usa:** en el *guion visual por slide* (paso 2 del flujo, ver CLAUDE.md), cada
slide de la clase se mapea a uno de estos arquetipos según el mensaje que comunica. Luego
se copia el snippet y se reemplaza el contenido. La referencia canónica completa (con todo
el detalle) siempre es `clases/comatel/clase1.html`.

**Regla de oro visual:** si una slide se ve plana, "como otra" o muy de texto, está mal.
Cada slide debe tener UN elemento visual que la diferencie y comunique su mensaje.

## Catálogo

| # | Archivo | Para qué sirve | Fondo típico |
|---|---|---|---|
| 01 | `01-portada.html` | Apertura del curso/clase: recorte hero + título Anta gigante | oscuro |
| 02 | `02-cronograma-modulos.html` | Mapa del curso: cards numeradas de módulos + strip resumen | claro |
| 03 | `03-divisor-seccion.html` | Quiebre temático ("Módulo 01") con título y keyword neón | oscuro |
| 04 | `04-concepto-imagen.html` | Explicar un concepto con imagen hero al lado + chips | claro |
| 05 | `05-grid-capacidades.html` | Listar/comparar opciones equivalentes (1 card puede ir dark) | claro |
| 06 | `06-comparacion-2col.html` | Dos mundos contrastados (ej. nube vs local) con glow | claro |
| 07 | `07-pasos-instalacion.html` | Setup: cards con barra gradient + pasos numerados | oscuro dramático |
| 08 | `08-numero-gigante.html` | Divisor de ejercicio o dato impactante (220px Anta) | oscuro |
| 09 | `09-flowchart-svg.html` | Un proceso/decisión como diagrama SVG (nodes, rombo, loop) | claro |
| 10 | `10-anatomia-cards.html` | Descomponer algo en N componentes (cards ghost-num + icon) | claro |
| 11 | `11-flip-card.html` | Contraste interactivo mal vs bien (clic para voltear) | claro |
| 12 | `12-ejercicio-3fases.html` | Práctica paso a paso: cards conectadas por flechas | claro |
| 13 | `13-config-pies-manos.html` | Anatomía del agente: conectores (pies) + skills (manos) | claro |
| 14 | `14-bullet-imagen.html` | Objetivos/puntos con bullets + visual hero al lado | claro |
| 15 | `15-mockup-email.html` | Ejercicio jugable: escenario + interfaz de correo realista | mixto |
| 16 | `16-contacto-cierre.html` | Cierre: tarjeta glassy con contacto | oscuro |

## Lenguaje visual común (mantener coherencia entre slides)

- **Fondos:** foto-hero full-bleed generados con Higgsfield. Claros para contenido, oscuros
  para portada/divisores/cierre. Guardar en `clases/<cliente>/assets/`.
- **Firma:** `.eyebrow-chip` (pill borde verde neón + punto que brilla).
- **Titulares:** Anta mayúsculas, palabra clave en verde neón (`<span style="color:var(--green)">`).
- **Íconos:** línea stroke 2px (Feather/Lucide), inline SVG, mismo set en todo el deck.
- **Acentos:** verde neón `#12f280` (héroe), verde profundo `#09562c`, azul `#0f3bfe`.
- **Cards:** radio 18–24px, sombra suave; ghost-num para numerales; glass sobre oscuro.
- **Interactividad:** flip cards y mockups jugables son parte del valor — la clase se dicta en vivo.
