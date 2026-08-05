# CV — Jeffry Anderson Romero Uriol

CV escrito en YAML y tipografiado con [RenderCV](https://rendercv.com) (Typst).
El contenido vive en [`cv.yaml`](cv.yaml); el PDF se genera desde ahí.

**[Descargar PDF](output/Jeffry_Anderson_Romero_Uriol_CV.pdf)**

![Vista previa](output/Jeffry_Anderson_Romero_Uriol_CV_1.png)

## Regenerar

```bash
uv tool install "rendercv[full]"
```

```bash
rendercv render cv.yaml -o output
```

```bash
rendercv render cv-en.yaml -o output-en
```

Para iterar mientras editas el YAML:

```bash
rendercv render cv.yaml -o output --watch
```

## Estructura

| Archivo | Contenido |
|---|---|
| `cv.yaml` | Contenido (`cv`), diseño (`design`) e idioma (`locale`) en un solo archivo |
| `cv-en.yaml` | La misma versión en inglés. **Son dos documentos independientes**: RenderCV no traduce, así que al cambiar uno hay que cambiar el otro |
| `output/` · `output-en/` | PDF, PNG y Markdown generados de cada uno |
| `logros.md` | Banco de evidencia: logros con su nivel de verificación (materia prima del CV) |
| `postulaciones/` | Una carpeta por convocatoria: CV adaptado, oferta y notas |
| `.claude/skills/` | Skills de Claude Code para mantener el CV |
| `.claude/cv-kit/` | Referencias compartidas por las skills |

El tema base es `engineeringresumes` con márgenes, tamaños de fuente e
interlineado ajustados para que quepa en una sola página A4.

## Skills

Flujo habitual: `extraer-adn` → `redaccion-elite` → `auditar-cv`.
Para una vacante concreta, `postular` encadena todo.

| Skill | Para qué |
|---|---|
| `/extraer-adn` | Mina evidencia real (`gh`, `git log`, conteo de endpoints y pruebas) y entrevista con STAR/XYZ para llenar huecos. Escribe `logros.md` |
| `/filtro-ats` | Analiza una convocatoria contra el CV: brecha de palabras clave, veredicto de encaje y ediciones al YAML |
| `/redaccion-elite` | Reescribe viñetas con verbo de acción + tecnología + resultado, en español y sin inventar datos |
| `/auditar-cv` | Renderiza, verifica una sola página, comprueba que los repos enlazados sean públicos y pasa la checklist ATS y peruana |
| `/postular` | Genera el CV adaptado a una vacante en `postulaciones/`, con registro de seguimiento |

Referencias que comparten: [`perfil.md`](.claude/cv-kit/perfil.md) (contexto),
[`estandares-cv.md`](.claude/cv-kit/estandares-cv.md) (reglas del mercado peruano
y ATS) y [`lenguaje.md`](.claude/cv-kit/lenguaje.md) (verbos, prohibidos,
anglicismos). También usan las skills `rendercv` y `gh`.

## Notas

- Si cambias de ciclo o de estado académico, edita el bloque `Educación` en `cv.yaml`.
- Los proyectos apuntan a repos reales; al hacer público un repo privado, añádelo aquí.
