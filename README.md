<div align="center">

<img src="assets/banner.svg" alt="Kadir Barquet Bravo — Full-Stack Developer, backend-first" width="100%"/>

<br/>

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-kadir--barquet--portfolio.vercel.app-6366f1?style=for-the-badge&labelColor=1e1b4b)](https://kadir-barquet-portfolio.vercel.app/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kadir--barquet--bravo-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/kadir-barquet-bravo/)
[![Email](https://img.shields.io/badge/Email-barquetbravokadir%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white&labelColor=0d1117)](mailto:barquetbravokadir@gmail.com)
![Location](https://img.shields.io/badge/Guayaquil,_Ecuador-UTC--5-22c55e?style=flat-square&labelColor=0d1117)
![Open to remote](https://img.shields.io/badge/Open_to-remote_roles-f59e0b?style=flat-square&labelColor=0d1117)

</div>

---

## 👋 About me

I'm a **backend-first full-stack developer**. I build web systems that handle money, bookings and personal data, so I care less about the happy path and more about what happens when something goes wrong: a user clicks **Pay** twice, two buyers grab the last item at once, someone changes an ID in the URL.

| | |
|---|---|
| 🎯 **Focus** | Transactional systems · idempotency · data consistency under concurrency · role-based access control |
| 🛠️ **Main stack** | Python / Django · Node.js / Express · React · PostgreSQL |
| ✅ **How I ship** | Server-side controls, automated tests and CI before the deploy — not after the incident |
| 🤖 **AI in my workflow** | I use AI agents (Copilot, Claude Code) to move faster; every change goes through my own review, tests and security checks |
| 📍 **Looking for** | Remote backend or full-stack roles |

---

## 🚀 Featured projects

Four production deployments, each one built around a real engineering problem rather than a CRUD tutorial.

<table>
<tr>
<td width="50%" valign="top">

### 🎓 [ApruebaYA](https://github.com/Kadir011/ApruebaYA-Proyecto-Grado)
**Tutoring marketplace + AI exam simulations** · *Thesis project*

Connects Ecuadorian university students with tutors and turns each session's material into practice exams.

- **FastAPI microservice** isolates AI generation (DeepSeek, Grok) from the Django core, with async `httpx`
- **Human-in-the-loop:** tutors edit, approve or reject AI content before students see it
- Simulated **escrow payments**: tutor share calculated automatically, funds released by an admin with audit trail
- **Geo-restriction** by IP · **38 tests** (unit, integration and functional)

`Django 5.2` `FastAPI` `PostgreSQL` `Supabase` `Railway`

[**🌐 Live demo**](https://subjectsupport-latammvp-production.up.railway.app/) · [**📄 Code**](https://github.com/Kadir011/ApruebaYA-Proyecto-Grado)

</td>
<td width="50%" valign="top">

### 🛒 [MySupermarket](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado)
**POS + online store on one inventory**

The in-store register and the web shop share the same stock, prices and customers in real time.

- **Idempotent checkout:** UUID key with a `UNIQUE` constraint — a double click never creates two sales
- **No overselling:** `select_for_update()` + atomic `F()` updates + `CHECK (stock >= 0)`
- **Role-aware Gemini assistant** on web and WhatsApp (HMAC-verified webhook)
- RFM segmentation and market-basket analysis · security audit · **34 tests** · CI with `pip-audit`

`Django 5.2 LTS` `PostgreSQL` `Docker` `Gemini` `Render`

[**🌐 Live demo**](https://my-supermarket-6l71.onrender.com/) · [**📄 Code**](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 [ChatBot Survey Platform](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos)
**Research platform on AI chatbot use in education**

Role-based surveys for students and teachers, statistics, Excel export and a personal AI analysis.

- **Repository · Factory · Strategy · Observer** — moved from MongoDB back to PostgreSQL without touching services
- **Two-layer idempotency:** per-user `Idempotency-Key` cache + `UNIQUE (user, day)` index
- AI insight generated **in the background** through domain events, never blocking the request
- Security audit (IDOR, mass assignment, rate limiting) · **108 tests** · GitHub Actions CI

`React 19` `Express 5` `PostgreSQL (Neon)` `Gemini` `Vercel + Render`

[**🌐 Live demo**](https://chatbot-surveys-frontend.vercel.app/) · [**📄 Code**](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos)

</td>
<td width="50%" valign="top">

### 💼 [Personal portfolio](https://github.com/Kadir011/Portafolio-Fullstack-KadirBarquet)
**Next.js site with a working backend**

Not a template: the contact form is a real feature with storage and notifications.

- **Next.js App Router** with Server Components and a Route Handler for the contact API
- Messages stored in **PostgreSQL (Supabase)** and notified by email through **Mailgun**
- Animations orchestrated with **anime.js** scopes per component, cleaned up on unmount
- Fully typed with **TypeScript**

`Next.js 16` `TypeScript` `Tailwind CSS 4` `Supabase` `Vercel`

[**🌐 Live site**](https://kadir-barquet-portfolio.vercel.app/) · [**📄 Code**](https://github.com/Kadir011/Portafolio-Fullstack-KadirBarquet)

</td>
</tr>
</table>

<details>
<summary><strong>📂 More projects</strong></summary>

<br/>

| Project | What it is | Stack |
|---|---|---|
| [Asistente Cultural](https://github.com/Kadir011/Asistente-Cultural) | Travel assistant with an AI chatbot, cultural library and useful phrases · *in development* | Django · Gemini · PostgreSQL |
| [Spotify EDA & ML](https://github.com/Kadir011/spotify-eda-ml-popularity-prediction) | Popularity prediction on 4,831 tracks; a class-balanced logistic regression reached AUC 0.707 after a biased random forest was rejected | pandas · scikit-learn · Colab |
| [Breakout Hand Tracking](https://github.com/Kadir011/BreakOut-Game-Hand-Detector) | Classic Breakout controlled with your hand through the webcam, at 60 FPS | Python · OpenCV · MediaPipe · pygame |
| [Movie Reviews API](https://github.com/Kadir011/API-Rese-as-Peliculas-Expressjs) | REST API for movies and reviews | Node.js · Express |
| [Product Management](https://github.com/Kadir011/Gesti-n-Productos-Django-React) | Product CRUD with a separate API and SPA | Django · React |

</details>

---

## 🧠 How I engineer

| Principle | What it looks like in my code | Where to see it |
|---|---|---|
| **Idempotency by default** | Every critical `POST` is safe to retry; the database, not the UI, has the last word | [MySupermarket](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado) · [ChatBot Survey](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos) |
| **Correct under concurrency** | Row locks, atomic updates and `CHECK` constraints instead of read-modify-write | [MySupermarket](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado) |
| **Security on the server** | Ownership checks, allow-listed fields, rate limiting, generic errors, secrets out of Git | [ChatBot Survey](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos) · [MySupermarket](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado) |
| **AI as a component, not an oracle** | AI runs behind its own service or event, gets the least data it needs, and humans review what matters | [ApruebaYA](https://github.com/Kadir011/ApruebaYA-Proyecto-Grado) · [ChatBot Survey](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos) |
| **Tested and automated** | Unit and functional tests on the critical flows, CI on every push | All featured projects |

---

## 🧰 Tech stack

<div align="center">

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=postgresql&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

**Testing, DevOps & Cloud**

![Django TestCase](https://img.shields.io/badge/Django_TestCase-092E20?style=for-the-badge&logo=django&logoColor=white)
![node:test](https://img.shields.io/badge/node:test-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**AI integration**

![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=for-the-badge&logoColor=white)

</div>

---

## 📊 GitHub stats

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=Kadir011&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Kadir's GitHub stats" height="165"/>
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Kadir011&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" height="165"/>

</div>

---

## 🔭 Currently

- 🔐 Hardening my projects with security audits, server-side tests and CI pipelines
- 🧱 Going deeper into software architecture and production design patterns
- 🤖 Integrating LLMs as isolated, least-privilege components with human review
- 🛒 Applying what I learn back into my featured projects, one release at a time

---

<div align="center">

*"First, solve the problem. Then, write the code."*

<sub>Have a role or a project in mind? <a href="mailto:barquetbravokadir@gmail.com">Email me</a> or reach out on <a href="https://www.linkedin.com/in/kadir-barquet-bravo/">LinkedIn</a>.</sub>

</div>