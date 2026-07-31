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

Para iterar mientras editas el YAML:

```bash
rendercv render cv.yaml -o output --watch
```

## Estructura

| Archivo | Contenido |
|---|---|
| `cv.yaml` | Contenido (`cv`), diseño (`design`) e idioma (`locale`) en un solo archivo |
| `output/` | PDF, PNG y Markdown generados |

El tema base es `engineeringresumes` con márgenes, tamaños de fuente e
interlineado ajustados para que quepa en una sola página A4.

## Notas

- Si cambias de ciclo o de estado académico, edita el bloque `Educación` en `cv.yaml`.
- Los proyectos apuntan a repos reales; al hacer público un repo privado, añádelo aquí.
