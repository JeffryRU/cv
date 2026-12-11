# Perfil de contexto — Jeffry Anderson Romero Uriol

Contexto compartido por todas las skills de CV de este repositorio. Si algo aquí
contradice a `cv.yaml`, **manda `cv.yaml`**: este archivo es contexto de fondo,
no la fuente de verdad del contenido.

## Quién es y qué busca

| Campo | Valor |
|---|---|
| Carrera | Ingeniería de Computación y Sistemas, UPAO (Trujillo, Perú) |
| Estado | X ciclo (último), egreso previsto diciembre 2026 |
| Objetivo | **Prácticas preprofesionales** en desarrollo de software / datos / IA |
| Mercado | Perú (Trujillo y Lima remoto/híbrido), en español |
| GitHub | [`JeffryRU`](https://github.com/JeffryRU) |
| Correo | jeffry.25.ru@gmail.com |

## Perfil técnico real (defendible en entrevista)

- **Full-stack**: Angular, React, FastAPI, Spring Boot, TypeScript, Python, Java.
- **Datos e IA**: PostgreSQL/Supabase/pgvector, LangChain/LangGraph, Ollama, RAG,
  n8n, Power BI / Power Pivot (certificado por el CIP La Libertad).
- **DevOps y calidad**: Docker, Terraform sobre AWS, Jenkins, GitHub Actions,
  pytest, Vitest, BDD/Gherkin.
- **Diferenciador**: desarrollo guiado por especificación (SDD) y *harness* de
  agentes de IA. Muy poca gente a nivel practicante puede sostener esto — es el
  gancho principal, no un detalle.
- **Académico**: tesis en curso sobre IA generativa aplicada a Objetos Virtuales
  de Aprendizaje, evaluada con ISO/IEC 25010, SCORM y TAM.

## Proyectos ancla

| Proyecto | Repositorio | Rol |
|---|---|---|
| GenOVA | `GenOVA-UPAO/GenOVA` (público) | Mayor parte del desarrollo en equipo de dos (83 % commits, 65 % PRs); validada con docentes |
| RSL_RAG | `JeffryRU/RSL_RAG` (público) | Autor único; usado en parte de la RSL de la tesis |
| MovieSphere | organización `MovieSphere` | Infraestructura (Terraform) y CI (Jenkins) |
| EduAccess | org `Tutoring-and-Academic-Support` (público), equipo de 5 | Full-stack: comentarios y notificaciones en la API; inicio y navegación en Angular |
| Megalabs | `dsanchezchu/megalabs-web` y `megalabs-api` (públicos), equipo de 4 | Full-stack Spring Boot + React |

> Antes de enlazar un repositorio en el CV hay que comprobar que sea **público**.
> Un enlace a repositorio privado es un 404 para el reclutador.

## Restricciones de estilo que ya tomó como decisión

Estas salieron de commits previos (`style(cv): corregir lenguaje, anglicismos…`);
respétalas salvo que él pida lo contrario:

- Español de Perú, sin anglicismos innecesarios ni traducciones forzadas de
  términos técnicos consolidados (`backend`, `endpoint`, `framework` se quedan).
- Sin descargos ni frases de relleno tipo "proyecto académico", "entre otros".
- Nada de datos inexactos o inflados: el CV se sostiene con evidencia del repo.
- Una sola página A4, tema `engineeringresumes`, `locale: spanish`.
- Sin foto, sin DNI, sin edad, sin estado civil, sin dirección exacta.

## Herramientas disponibles en este repositorio

- Skill **`rendercv`** — sintaxis completa del YAML, temas, diseño y comandos de
  render. Cárgala antes de tocar `design:` o campos que no conozcas.
- Skill **`gh`** — patrones para el CLI de GitHub (salida estructurada,
  paginación, `gh api`). Úsala para minar evidencia real de los repositorios.
