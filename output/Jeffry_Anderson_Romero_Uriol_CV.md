# Jeffry Anderson Romero Uriol's CV

- Phone: +51 927 760 122
- Email: [jeffry.25.ru@gmail.com](mailto:jeffry.25.ru@gmail.com)
- Location: Trujillo, Perú
- LinkedIn: [jeffry25ru](https://linkedin.com/in/jeffry25ru)
- GitHub: [JeffryRU](https://github.com/JeffryRU)


# Perfil
Estudiante de último ciclo en busca de prácticas preprofesionales en desarrollo de software. Construyo aplicaciones web de extremo a extremo con Angular, React, FastAPI y PostgreSQL; en **GenOVA** levanté una plataforma que crea material educativo con IA generativa y lo exporta como paquetes SCORM listos para un LMS. Escribo la especificación antes que el código y no cierro una funcionalidad sin pruebas en verde e integración continua.

# Educación y certificaciones
## **Universidad Privada Antenor Orrego (UPAO)**, Ingeniería de Computación y Sistemas -- Trujillo, Perú
Feb 2022 – presente

- Cursando X ciclo, el último de la carrera con egreso previsto en diciembre de 2026

- Tesis en curso: Efecto de la IA generativa en la calidad técnica de Objetos Virtuales de Aprendizaje, evaluada con ISO/IEC 25010, SCORM y TAM



## **Colegio de Ingenieros del Perú - CD La Libertad**, Cert. en Power Pivot y Power BI -- Trujillo, Perú
Jun 2025



# Proyectos
## **[GenOVA](https://github.com/GenOVA-UPAO/GenOVA) - Generación de material educativo con IA**

May 2026 – presente

Angular 22 · FastAPI · Supabase (PostgreSQL + pgvector) · LangChain/LangGraph · Groq / OpenRouter · Docker · SCORM 1.2

- En un equipo de dos, desarrollé la mayor parte de una plataforma, ya validada con docentes, que les permite generar Objetos Virtuales de Aprendizaje (OVA) con el modelo 5E y publicarlos en su LMS (Moodle, Canvas, Chamilo) como paquetes **SCORM 1.2**, sin programarlos a mano

- Construí el backend en **FastAPI** con 120 endpoints REST, autenticación JWT, progreso en tiempo real por SSE y RAG multimodal sobre **pgvector**

- Añadí agentes que validan y reparan automáticamente el HTML generado, con cola persistente en Redis y trazas en **LangSmith**

- Diseñé el *harness* de agentes y el flujo guiado por especificación del repositorio: ninguna funcionalidad se implementa sin especificación aprobada ni se cierra sin pruebas en verde (pytest, Vitest, BDD) e integración continua



## **[RSL_RAG](https://github.com/JeffryRU/RSL_RAG) - Sistema RAG local para revisión sistemática**

May 2026 – Jun 2026

FastAPI · ChromaDB · Ollama · n8n · Docker Compose

- Alternativa local a NotebookLM que usé en parte de la revisión sistemática de mi tesis: indexa artículos académicos en PDF sobre ChromaDB y los consulta con modelos servidos por Ollama, sin API de pago

- Automaticé el flujo con **n8n**: detecta las filas pendientes en Google Sheets, consulta el servicio RAG y devuelve los resultados a la hoja



## **[MovieSphere](https://github.com/MovieSphere) - Plataforma de microservicios**

Abr 2025 – Jul 2025

Java Spring Boot · TypeScript · Terraform (AWS) · Jenkins · Docker

- Proyecto en equipo con 8 microservicios; me encargué de la infraestructura como código en **Terraform** sobre AWS y del entorno de integración continua con **Jenkins**



## **[EduAccess](https://github.com/Tutoring-and-Academic-Support) - Apoyo a estudiantes en riesgo académico**

Ago 2024 – Dic 2024

Java Spring Boot · Angular

- Plataforma para que los docentes compartan material con estudiantes en riesgo académico; en un equipo de cinco, desarrollé en la API los comentarios por curso y las notificaciones a tutores, y en Angular la página de inicio y la navegación responsiva



## **[Megalabs](https://github.com/dsanchezchu/megalabs-web) - Gestión de muestras de laboratorio**

Ago 2024 – Dic 2024

Java Spring Boot · React

- Sistema para entrega y recolección de muestras de laboratorio; en un equipo de cuatro, implementé la seguridad del frontend, la página de inicio, el dashboard y el módulo de calendario



# Habilidades técnicas
**Lenguajes:** Python, Java, TypeScript, JavaScript, SQL, HTML/CSS

**Frameworks:** Angular, React, FastAPI, Spring Boot, Tailwind CSS

**Datos e IA:** PostgreSQL, MySQL, MongoDB, Supabase, LangChain/LangGraph, Ollama, n8n, Power BI, Power Pivot

**DevOps y pruebas:** Docker, Terraform (AWS), Jenkins, GitHub Actions, Git, pytest, Vitest

**Metodologías y prácticas:** Scrum, Spec-Driven Development (SDD), Behavior-Driven Development (BDD) con Gherkin, Test-Driven Development (TDD)

**Idiomas:** Español (nativo) · Inglés avanzado (lectura técnica fluida)

# Habilidades blandas
**Trabajo en equipo:** reparto tareas, comparto lo que sé y cumplo los acuerdos del equipo

**Orientación al usuario:** escucho a quien usará el sistema y valido con esa persona antes de dar algo por terminado

**Aprendizaje autónomo:** aprendo por mi cuenta las herramientas que un proyecto necesita y las aplico rápido
