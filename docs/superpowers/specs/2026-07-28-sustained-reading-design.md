# Spec — Efectos de la lectura sostenida en cerebro, cuerpo y sistema nervioso

- **Fecha:** 2026-07-28
- **Estado:** aprobado, sin ejecutar
- **Contrato:** este documento es la fuente de verdad. Las decisiones aquí no se re-litigan durante la ejecución.

---

## 1. Pregunta de investigación

¿Qué le ocurre al cerebro, al cuerpo y al sistema nervioso durante y después de un periodo de lectura sostenida, y **cómo cambian esos efectos en función de la duración**?

El planteamiento inicial hablaba de "más de 30 minutos seguidos". **El 30 no es un umbral estricto**: fue una forma de decir "lectura prolongada". La duración se trata como una **variable a descubrir**, no como una constante dada. Parte del trabajo es averiguar qué dice la evidencia sobre *cuánto* tiempo importa: cuándo aparecen los efectos, cuándo saturan, cuándo se invierten por fatiga.

### Intereses declarados

1. Efecto de la concentración sostenida en el estado de ánimo, la capacidad mental y la claridad mental (frente al *fog*).
2. Concentración.
3. Capacidad de abstracción.
4. Capacidad de seguir pensamientos e hilos argumentales largos.
5. **Lo que no sabemos que no sabemos**: todo aquello que la lectura toca y que no anticipamos. Esto no es un extra — es un carril de investigación con nombre propio (L7).

---

## 2. Decisiones tomadas

| Decisión | Elección | Implicación |
|---|---|---|
| Idioma de los papers finales | **Inglés** | Alineado con las fuentes; interacción con el usuario en español |
| Rigor de fuentes | **Papers reales verificados** | Cada cita clave necesita DOI/URL que resuelva + verificación adversarial |
| Tratamiento de la duración | **Variable a descubrir** | La curva temporal es un eje central, no un parámetro fijo |
| Formato | **Markdown** | Versionable, diffs legibles, editable por agentes |
| Orquestación | **Pipeline de 3 olas, un carril por dominio** | Checkpoint humano entre olas |

---

## 3. Carriles de investigación

| ID | Carril | Alcance |
|---|---|---|
| **L1** | Neurocognición de la lectura sostenida | Redes y sistemas cerebrales implicados; cómo evolucionan durante lectura prolongada |
| **L2** | Atención y concentración en el tiempo | Vigilancia, decremento atencional, *mind-wandering*. **Carril dueño de la curva temporal** |
| **L3** | Claridad mental vs. *fog* / fatiga cognitiva | Carga cognitiva, fatiga mental, recuperación |
| **L4** | Estado de ánimo y efectos afectivos | Regulación emocional, estrés, estados de *flow* |
| **L5** | Abstracción y pensamiento de orden superior | *Deep reading*, inferencia, seguimiento de argumentos largos |
| **L6** | Efectos fisiológicos y del sistema nervioso | Autonómico (HRV), sistema visual/ocular, postura, papel vs. pantalla |
| **L7** | Descubrimiento (*lo que no sé que no sé*) | Carril de Ola 1 cuya única misión es sacar a la luz temas no anticipados. **Puede generar carriles nuevos antes de la Ola 2** |

L2 es el dueño explícito de la pregunta "¿cuánto tiempo importa?". Los demás carriles reportan efectos dependientes de duración hacia L2.

---

## 4. Las tres olas

### Ola 1 — Scoping / Agenda
Un agente por carril. Sin búsqueda web profunda: el objetivo es **decidir qué investigar**, no investigarlo.

- **Salida:** `research/briefs/<lane>.md` según `templates/research-brief.md`
- **Contenido:** preguntas clave, hipótesis, términos de búsqueda, autores y obras seminales candidatas, subtemas
- **L7** propone carriles nuevos con justificación
- **Checkpoint:** el humano revisa y consolida. Los carriles nuevos de L7 se aprueban o descartan aquí. **La Ola 2 no arranca sin esto.**

### Ola 2 — Búsqueda y análisis
Fan-out por carril, con búsqueda web. Encuentra fuentes reales, extrae hallazgos y **verifica**.

- **Salida:** `research/sources/<lane>.md` según `templates/source-note.md`
- **Verificación adversarial obligatoria** por cada cita clave, tres comprobaciones:
  1. ¿El paper existe?
  2. ¿El DOI o URL resuelve?
  3. ¿El hallazgo dice realmente lo que afirmamos que dice?
- Una cita que falle cualquiera de las tres se marca `UNVERIFIED` y **no puede sostener una afirmación** en la Ola 3
- **Checkpoint:** revisión humana de cobertura y de citas no verificadas

### Ola 3 — Síntesis
Un agente por carril, más dos transversales.

- **Salida por carril:** `research/papers/<lane>.md` según `templates/mini-paper.md`
- **Extensión:** 1.000–1.800 palabras. Ni tesis ni resumen de tres líneas
- **Idioma:** inglés
- **Agente de síntesis transversal** → `research/synthesis/cross-cutting.md`: conecta hallazgos entre carriles y resuelve la pregunta de la curva temporal
- **Crítico de completitud** → `research/synthesis/open-questions.md`: qué falta, qué modalidad de búsqueda no se corrió, qué cita quedó sin verificar

---

## 5. Estructura del repo

```
Lectura/
├── CLAUDE.md
├── README.md                      # mapa del repo + estado de la investigación
├── docs/superpowers/specs/
│   └── 2026-07-28-sustained-reading-design.md
├── research/
│   ├── briefs/                    # Ola 1: <lane>.md
│   ├── sources/                   # Ola 2: <lane>.md
│   ├── papers/                    # Ola 3: <lane>.md (inglés)
│   └── synthesis/
│       ├── cross-cutting.md
│       ├── open-questions.md
│       └── glossary.md
├── references/
│   └── bibliography.md            # bibliografía maestra verificada, deduplicada
└── templates/
    ├── research-brief.md
    ├── source-note.md
    └── mini-paper.md
```

Una carpeta por ola, un archivo por carril. Deliberadamente plano.

---

## 6. Convenciones

- **Nombres de archivo:** `l1-neurocognition.md`, `l2-attention-over-time.md`, etc. Prefijo de carril siempre.
- **Citas:** claves cortas `autor-año-palabra` (ej. `wolf-2018-proust`), resueltas en `references/bibliography.md` con DOI o URL.
- **Estados de verificación:** `VERIFIED` · `UNVERIFIED` · `DISPUTED`. Explícitos en las notas de fuentes.
- **Git:** un commit por ola. La trazabilidad de cómo evolucionó la investigación es parte del producto.
- **Idioma:** entregables de investigación (`briefs`, `sources`, `papers`, `synthesis`, `references`) en inglés. Documentos de proceso (este spec, `README.md`) en español.

---

## 7. Fuera de alcance

- Recomendaciones prácticas de "cómo leer mejor" — esto es descriptivo, no prescriptivo.
- Adquisición de la lectura en la infancia, dislexia y alfabetización, salvo que L7 lo saque como relevante.
- Experimentos propios o recolección de datos. Solo síntesis de literatura existente.

---

## 8. Estado de ejecución

| Ola | Estado |
|---|---|
| Andamiaje (este spec + estructura) | ✅ hecho |
| Ola 1 — Scoping | ⬜ pendiente |
| Ola 2 — Búsqueda y verificación | ⬜ pendiente |
| Ola 3 — Síntesis | ⬜ pendiente |
