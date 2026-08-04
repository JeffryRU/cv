---
name: postular
description: >-
  Genera una versión del CV adaptada a una convocatoria concreta sin tocar el
  cv.yaml maestro: encadena filtro-ats, redaccion-elite y auditar-cv, deja el
  YAML y el PDF en postulaciones/<empresa>-<puesto>/ y registra la postulación
  para poder darle seguimiento. Úsala cuando el usuario diga que va a postular a
  una oferta, pida el CV adaptado a una empresa, o quiera ver el estado de sus
  postulaciones.
---

# Postular — CV adaptado a una convocatoria, con registro

Flujo completo de una postulación. `cv.yaml` en la raíz es el **CV maestro** y no
se toca aquí: cada convocatoria vive en su propia carpeta.

Lee `.claude/cv-kit/perfil.md` antes de empezar.

## Paso 0 — Ver el estado

Si el usuario pregunta por el estado de sus postulaciones en lugar de crear una
nueva, muestra `postulaciones/registro.md` y ofrece actualizar los estados. No
hace falta el resto del flujo.

## Paso 1 — Preparar la carpeta

Pide la oferta (texto, URL o PDF) e identifica empresa y puesto. Crea:

```
postulaciones/<empresa-kebab>-<puesto-kebab>/
  ├── cv.yaml       # copia del maestro, luego adaptada
  ├── oferta.md     # el texto de la convocatoria, tal cual, con la URL y la fecha
  └── notas.md      # brecha de palabras clave, veredicto y preguntas probables
```

```bash
mkdir -p "postulaciones/<carpeta>" && cp cv.yaml "postulaciones/<carpeta>/cv.yaml"
```

Guarda `oferta.md` **antes** de analizar nada: los avisos se caen de los portales
y luego no hay con qué preparar la entrevista.

## Paso 2 — Adaptar

Aplica `/filtro-ats` sobre `postulaciones/<carpeta>/cv.yaml` (no sobre el
maestro). Vuelca en `notas.md` la tabla de brecha y el veredicto de encaje.

Si el veredicto es "no vale la pena postular", **dilo antes de seguir trabajando**
y deja que él decida. Si decide postular igual, termina el flujo completo.

Adapta con criterio de relevancia, no de volumen:

- **Perfil** apuntado al puesto (2–3 frases).
- **Orden de proyectos**: primero el más cercano a la vacante.
- **Habilidades**: reordena dentro de cada `details` lo que la oferta pide.
- **Secciones**: si la vacante es de datos/IA, esa experiencia sube; si es de
  desarrollo web, sube GenOVA y la experiencia en Angular/React.

Las viñetas que haya que reescribir pasan por `/redaccion-elite`. **No se añade
nada que él no pueda defender en entrevista.**

## Paso 3 — Renderizar y auditar

```bash
rendercv render "postulaciones/<carpeta>/cv.yaml" -o "postulaciones/<carpeta>/output"
```

Ejecuta `/auditar-cv` sobre esa carpeta. No se entrega un CV que no haya pasado
la auditoría sin hallazgos bloqueantes.

## Paso 4 — Registrar

Añade una fila a `postulaciones/registro.md` (créalo con la cabecera si no
existe):

```markdown
| Fecha | Empresa | Puesto | Modalidad | Vía | Encaje | Estado | Carpeta |
|---|---|---|---|---|---|---|---|
| 2026-08-02 | Ejemplo SAC | Practicante backend | Híbrido, Trujillo | LinkedIn | 8/10 | Enviado | `ejemplo-sac-practicante-backend` |
```

Estados: `Preparado` · `Enviado` · `En proceso` · `Entrevista` · `Rechazado` ·
`Aceptado`. Usa fechas absolutas (`2026-08-02`), nunca "ayer" ni "la próxima
semana".

## Paso 5 — Entregar

Cierra con:

- Ruta del PDF final.
- Resumen de lo que cambió respecto al maestro (3–5 líneas).
- **Borrador del mensaje de postulación**: 4–6 líneas para LinkedIn o correo, en
  español, mencionando la empresa por su nombre y un logro concreto conectado con
  lo que la oferta pide. Sin plantilla genérica y sin adular.
- **Dos o tres preguntas de entrevista** que se deducen de la oferta, para que
  las prepare.

No envíes nada por él ni publiques nada: la skill deja el material listo, el
envío lo hace el usuario.

## Mantenimiento del maestro

Si al adaptar aparece una mejora que sirve para **cualquier** convocatoria (una
viñeta mejor redactada, un logro nuevo que faltaba), propón llevarla también al
`cv.yaml` de la raíz. Que las carpetas de postulación no se conviertan en el
único sitio donde el CV está bien.
