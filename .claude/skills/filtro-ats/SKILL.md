---
name: filtro-ats
description: >-
  Analiza una convocatoria concreta (texto pegado, URL o PDF) contra cv.yaml y
  devuelve la tabla de brecha de palabras clave, el veredicto de encaje y las
  ediciones exactas al YAML — verificando lo que ve el parser en output/*.md.
  Úsala cuando el usuario pegue una oferta de prácticas o de trabajo, pregunte si
  su CV pasa el filtro ATS, si le conviene postular, o qué palabras clave le
  faltan.
---

# Filtro ATS — ingeniería de palabras clave contra una convocatoria real

Lee primero `.claude/cv-kit/estandares-cv.md` (sección "Cómo funciona de verdad
un ATS en 2026") y `.claude/cv-kit/perfil.md`.

**Regla que no se negocia:** nunca añadas una palabra clave que el usuario no
pueda defender en una entrevista técnica. Pasar el filtro para reprobar la
entrevista no es ganar nada, y el relleno de palabras clave hoy **penaliza** en
las plataformas grandes.

## Paso 1 — Obtener la oferta

- Si pega el texto: úsalo tal cual.
- Si pega una URL: intenta `WebFetch`. Si el portal bloquea (LinkedIn, Bumeran y
  Computrabajo suelen bloquear), pídele que copie el texto de la descripción.
- Si es un PDF o una captura: léelo con `Read`.

Extrae y confirma en una línea: **empresa, puesto, modalidad (presencial /
híbrido / remoto), ubicación, tipo (práctica preprofesional / profesional /
junior) y fecha límite** si aparece.

## Paso 2 — Descomponer la oferta

Clasifica lo que pide en tres grupos y sé explícito con el ruido:

| Grupo | Qué incluye |
|---|---|
| **Bloqueantes** | Requisitos duros: ciclo o egreso, disponibilidad horaria, ubicación, carta de la universidad, idioma, años de experiencia |
| **Imprescindibles** | Tecnologías y competencias que se repiten o están en el título del puesto |
| **Deseables** | "Es un plus", "valoramos", herramientas secundarias |
| **Ruido** | Relleno corporativo sin contenido evaluable ("actitud proactiva", "ganas de aprender") |

Saca **10–15 palabras clave** de los dos grupos del medio, usando **el término
literal de la oferta** (si dice "Node.js", no lo generalices a "JavaScript").

## Paso 3 — Ver lo que ve el ATS

El Markdown que genera RenderCV es la mejor aproximación al texto plano que
extrae un parser:

```bash
rendercv render cv.yaml -o output && cat output/*.md
```

Compara las palabras clave contra **ese texto**, no contra `cv.yaml`. Si algo se
pierde en el render, el ATS también lo pierde.

## Paso 4 — Tabla de brecha

| Palabra clave | Grupo | Estado | Dónde aparece / qué falta |
|---|---|---|---|
| FastAPI | Imprescindible | ✅ literal | Perfil, proyecto GenOVA |
| CI/CD | Imprescindible | 🟡 sinónimo | Dice "integración continua"; añadir la sigla una vez |
| Kubernetes | Deseable | ❌ ausente | **No lo tiene** → no se añade |

Estados: `✅ literal` · `🟡 sinónimo o implícito` · `❌ ausente`.

Para cada `❌`, decide con el usuario **una** de tres:

1. **Sí lo tiene pero no está escrito** → hay que añadirlo con contexto real.
2. **Lo tiene equivalente** → nombrar la tecnología equivalente y, si aplica, la
   sigla de la oferta ("integración continua (CI/CD) con GitHub Actions").
3. **No lo tiene** → no se añade. Se anota como brecha de aprendizaje y, si son
   muchas imprescindibles, entra en el veredicto.

Para los `🟡`, la corrección típica es **una sola inserción del término literal**
en un sitio donde ya hay contexto, no una línea nueva.

## Paso 5 — Ediciones concretas al YAML

Propón cambios ubicados y mínimos, con esta prioridad:

1. **Perfil** — reescríbelo apuntando al puesto: 2–3 frases con las 3–4 palabras
   clave imprescindibles integradas de forma natural.
2. **Habilidades técnicas** — reordena para que lo que pide la oferta salga
   primero dentro de cada `details`. Reordenar es gratis y muy efectivo.
3. **Orden de proyectos** — sube el proyecto más cercano a la vacante.
4. **Viñetas** — inserta el término literal en la viñeta donde ya se hace ese
   trabajo. Si hay que reescribirla, pasa por `/redaccion-elite`.

Muestra cada cambio como *antes → después* y espera aprobación antes de editar
`cv.yaml`. Distribuye: cada palabra clave importante, **2–3 veces en contextos
distintos**, nunca amontonada.

## Paso 6 — Veredicto de encaje

Cierra con un bloque corto y honesto:

- **Bloqueantes**: cumplidos / no cumplidos (nómbralos).
- **Cobertura de imprescindibles**: `n/m`.
- **Recomendación**: postular / postular mencionando la brecha en el mensaje /
  no vale la pena y por qué.
- **La pregunta de entrevista que le van a hacer seguro** según la oferta.

Si faltan bloqueantes reales (por ejemplo pide egresado y él egresa en diciembre
de 2026), dilo directamente en lugar de maquillar el CV. Muchas convocatorias
peruanas de prácticas preprofesionales exigen **matrícula vigente y carta de
presentación de la universidad**: verifícalo y menciónalo.

## Paso 7 — Verificar

Tras editar: `rendercv render cv.yaml -o output`, comprobar que sigue en **una
página** (un solo `_1.png` en `output/`) y pasar `/auditar-cv`.

Si el CV adaptado es solo para esta convocatoria, no pises `cv.yaml`: usa
`/postular`, que genera una variante en `postulaciones/`.
