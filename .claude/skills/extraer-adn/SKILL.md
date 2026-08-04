---
name: extraer-adn
description: >-
  Extrae logros cuantificables y verificables para el CV: primero mina evidencia
  real del código y de GitHub (gh, git log, conteo de endpoints y pruebas) y solo
  después entrevista al usuario con el método STAR/XYZ para llenar los huecos.
  Escribe el resultado en logros.md como banco de evidencia, sin tocar cv.yaml.
  Úsala cuando haya que añadir un proyecto o experiencia nueva al CV, cuando el
  usuario diga que no sabe qué poner o que "no tiene métricas", o cuando las
  viñetas actuales describan tareas en lugar de impacto.
---

# Extraer ADN — minería de logros verificables

Objetivo: convertir "hice un proyecto con FastAPI" en logros defendibles en una
entrevista, **partiendo de evidencia, no de la memoria del usuario**.

Lee primero `.claude/cv-kit/perfil.md` y `.claude/cv-kit/estandares-cv.md`.

## Regla de oro: no inventes métricas

Un número inventado es un pasivo: en la entrevista técnica lo van a preguntar.
Cada afirmación se etiqueta con su nivel de evidencia:

| Nivel | Qué significa | Se puede poner en el CV |
|---|---|---|
| `[VERIFICADO]` | Se midió desde el repositorio, un documento o una captura | Sí, tal cual |
| `[ESTIMADO]` | El usuario lo estima y explica de dónde sale | Sí, si él confirma que lo sostiene en entrevista |
| `[CUALITATIVO]` | Impacto real sin número | Sí — un efecto concreto vale más que una cifra falsa |
| `[SIN RESPALDO]` | Nadie puede probarlo | **No.** Se descarta |

Nunca sugieras una cifra tú y le pidas que la confirme ("¿fue un 40%?"). Pregunta
por el dato en bruto ("¿cuánto tardaba antes y cuánto después?") y calcula.

## Paso 1 — Minar antes de preguntar

No hagas una sola pregunta hasta haber recogido lo que el repositorio ya sabe.
Usa la skill `gh` para los patrones del CLI.

```bash
gh repo view OWNER/REPO --json name,description,createdAt,pushedAt,visibility,languages,defaultBranchRef
```

```bash
gh api repos/OWNER/REPO/languages
```

Aporte personal en un repositorio de equipo:

```bash
gh api "repos/OWNER/REPO/stats/contributors" --jq '.[] | {autor: .author.login, commits: .total}'
```

Si el repositorio está clonado en local, es más rápido y más rico:

```bash
git -C RUTA shortlog -sne --all
```

```bash
git -C RUTA log --author=JeffryRU --pretty=format:%s | head -50
```

Métricas de tamaño que sí se pueden contar (adapta la extensión al proyecto):

```bash
rg -c "@(app|router)\.(get|post|put|delete|patch)" --glob '*.py' RUTA | awk -F: '{s+=$2} END {print "endpoints:", s}'
```

```bash
rg -c "^(def test_|it\(|test\()" --glob '*.{py,ts,tsx}' RUTA | awk -F: '{s+=$2} END {print "pruebas:", s}'
```

Otras señales útiles: número de servicios en `docker-compose.yml`, workflows en
`.github/workflows/`, migraciones de base de datos, tablas del esquema, releases
(`gh release list`), pull requests fusionados (`gh pr list --author @me --state
merged --json number,title --limit 50`).

Resume lo encontrado en 5–8 líneas y **enséñaselo al usuario antes de preguntar
nada**. Muchas veces ahí ya está el logro.

## Paso 2 — Entrevista STAR, una pregunta a la vez

Solo pregunta lo que la evidencia **no** te dio. Máximo **3 preguntas por
experiencia**, formuladas una por una, esperando respuesta antes de la siguiente.

1. **Problema**: ¿qué se rompía, se demoraba o no existía antes de que entraras?
   ¿A quién le dolía (docentes, compañeros, el equipo, tú mismo)?
2. **Acción propia**: de todo lo que hizo el equipo, ¿qué parte es tuya sin
   discusión? ¿Qué decisión técnica tomaste tú y por qué esa y no la obvia?
3. **Resultado**: ¿qué cambió de forma observable? Pide el dato crudo, no el
   porcentaje: cuánto tardaba antes / después, cuántas personas lo usan, cuántos
   pasos manuales desaparecieron, cuántos errores dejaron de ocurrir.

Si la respuesta es "no sé", no rellenes: baja el logro a `[CUALITATIVO]` y
formula el efecto concreto.

## Paso 3 — Métricas honestas al alcance de un practicante

Cuando no hay revenue ni usuarios en producción, estas sí son medibles y las
entiende un reclutador técnico:

- **Tamaño del sistema**: nº de endpoints, servicios, modelos de datos, pantallas.
- **Calidad**: nº de pruebas, cobertura, pipelines en verde, errores de esquema
  eliminados, tiempo de CI.
- **Tiempo**: cuánto tardaba una tarea manual antes y después de automatizarla
  (ej. "de 2 horas de revisión manual a un flujo de n8n desatendido").
- **Alcance**: nº de usuarios reales, docentes, cursos, documentos indexados.
- **Costo**: APIs de pago sustituidas por modelos locales, horas de servidor.
- **Equipo**: tamaño del equipo coordinado, nº de repositorios o microservicios
  bajo tu responsabilidad.
- **Académico**: instrumentos, normas aplicadas (ISO/IEC 25010, SCORM), tamaño
  de la muestra de la tesis.

## Paso 4 — Escribir el banco de evidencia

Guarda en `logros.md` en la raíz del repositorio (créalo si no existe; si ya
existe, **añade sin borrar** lo anterior). Este archivo es materia prima: puede
tener más logros de los que caben en el CV, y eso es bueno — sirve para adaptar
el CV a cada convocatoria y para preparar entrevistas.

```markdown
## <Proyecto o experiencia> — <fechas>

**Contexto:** <1–2 líneas: qué problema existía y para quién>
**Mi rol:** <qué parte es suya sin discusión>

- [VERIFICADO] <logro> — evidencia: <comando o archivo del que salió>
- [ESTIMADO] <logro> — base del estimado: <cómo lo calculó>
- [CUALITATIVO] <efecto concreto sin número>

**Para entrevista:** <la decisión técnica difícil y por qué la tomó>
**Descartado:** <lo que no se pudo respaldar, para no volver a intentarlo>
```

## Paso 5 — Cerrar

No edites `cv.yaml` en esta skill. Termina diciendo cuántos logros quedaron por
nivel de evidencia y cuál es el más fuerte, y ofrece continuar con
`/redaccion-elite` para convertirlos en viñetas.

## Antipatrones

- Preguntar antes de minar. Es la diferencia entre esta skill y un chat genérico.
- Aceptar "mejoré el rendimiento" sin el antes y el después.
- Convertir un logro de equipo en logro personal por omisión del contexto.
- Redactar la viñeta final aquí: eso es trabajo de `/redaccion-elite`.
- Meter en el CV todo lo que salga en `logros.md`. El banco es amplio a
  propósito; el CV es de una página.
