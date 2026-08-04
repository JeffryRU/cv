# Estándares de CV — mercado peruano + ATS 2026

Referencia compartida. Fuentes al final.

## 1. Las reglas duras del mercado peruano

- Un reclutador peruano recibe **80–150 CV por vacante** y decide en
  **6–10 segundos**. Todo lo importante va en el **tercio superior** de la página.
- **Una sola página** para menos de 5 años de experiencia. Sin excepciones a
  nivel practicante.
- Para un practicante, **los proyectos y las prácticas pesan como empleo formal**.
  No hay que disculparse por que sean de la universidad.
- Se valoran las certificaciones con entidad reconocida (CIP, Microsoft, AWS…) y
  se listan en su propia sección o junto a educación.

### Qué NO va (aunque una plantilla peruana vieja lo pida)

| Elemento | Por qué fuera |
|---|---|
| Foto | Sesgo; los ATS no la parsean y come espacio |
| DNI | Dato sensible, irrelevante hasta la contratación |
| Fecha de nacimiento / edad | Sesgo etario |
| Estado civil, hijos, sexo | Irrelevante y hoy se considera intrusivo |
| Dirección exacta | Basta ciudad y país |
| El título "Curriculum Vitae" | El documento ya se sabe qué es |
| "Referencias disponibles a solicitud" | Relleno; se asume |
| Secundaria completa | Sobra si hay educación superior |
| Barras de nivel, estrellas, gráficos de habilidades | Ruido; ilegible para ATS |
| Sección de idiomas larga o de referencias | Una línea dentro de habilidades basta |

## 2. Cómo funciona de verdad un ATS en 2026

- Los ATS actuales hacen **coincidencia semántica**, no búsqueda literal:
  "gestión de proyectos" también empareja con "coordinación de equipos", aunque
  con menor confianza. Igual conviene usar **el término exacto de la oferta** al
  menos una vez.
- El **relleno de palabras clave está penalizado**: texto blanco, listas de
  tecnologías sin contexto y repetición mecánica bajan la puntuación en las
  plataformas grandes. Cada palabra clave debe aparecer **2–3 veces en contextos
  distintos** (perfil, habilidades, viñeta de experiencia).
- Formato seguro: **una sola columna**, encabezados de sección estándar, fechas
  consistentes, sin tablas, sin cajas de texto, sin imágenes, sin iconos, sin
  encabezado/pie con datos de contacto.
- En Perú muchas ofertas se filtran **a mano** o por portales (LinkedIn,
  Bumeran, Computrabajo, Talently, bolsas universitarias). Hay que optimizar
  para las dos cosas: legible por máquina y escaneable por humano en 6 segundos.

### El truco de verificación con RenderCV

`rendercv render` genera también `output/*.md`. **Ese Markdown es una buena
aproximación de lo que ve el parser del ATS.** Si ahí falta una sección, se
pierde una tecnología o el texto queda desordenado, el ATS verá lo mismo.

## 3. Checklist de calidad

Adaptada de la wiki de r/EngineeringResumes más las convenciones peruanas.

**Bloqueante** (no se envía el CV así):

1. ¿Cabe en una página? (una sola imagen `_1.png` en `output/`)
2. ¿Todos los enlaces funcionan y apuntan a repositorios **públicos**?
3. ¿Hay algún dato inventado o no defendible en entrevista?
4. ¿Aparece foto, DNI, edad o estado civil?
5. ¿Hay tildes mal puestas, errores de ortografía o fechas inconsistentes?

**Recomendado**:

6. Máximo **4 datos de contacto/enlaces** en la cabecera. ¿Se necesitan todos?
7. Viñetas de **máximo 2 líneas renderizadas**; máximo 3–4 por entrada.
8. Perfil de **máximo 3 frases**: quién soy + mayor logro/diferenciador + qué
   aporto.
9. Negritas solo en nombres propios y tecnologías, **máximo 2–3 por viñeta**;
   nunca una frase entera en negrita.
10. Sin jerga interna ni nombres de proyecto que solo se entiendan dentro de la
    universidad; describir qué hace el proyecto.
11. Los enlaces no deben llevar color ni formato llamativo que robe atención.
12. Orden de secciones por relevancia para la vacante: para practicante, los
    **proyectos van antes que la experiencia** si son más fuertes.

**Prueba de los 6 segundos**: tapa todo menos el tercio superior. ¿Se entiende
quién es, qué stack maneja y cuál es su mejor proyecto? Si no, hay que reordenar.

## 4. Fórmula de impacto (XYZ, atribuida a Google)

> Logré **[X]** medido por **[Y]** haciendo **[Z]**.

En español y en un CV técnico se aplana a:

> **[Verbo en pasado] + [qué construiste, con la tecnología] + [resultado medible o efecto concreto]**

Ejemplo débil: "Trabajé en la base de datos de la empresa."
Ejemplo fuerte: "Migré la base de datos a PostgreSQL gestionado, reduciendo la
latencia media de consulta de 800 ms a 460 ms."

Si no hay número honesto, un **efecto concreto** vale más que una cifra
inventada: "…eliminando el paso manual de exportar a Excel cada semana".

## Fuentes

- [r/EngineeringResumes — wiki (espejo en GitHub)](https://github.com/r-engineeringresumes/subreddit-wiki)
- [Cómo hacer un CV en Perú en 2026 — TalentIA](https://talentia.com.pe/blog/como-hacer-cv-peru-2026)
- [Cómo hacer un currículum vitae en Perú — Krowdy](https://blog.krowdy.com/blog/como-hacer-un-cv-en-peru-guia-paso-a-paso/)
- [Resume keywords para ATS — Jobscan](https://www.jobscan.co/blog/top-resume-keywords-boost-resume/)
- [ATS resume keywords: qué funciona en 2026](https://www.uppl.ai/ats-resume-keywords)
- [Fórmula XYZ de Google — Resume.io](https://resume.io/blog/xyz-resume-format)
