# Jeffry Anderson Romero Uriol's CV

- Phone: +51 927 760 122
- Email: [jeffry.25.ru@gmail.com](mailto:jeffry.25.ru@gmail.com)
- Location: Trujillo, Peru
- LinkedIn: [jeffry25ru](https://linkedin.com/in/jeffry25ru)
- GitHub: [JeffryRU](https://github.com/JeffryRU)


# Summary
Final-year Computer Science and Systems Engineering student looking for a software development internship. I build end-to-end web applications with Angular, React, FastAPI and PostgreSQL; at **GenOVA** I built a platform that creates educational material with generative AI and exports it as SCORM packages ready for an LMS. I write the specification before the code and never close a feature without a passing test suite and continuous integration.

# Education and Certifications
## **Universidad Privada Antenor Orrego (UPAO)**, Computer Science & Systems Engineering -- Trujillo, Peru
Feb 2022 – present

- Final semester of the degree, with graduation expected in December 2026

- Thesis in progress: the effect of generative AI on the technical quality of virtual learning objects, assessed with ISO/IEC 25010, SCORM and TAM



## **Colegio de Ingenieros del Perú - La Libertad Chapter**, Cert. in Power Pivot and Power BI -- Trujillo, Peru
Jun 2025



# Projects
## **[GenOVA](https://github.com/GenOVA-UPAO/GenOVA) - AI-generated learning material**

May 2026 – present

Angular 22 · FastAPI · Supabase (PostgreSQL + pgvector) · LangChain/LangGraph · Groq / OpenRouter · Docker · SCORM 1.2

- In a two-person team, built most of a platform, already validated with teachers, that lets them generate virtual learning objects with the 5E instructional model and publish them to their LMS (Moodle, Canvas, Chamilo) as **SCORM 1.2** packages, without coding them by hand

- Built the backend in **FastAPI** with 120 REST endpoints, JWT authentication, real-time progress over SSE and multimodal RAG on **pgvector**

- Added agents that automatically validate and repair the generated HTML, with a persistent Redis queue and tracing in **LangSmith**

- Designed the agent *harness* and the repository's spec-driven workflow: no feature is implemented without an approved specification, and none is closed without a passing test suite (pytest, Vitest, BDD) and continuous integration



## **[RSL_RAG](https://github.com/JeffryRU/RSL_RAG) - Local RAG system for systematic reviews**

May 2026 – Jun 2026

FastAPI · ChromaDB · Ollama · n8n · Docker Compose

- Local alternative to NotebookLM that I used for part of my thesis's systematic literature review; it indexes academic PDFs in ChromaDB and queries them with models served by Ollama, with no paid API

- Automated the workflow with **n8n**: it detects pending rows in Google Sheets, queries the RAG service and writes the results back to the sheet



## **[MovieSphere](https://github.com/MovieSphere) - Microservices platform**

Apr 2025 – Jul 2025

Java Spring Boot · TypeScript · Terraform (AWS) · Jenkins · Docker

- Team project with 8 microservices; I owned the infrastructure as code in **Terraform** on AWS and the continuous integration environment with **Jenkins**



## **[EduAccess](https://github.com/Tutoring-and-Academic-Support) - Support for students at academic risk**

Aug 2024 – Dec 2024

Java Spring Boot · Angular

- Platform for teachers to share materials with students at academic risk; in a five-person team, I built per-course comments and tutor notifications in the API, and the landing page and responsive navigation in Angular



## **[Megalabs](https://github.com/dsanchezchu/megalabs-web) - Laboratory sample management**

Aug 2024 – Dec 2024

Java Spring Boot · React

- System for laboratory sample delivery and collection; in a four-person team, I implemented frontend security, the landing page, the dashboard and the calendar module



# Technical Skills
**Programming languages:** Python, Java, TypeScript, JavaScript, SQL, HTML/CSS

**Frameworks:** Angular, React, FastAPI, Spring Boot, Tailwind CSS

**Data and AI:** PostgreSQL, MySQL, MongoDB, Supabase, LangChain/LangGraph, Ollama, n8n, Power BI, Power Pivot

**DevOps and testing:** Docker, Terraform (AWS), Jenkins, GitHub Actions, Git, pytest, Vitest

**Methodologies and practices:** Scrum, Spec-Driven Development (SDD), Behavior-Driven Development (BDD) with Gherkin, Test-Driven Development (TDD)

**Languages:** Spanish (native) · English (advanced, fluent technical reading)

# Soft Skills
**Teamwork:** I split tasks, share what I know and keep the team's agreements

**User focus:** I listen to the people who will use the system and validate with them before calling anything done

**Self-directed learning:** I learn the tools a project needs on my own and put them to use quickly
