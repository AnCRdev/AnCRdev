# Carlos Andree Colquehuanca Rojas

**Full-Stack Software Engineer · SaaS Architecture & AI Systems**  
📍 Puno / Lima, Perú

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/carlos-andree-colquehuanca-rojas-5039a3303)
[![Gmail](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:colquehuancarojascarlosandree@gmail.com)
[![AgendaOdonto Live](https://img.shields.io/badge/AgendaOdonto-Production_SaaS-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white)](https://agendaodonto.pro)
[![Foco IoT Live](https://img.shields.io/badge/Foco_IoT-Live_Demo-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://foco-gray.vercel.app)

---

### Sobre mí

Ingeniero de software full-stack enfocado en diseñar sistemas web escalables, seguros y mantenibles bajo **Arquitectura Hexagonal (Clean / Ports & Adapters)**. Me especializo en construir plataformas **SaaS B2B multi-tenant** de punta a punta — desde modelado relacional y seguridad Zero-Trust hasta interfaces interactivas en React/Three.js, automatización con IA e integración IoT.

- 🚀 **En producción:** **AgendaOdonto** (`agendaodonto.pro`) — plataforma SaaS dental multi-tenant con odontograma 3D y plano de control administrativo aislado.
- 🧱 **Arquitectura & Calidad:** TypeScript estricto, pruebas automatizadas con Vitest y Playwright, contenedores Docker multi-stage y despliegue cloud.
- 🤖 **IA & Automatización:** Agentes de investigación científica, clustering jerárquico (NLP), LLM scoring con Gemini y flujos n8n.

---

### Proyecto Estrella en Producción

#### 🦷 AgendaOdonto SaaS (`agendaodonto.pro`) *(Repositorio privado — producto en producción)*
Plataforma integral de gestión clínica odontológica **multi-tenant** construida con enfoque de arquitectura empresarial:
- **Backend Hexagonal (`NestJS 10` + `TypeScript` + `PostgreSQL 16` + `Prisma 6`):** aislamiento estricto por clínica (`TenancyGuard`), control de ciclo de vida y cupos en `< 1 ms`, SSE en tiempo real, OAuth con Google y auditoría inmutable.
- **Control Plane Aislado (`admin.agendaodonto.pro`):** MFA **TOTP RFC 6238** + cifrado **AES-256-GCM** con `node:crypto`, cookies host-only `__Host-*`, Step-Up TOTP, soporte *Break-Glass* efímero solo lectura, motor de *Health Score*, libro mayor SaaS en centavos y webhooks HMAC firmados (**Stripe**, **Culqi**, **MercadoPago**).
- **Frontend SPA/MPA (`React 18` + `Vite 5` + `Three.js`):** odontograma 3D interactivo, i18n (`es`/`en`/`pt`), aislamiento estricto de bundles y reverse proxy **Nginx** dual con **Cloudflare** y **Northflank**.

---

### Proyectos Públicos Destacados

| Proyecto | Descripción | Stack Clave | Enlaces |
|---|---|---|---|
| **Portal Web Ingeniería de Sistemas** | Plataforma web oficial monorepo para gestión académica, contenidos y extensión de facultad | `NestJS` · `Next.js` · `TypeScript` · `PostgreSQL` · `Docker` · `pnpm` | [Repositorio](https://github.com/AnCRdev/Website-Official-Sistemas) |
| **Foco IoT** | Control de iluminación en tiempo real: microcontrolador **ESP32** haciendo polling a API **FastAPI** y UI animada en React 19 | `ESP32` · `MicroPython` · `FastAPI` · `React 19` · `Framer Motion` | [Repo](https://github.com/AnCRdev/foco) · [Demo](https://foco-gray.vercel.app) |
| **AI Research Hub** | Buscador y organizador de artículos científicos con IA, n8n y *Smart Folders* basadas en **Clustering Jerárquico Aglomerativo (HAC)** | `React 19` · `TypeScript` · `Gemini AI` · `n8n` · `NLP` | [Repositorio](https://github.com/AnCRdev/AI-Research-Hub) |
| **Synapse Mentor (`IAfinal`)** | Agente en Python para búsqueda y análisis académico (`arXiv`, `OpenAlex`, `Crossref`) con scoring Monte Carlo + Gemini y exportación a Sheets/Notion | `Python` · `Flask` · `Gemini AI` · `arXiv` · `Notion API` | [Repositorio](https://github.com/AnCRdev/IAfinal) |
| **SistemaDIT** | Sistema full-stack para gestión de producción y ventas en industria textil con arquitectura contenerizada | `Java 17` · `Spring Boot` · `React` · `PostgreSQL` · `Docker` | [Repositorio](https://github.com/AnCRdev/SistemaDIT) |
| **Mikhuy & KidSegurity** | Aplicaciones móviles nativas Android orientadas a geolocalización gastronómica y seguridad infantil | `Kotlin` · `Android SDK` · `Google Maps` | [Mikhuy](https://github.com/AnCRdev/mikhuy) · [KidSegurity](https://github.com/AnCRdev/kidSegurity1.2) |

---

### Stack Tecnológico

**Frontend**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React_18%2F19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Backend & Arquitectura**  
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

**Datos, Cloud & Testing**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

---

### Estadísticas de GitHub

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=AnCRdev&show_icons=true&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=1F6FEB&text_color=C9D1D9" height="165" alt="Estadísticas de GitHub de AnCRdev" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AnCRdev&layout=compact&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9" height="165" alt="Lenguajes más usados de AnCRdev" />
</p>
