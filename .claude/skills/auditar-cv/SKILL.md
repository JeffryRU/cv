---
name: auditar-cv
description: >-
  Auditoría final del CV antes de enviarlo: renderiza cv.yaml, verifica que quepa
  en una página, comprueba que todos los repositorios enlazados sean públicos,
  revisa densidad de texto, negritas, ortografía, compatibilidad ATS y las
  convenciones del mercado peruano, y entrega un informe por severidad. Úsala
  antes de postular, antes de hacer commit del PDF, o cuando el usuario pregunte
  si su CV está listo o por qué no cabe en una página.
---

# Auditar CV — control de calidad final

Lee primero `.claude/cv-kit/estandares-cv.md` (checklist completa y reglas del
mercado peruano). Esta skill **verifica ejecutando**, no opinando: cada hallazgo
debe salir de un comando o de una lectura del archivo.

## Paso 1 — Renderizar y contar páginas

```bash
rendercv render cv.yaml -o output
```

RenderCV genera un PNG por página. Contar los PNG es contar las páginas:

```bash
ls output/*_[0-9].png
```

Más de un `_N.png` → **bloqueante**: no cabe en una página. En ese caso, recorta
en este orden (lo primero que menos duele):

1. La viñeta más débil de la experiencia más antigua.
2. Detalles de tecnología que ya aparecen en la línea `summary` del proyecto.
3. Palabras de relleno dentro de viñetas largas (suele bastar con quitar 3–4
   palabras para que una viñeta baje de 3 a 2 líneas).
4. Ajustes de diseño: `line_spacing`, `font_size.body`, `space_between_regular_entries`,
   márgenes. **Último recurso** y sin bajar `body` de ~9pt: por debajo se vuelve
   incómodo de leer en papel. Consulta la skill `rendercv` para los campos.

Nunca resuelvas el exceso borrando una sección entera sin avisar.

## Paso 2 — Leer lo que ve el ATS

```bash
cat output/*.md
```

Verifica sobre ese texto: aparecen todas las secciones, los nombres de las
tecnologías se leen completos, las fechas son legibles, no hay caracteres rotos
y el orden tiene sentido leído en plano.

## Paso 3 — Verificar los enlaces (el fallo más caro)

Un enlace a repositorio **privado** es un 404 para el reclutador. Extrae todas
las URL de GitHub de `cv.yaml` y comprueba la visibilidad de cada una:

```bash
gh api repos/OWNER/REPO --jq '"\(.full_name): \(.visibility)"'
```

Para organizaciones enlazadas (`gh api orgs/NOMBRE`) verifica que tengan al menos
un repositorio público visible; si no, el enlace no muestra nada útil.

Cualquier enlace privado o roto es **bloqueante**. Opciones: hacer público el
repositorio, enlazar otro, o dejar el proyecto sin enlace.

Comprueba también que el perfil de LinkedIn del YAML resuelva y que el usuario de
GitHub sea el correcto:

```bash
gh api users/JeffryRU --jq '{login, name, public_repos}'
```

## Paso 4 — Checklist ejecutada

Recorre la checklist de `.claude/cv-kit/estandares-cv.md` y clasifica cada
hallazgo:

- **Bloqueante** — no se envía así: más de una página, enlace privado o roto,
  dato no defendible, foto/DNI/edad/estado civil, error de ortografía o tilde,
  fechas inconsistentes o solapadas sin explicación.
- **Recomendado** — resta puntos: viñetas de 3+ líneas, más de 4 enlaces en la
  cabecera, exceso de negritas, perfil de más de 3 frases, jerga interna de la
  universidad, orden de secciones que entierra lo mejor.
- **Opcional** — preferencia de estilo.

Revisión de ortografía y tildes: léelo tú, palabra por palabra, sobre
`output/*.md`. Presta atención a los errores típicos en CV técnicos en español:
tildes en verbos en pasado (*diseñé*, *implementé*, *automaticé*), *después*,
*análisis*, *técnica*, *máximo*, y la concordancia de números y sustantivos.

## Paso 5 — Prueba de los 6 segundos

Abre el PNG de la primera página con `Read` y **míralo** de verdad:

```bash
ls output/*_1.png
```

Responde tres preguntas mirando solo el tercio superior:

1. ¿Qué puesto busca esta persona?
2. ¿Qué stack maneja?
3. ¿Cuál es su mejor proyecto?

Si alguna no se responde en un vistazo, el problema es de **orden**, no de
contenido: reordena secciones o reescribe el perfil. Revisa también el aspecto
general — bloques densos, viudas de una sola palabra al final de una viñeta,
espacios en blanco desiguales entre secciones.

## Paso 6 — Informe

Entrega una tabla `severidad · hallazgo · dónde (archivo:línea) · arreglo
propuesto`, ordenada por severidad. Luego pregunta qué arreglar; aplica los
cambios aprobados, vuelve a renderizar y confirma que el conteo de páginas y los
enlaces siguen bien.

Si el CV pasa limpio, dilo sin rodeos y sin inventar hallazgos menores para
parecer útil.

## Nota sobre el commit

`output/*.pdf`, `*.md` y `*.png` sí se versionan en este repositorio (los `.typ`
y `.html` están en `.gitignore`). Tras una auditoría aprobada, ofrece el commit
con mensaje convencional en español (`style(cv): …`, `fix(cv): …`, `feat(cv): …`)
siguiendo el historial existente.
