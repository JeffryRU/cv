# Jeffry Anderson Romero Uriol's CV

- Phone: +51 927 760 122
- Email: [jeffry.25.ru@gmail.com](mailto:jeffry.25.ru@gmail.com)
- Location: Trujillo, Perú
- LinkedIn: [jeffry-anderson-romero-uriol-05b728333](https://linkedin.com/in/jeffry-anderson-romero-uriol-05b728333)
- GitHub: [JeffryRU](https://github.com/JeffryRU)


# Perfil
Estudiante de Ingeniería de Computación y Sistemas en búsqueda de prácticas preprofesionales. Construyo aplicaciones web de extremo a extremo integrando modelos de lenguaje: mi proyecto principal, **GenOVA**, es una plataforma en producción (Angular + FastAPI + PostgreSQL/pgvector) con más de 530 commits propios. Escribo la especificación antes que el código y trabajo con pruebas automatizadas, integración continua y Docker.

# Educación y certificaciones
## **Universidad Privada Antenor Orrego (UPAO)**, Ingeniería de Computación y Sistemas -- Trujillo, Perú
Feb 2022 – presente

- Cursando X ciclo, el último de la carrera — egreso previsto en diciembre de 2026

- Tesis en curso: efecto de la IA generativa en la calidad técnica de Objetos Virtuales de Aprendizaje, evaluada con ISO/IEC 25010, SCORM y TAM



## **Colegio de Ingenieros del Perú — CD La Libertad**, Cert. en Power Pivot y Power BI -- Trujillo, Perú
Jun 2025



# Proyectos
## **[GenOVA](https://github.com/GenOVA-UPAO/GenOVA) — Generación de material educativo con IA**

May 2026 – presente

Angular 22 · FastAPI · Supabase (PostgreSQL + pgvector) · Groq / OpenRouter · Docker · SCORM 1.2

- Plataforma web que genera Objetos Virtuales de Aprendizaje con el modelo pedagógico 5E y los exporta como paquetes **SCORM 1.2** listos para subir a un LMS

- Backend **FastAPI** con unos 70 endpoints REST, autenticación JWT y bcrypt, progreso en tiempo real por SSE, cola persistente con Redis y RAG multimodal sobre **pgvector**, con validación y reparación automática del HTML que genera el modelo

- Diseñé el *harness* de agentes y el flujo de desarrollo guiado por especificación del repositorio: ninguna funcionalidad se implementa sin una especificación aprobada, ni se cierra sin las pruebas en verde (Vitest, pytest, BDD) e integración continua en GitHub Actions



## **[TesisHelper](https://github.com/JeffryRU/TesisHelper) — Orquestador multiagente para investigación académica**

Jun 2026 – Jul 2026

Python · uv · pytest · pandoc · API de Zotero

- Cubre el ciclo completo de una tesis — redacción, bibliografía, revisión y exportación a `.docx`

- Definí una *única fuente de verdad* en YAML, validada por scripts deterministas y cubierta con `pytest`, de modo que la consistencia la garantiza el código y no el modelo



## **[RSL_RAG](https://github.com/JeffryRU/RSL_RAG) — Sistema RAG local para revisión sistemática**

May 2026 – Jun 2026

FastAPI · ChromaDB · Ollama · n8n · Docker Compose

- Alternativa 100% local a NotebookLM que indexa artículos académicos en PDF sobre ChromaDB y los consulta con modelos servidos por Ollama, sin API de pago

- Automaticé el flujo con **n8n**: detecta las filas pendientes en Google Sheets, consulta el servicio RAG y devuelve los resultados a la hoja



## **[MovieSphere](https://github.com/MovieSphere) — Plataforma de microservicios**

Abr 2025 – Jul 2025

Java Spring Boot · TypeScript · Terraform (AWS) · Jenkins · Docker

- Proyecto en equipo con 8 microservicios; me encargué de la infraestructura como código en **Terraform** sobre AWS y del entorno de integración continua con **Jenkins**



# Experiencia en proyectos
## **Desarrollador backend (equipo Scrum)**, EduAccess — Tutoring and Academic Support -- UPAO, Trujillo

Ago 2024 – Dic 2024

- Plataforma en **Spring Boot + Angular** para que los docentes compartan material con estudiantes en riesgo académico; desarrollé la creación de cursos, la gestión documental y las notificaciones automáticas



## **Desarrollador full-stack (equipo Scrum)**, Megalabs -- UPAO, Trujillo

Ago 2024 – Dic 2024

- Sistema en **Spring Boot + React** para entrega y recolección de muestras de laboratorio; implementé la seguridad del frontend, la página de inicio, el dashboard y el módulo de calendario



# Habilidades técnicas
**Lenguajes:** Python, Java, TypeScript, JavaScript, SQL, HTML/CSS

**Frameworks:** Angular, React, FastAPI, Spring Boot, Tailwind CSS, SQLAlchemy

**Datos e IA:** PostgreSQL, MySQL, pgvector, ChromaDB, RAG, Ollama, Groq, OpenRouter, Power BI, Power Pivot

**DevOps y pruebas:** Docker, Terraform (AWS), Jenkins, GitHub Actions, Git, pytest, Vitest

**Automatización:** n8n, Power Automate, orquestación de agentes, Spec-Driven Development

**Metodologías:** Scrum, BDD/Gherkin, ISO/IEC 25010, SCORM, PMBOK

**Idiomas:** Español (nativo) · Inglés intermedio, lectura técnica fluida
