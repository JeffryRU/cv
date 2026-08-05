# Notas — Sevenward Technology · Practicante de Desarrollo de Software (Remoto)

Análisis del 2026-08-03. Oferta completa en [`oferta.md`](oferta.md).

## Veredicto: 9/10 — postular

**Bloqueantes: 3/3 cumplidos.**

| Requisito duro | Estado |
|---|---|
| "Estudiante o egresado" | ✅ Estudiante de X ciclo. No exige ciclo mínimo |
| Carrera: Sistemas, Software, Computación e Informática o afines | ✅ Ingeniería de Computación y Sistemas |
| Modalidad remota | ✅ Compatible desde Trujillo |

**Imprescindibles: 8/8 cubiertos.** No hay ninguna tecnología pedida que no tenga.

De hecho está **por encima del puesto**: la oferta pide "interés o nociones en
herramientas de IA aplicadas al desarrollo de software" y él tiene un harness de
agentes funcionando en un repositorio público. Piden JavaScript/HTML5/CSS3 a
nivel "básico/intermedio" y él trabaja con Angular 22 y TypeScript.

## Brecha de palabras clave

Verificada contra `output/*.md` (lo que ve el parser), no contra el YAML.

| Palabra clave | Grupo | Antes | Ahora |
|---|---|---|---|
| JavaScript | Imprescindible | ✅ literal | ✅ |
| **HTML5** | Imprescindible | ❌ decía "HTML/CSS" | ✅ literal |
| **CSS3** | Imprescindible | ❌ decía "HTML/CSS" | ✅ literal |
| Git | Imprescindible | ✅ literal | ✅ |
| GitHub | Imprescindible | ✅ literal | ✅ |
| SQL | Imprescindible | ✅ literal | ✅ |
| **APIs REST** | Imprescindible | 🟡 decía "endpoints REST" | ✅ literal |
| **Inteligencia artificial** | Imprescindible | 🟡 solo "IA" | ✅ literal |
| **Bases de datos** | Imprescindible | 🟡 solo los motores | ✅ literal |
| Aplicaciones web | Función | ✅ literal | ✅ |
| Buenas prácticas de código | Función | ✅ vía SDD, pruebas, CI | ✅ |

Ninguna palabra clave se añadió sin respaldo: las cinco corregidas ya existían en
el CV con otra forma de decirlo.

## Qué cambió respecto al maestro

1. **Perfil reapuntado.** Fuera SCORM y LMS (irrelevantes aquí); dentro APIs REST,
   bases de datos SQL e inteligencia artificial aplicada al flujo de desarrollo,
   que es literalmente el gancho del aviso.
2. **Lenguajes reordenados**: JavaScript primero (es el requisito nº 1 del aviso),
   y `HTML/CSS` pasa a `HTML5/CSS3` con las versiones que pide.
3. **"Datos e IA" → "Bases de datos e IA"**, para que la frase exacta aparezca.
4. **DevOps reordenado**: Git y GitHub Actions primero.
5. Orden de proyectos sin tocar: GenOVA ya encabezaba y es el más relevante.

## Riesgos a tener presentes

- **Pago no declarado** ("a convenir"). Es lo primero que hay que preguntar.
- **La oferta acepta también egresados**, así que compite con gente que puede dar
  jornada completa. Su ventaja es técnica, no de disponibilidad.
- **La URL dice "huaral" pero el aviso dice Lima y remoto.** Confirmar que el
  remoto es real y no híbrido encubierto.
- La descripción guardada se corta en "Beneficios:". Abrir la URL antes de
  postular y comprobar que sigue vigente (tenía 6 días al capturarla).

## Preguntas de entrevista que se deducen del aviso

1. **"¿Cómo usas herramientas de IA en tu desarrollo?"** — es el gancho del aviso
   y su mejor carta. Debe contar el harness de GenOVA en dos minutos y sin jerga:
   qué problema resolvía, qué hace un agente revisor, por qué no se cierra nada
   sin especificación aprobada. Que no se convierta en una charla de LangGraph.
2. **"Cuéntame cómo consumes una API REST desde el frontend."** — pedirán manejo
   de errores, estados de carga y autenticación. Tiene el caso de Angular + JWT
   y SSE en GenOVA.
3. **"¿Cuántas horas a la semana puedes dedicar?"** — está en último ciclo y con
   tesis en curso. Conviene llegar con una respuesta concreta y sostenible en
   lugar de improvisar.
