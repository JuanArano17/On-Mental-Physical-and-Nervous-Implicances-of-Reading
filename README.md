# Lectura

Investigación sobre los efectos de la **lectura sostenida** en el cerebro, el cuerpo y el sistema nervioso.

La pregunta central no es qué pasa a los 30 minutos. Es **cómo cambian los efectos en función del tiempo** que se lleva leyendo: cuándo aparecen, cuándo saturan, cuándo se invierten por fatiga. La duración es la variable que hay que descubrir, no un número dado.

**Contrato del proyecto:** [`docs/superpowers/specs/2026-07-28-sustained-reading-design.md`](docs/superpowers/specs/2026-07-28-sustained-reading-design.md)

---

## Estado

| Fase | Estado |
|---|---|
| Andamiaje — spec, estructura, plantillas | ✅ hecho |
| Ola 1 — Scoping (qué investigar) | ✅ hecho |
| Checkpoint humano + consolidación | ✅ hecho |
| **Ola 2 — Búsqueda y verificación de fuentes** | ⬜ lista para lanzar |
| Ola 3 — Síntesis en mini-papers | ⬜ pendiente |

Aún no hay hallazgos: lo que existe es la agenda de investigación (8 briefs) y las reglas que gobiernan la Ola 2.

**Lo más importante que salió de la Ola 1:** cinco carriles concluyeron por separado que probablemente *no existe* literatura que mida qué cambia según cuánto tiempo llevas leyendo dentro de una misma sesión. Los estudios miden una vez al final de una sesión fija, o comparan soportes, o comparan personas. Ninguno recorre la curva. La decisión tomada en el checkpoint es **reportar ese hueco, no rellenarlo con estimaciones**.

Empieza por [`research/briefs/00-wave1-consolidation.md`](research/briefs/00-wave1-consolidation.md) — es vinculante para la Ola 2 y resume todo.

---

## Carriles

Siete dominios que se investigan en paralelo, uno por carril:

| ID | Carril |
|---|---|
| L1 | Neurocognición de la lectura sostenida |
| L2 | Atención y concentración en el tiempo — *dueño de la curva temporal* |
| L3 | Claridad mental vs. *fog* y fatiga cognitiva |
| L4 | Estado de ánimo y efectos afectivos |
| L5 | Abstracción y pensamiento de orden superior |
| L6 | Efectos fisiológicos y del sistema nervioso |
| L7 | Descubrimiento — *lo que no sabemos que no sabemos* |
| L8 | Memoria, consolidación y la ventana post-lectura |

**L7 ya cumplió su función** y no vuelve a correr: su trabajo era sacar a la luz lo que los otros seis carriles no podían anticipar. Su salida está repartida por la consolidación, y produjo L8.

**L8** es el único carril nuevo aprobado. Existe porque todos los demás paran el reloj cuando cierras el libro: nadie medía qué queda después. Incluye una posibilidad incómoda — que una lectura larga y fluida sea un *mal* evento de aprendizaje, porque la fluidez se siente como comprensión.

---

## Mapa del repo

```
docs/superpowers/specs/   el contrato: alcance, decisiones, convenciones
research/briefs/          Ola 1 — qué investigar (un archivo por carril)
research/sources/         Ola 2 — fuentes verificadas y hallazgos
research/papers/          Ola 3 — mini-papers finales (inglés, 1.000–1.800 palabras)
research/synthesis/       síntesis transversal, preguntas abiertas, glosario
references/               bibliografía maestra verificada, con DOI
templates/                estructura que rellenan los agentes en cada ola
```

---

## Cómo funciona

Tres olas de agentes en paralelo, con **revisión humana entre cada una**. Una ola no arranca hasta que se ha revisado la anterior.

1. **Scoping** — cada carril decide qué hay que investigar: preguntas, hipótesis, términos de búsqueda, obras candidatas. Sin búsqueda profunda todavía.
2. **Búsqueda** — se localizan las fuentes reales y **cada cita clave pasa verificación adversarial**: ¿existe?, ¿resuelve el DOI?, ¿dice lo que afirmamos? Lo que falla queda marcado `UNVERIFIED` y no puede sostener ninguna afirmación.
3. **Síntesis** — un mini-paper por carril, más una síntesis transversal y un crítico de completitud cuyo trabajo es encontrar lo que se nos escapó.

## Convenciones

- **Idioma:** entregables de investigación en **inglés**; documentos de proceso en español.
- **Citas:** claves `autor-año-palabra`, resueltas en `references/bibliography.md`.
- **Git:** un commit por ola — la trazabilidad de cómo evolucionó la investigación es parte del producto.
