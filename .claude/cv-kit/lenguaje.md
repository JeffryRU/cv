# Lenguaje del CV — verbos, prohibidos y anglicismos

Referencia compartida. El CV está en **español de Perú**.

## 1. Voz y persona

Convención ya adoptada en `cv.yaml`, respétala:

- **Primera viñeta de un proyecto**: frase nominal que describe *qué es el
  proyecto*, sin verbo en primera persona.
  → "Plataforma web que genera Objetos Virtuales de Aprendizaje…"
- **Viñetas siguientes**: **verbo en pasado, primera persona del singular**, para
  dejar claro *qué hizo él*.
  → "Diseñé el *harness* de agentes…", "Automaticé el flujo con **n8n**…"

Esto separa el mérito colectivo del aporte individual, que es exactamente lo que
pregunta un entrevistador. En proyectos de equipo, decir el rol de forma
explícita ("me encargué de…") es preferible a exagerar.

## 2. Banco de verbos de acción (español, pasado, 1.ª persona)

| Categoría | Verbos |
|---|---|
| Construcción | Desarrollé, Implementé, Construí, Programé, Integré, Desplegué |
| Diseño y arquitectura | Diseñé, Modelé, Estructuré, Definí, Especifiqué, Arquitecté |
| Mejora | Optimicé, Refactoricé, Reduje, Aceleré, Simplifiqué, Estabilicé |
| Automatización | Automaticé, Orquesté, Instrumenté, Parametricé |
| Datos | Modelé, Indexé, Migré, Consolidé, Normalicé, Analicé |
| Calidad | Validé, Probé, Cubrí (con pruebas), Documenté, Auditté → **Audité** |
| Liderazgo / equipo | Coordiné, Lideré, Guié, Prioricé, Acordé, Capacité |
| Investigación | Evalué, Comparé, Medí, Caractericé, Fundamenté |

## 3. Prohibidos (débiles o vacíos)

Nunca empezar una viñeta con, ni incluir:

- "Fui responsable de", "Encargado de", "A cargo de"
- "Participé en", "Ayudé a", "Apoyé en", "Colaboré en" *(sin decir en qué)*
- "Diversas tareas", "entre otros", "y más", "etc."
- "Proyecto académico", "proyecto del curso", "trabajo universitario"
  *(el contexto ya lo dice; el descargo solo resta)*
- Adjetivos de autobombo sin evidencia: "proactivo", "dinámico", "apasionado",
  "sinergia", "mentalidad ganadora", "excelente comunicador"
- "Conocimientos básicos de X" → o lo sabes lo suficiente para defenderlo en
  entrevista y va sin adjetivo, o no va

## 4. Anglicismos: qué se traduce y qué no

**Se traducen** (verbos y palabras con equivalente natural):

| Evitar | Usar |
|---|---|
| deployar / deployment | desplegar / despliegue |
| testear / testing | probar / pruebas |
| feature | funcionalidad |
| performance | rendimiento |
| bug / fix | error / corrección |
| workflow | flujo de trabajo |
| skills | habilidades / competencias |
| background | experiencia previa / formación |
| tips | recomendaciones |
| mockup | maqueta |
| trackear | registrar / hacer seguimiento |
| setup | configuración |
| release | versión / entrega |

**No se traducen** — son nombres propios técnicos y además las palabras clave que
busca el ATS. Déjalos tal cual:

`backend`, `frontend`, `endpoint`, `framework`, `sprint`, `commit`, `pull
request`, `pipeline`, `RAG`, `prompt`, `harness`, `Scrum`, `Kanban`,
y todo nombre de producto o tecnología (`FastAPI`, `LangGraph`, `pgvector`…).

Cuando un término inglés sí aporta y no tiene traducción limpia, va en *cursiva*
la primera vez (`*harness*`), como ya se hace en `cv.yaml`.

## 5. Longitud y formato de viñeta

- **≤ 2 líneas renderizadas** (≈ 30–35 palabras con la tipografía actual).
- Una idea por viñeta. Si hay dos, son dos viñetas o se recorta la menos fuerte.
- **Negritas**: `**...**` solo en tecnologías o nombres propios que quieres que
  salten en el escaneo de 6 segundos. **Máximo 2–3 por viñeta.** Nunca en una
  frase entera ni en un verbo.
- Sin punto final en las viñetas (convención ya usada en `cv.yaml`); si una
  viñeta contiene varias frases, sí lleva puntuación interna.

## 6. Trampas de YAML al escribir viñetas

`cv.yaml` es YAML con Markdown dentro. Cuidado con:

- Una viñeta que **empieza con `[`** (por ejemplo un enlace Markdown) debe ir
  **entre comillas dobles**, o YAML la interpreta como lista.
- Los **dos puntos seguidos de espacio** (`: `) dentro de un texto sin comillas
  rompen el parseo → entrecomilla la cadena.
- El **asterisco simple** genera cursiva en Typst; para un asterisco literal hay
  que escaparlo.
- Los textos multilínea con `>` o sin comillas funcionan, pero si la línea
  empieza con `*`, `-`, `?` o `#`, entrecomilla.
- Tras cualquier edición: `rendercv render cv.yaml -o output` y revisar que no
  haya error de esquema.
