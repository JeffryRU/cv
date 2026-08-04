---
name: redaccion-elite
description: >-
  Reescribe las viñetas del CV en español con la arquitectura verbo de acción +
  tecnología + resultado (fórmula XYZ), respetando la voz del cv.yaml, sin
  anglicismos, sin frases débiles como "fui responsable de" y sin inventar
  ningún dato. Úsala para pulir highlights, convertir descripciones de tareas en
  logros, redactar el perfil, o pasar los logros de logros.md a viñetas del CV.
---

# Redacción élite — viñetas de alto impacto en español

Lee primero `.claude/cv-kit/lenguaje.md` (verbos, prohibidos, anglicismos,
trampas de YAML) y `.claude/cv-kit/estandares-cv.md` (fórmula XYZ).

## Arquitectura de cada viñeta

> **[Verbo de acción en pasado, 1.ª persona] + [qué construiste y con qué tecnología] + [resultado medible o efecto concreto]**

Con la excepción de estilo ya adoptada en `cv.yaml`: **la primera viñeta de un
proyecto describe qué es el proyecto** (frase nominal, sin verbo personal) y las
siguientes cuentan el aporte propio. No rompas esa convención.

## Restricción dura: cero invención

Solo puedes escribir lo que esté en `cv.yaml`, en `logros.md`, en el repositorio
o en lo que el usuario acabe de decir. Si una viñeta pide un número que no
tienes:

1. Búscalo (`gh`, `git log`, contar endpoints o pruebas — ver `/extraer-adn`).
2. Si no aparece, **pregúntalo**.
3. Si no existe, escribe la versión cualitativa con un efecto concreto.

Prohibido rellenar con cifras plausibles. Prohibido subir el nivel de un logro de
equipo a logro personal.

## Procedimiento

1. **Diagnostica** el texto original: marca cada problema (verbo débil, tarea sin
   resultado, anglicismo, más de 2 líneas, exceso de negritas, dos ideas juntas).
2. **Reescribe** en 2–3 variantes cuando haya una decisión real de fondo (por
   ejemplo: destacar la tecnología o destacar el impacto). Si no la hay, entrega
   una sola versión y sigue.
3. **Marca** entre corchetes cualquier dato que necesites confirmar:
   `[¿cuántos docentes lo usaron?]`. Nunca lo dejes resuelto por tu cuenta.
4. **Aplica** al `cv.yaml` solo tras aprobación, cuidando las comillas de YAML.
5. **Renderiza** y comprueba que ninguna viñeta pasó de 2 líneas y que sigue
   cabiendo en una página:

```bash
rendercv render cv.yaml -o output
```

## Ejemplos calibrados a este CV

**Tarea sin resultado**
- Antes: "Trabajé en el backend del sistema con FastAPI."
- Después: "Desarrollé el backend en **FastAPI** con unos 120 endpoints REST,
  autenticación JWT y progreso en tiempo real por SSE"

**Frase débil + descargo**
- Antes: "Fui responsable de la parte de infraestructura en un proyecto
  académico con microservicios."
- Después: "Definí la infraestructura como código en **Terraform** sobre AWS
  para 8 microservicios y monté el entorno de integración continua con
  **Jenkins**"

**Anglicismos y relleno**
- Antes: "Ayudé a testear features y arreglar bugs para mejorar la performance."
- Después: "Cubrí el flujo de generación con pruebas en **pytest** y **Vitest**,
  dejando la integración continua en verde antes de cada entrega"

**Dos ideas apretadas en una viñeta** → sepáralas o sacrifica la más débil; en un
CV de una página, cortar es parte de redactar.

## El perfil (resumen inicial)

Máximo **3 frases**, en este orden:

1. **Quién es ahora** — carrera, ciclo/egreso y qué busca.
2. **El diferenciador con evidencia** — lo que casi ningún practicante puede
   decir. En su caso: sistemas de extremo a extremo con IA generativa en
   producción y desarrollo guiado por especificación con pruebas y CI.
3. **Qué aporta** — en términos de lo que la empresa necesita, no de lo que él
   quiere aprender.

Evita abrir con "Soy un estudiante apasionado por…". Abre con el sustantivo que
el reclutador está buscando.

## Antes de dar por cerrado

- ¿Cada viñeta empieza con verbo fuerte (o es la nominal de proyecto)?
- ¿Ninguna contiene un término de la lista de prohibidos de `lenguaje.md`?
- ¿Ninguna supera 2 líneas renderizadas?
- ¿Las negritas son ≤ 3 por viñeta y solo sobre tecnologías?
- ¿Todo dato nuevo tiene respaldo o quedó marcado con `[…]` para confirmar?
- ¿El CV sigue en una página?

Cierra ofreciendo `/auditar-cv` para la revisión final.
