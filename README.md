<div align="center">

```
██╗  ██╗ █████╗ ██████╗ ██╗██████╗
██║ ██╔╝██╔══██╗██╔══██╗██║██╔══██╗
█████╔╝ ███████║██║  ██║██║██████╔╝
██╔═██╗ ██╔══██║██║  ██║██║██╔══██╗
██║  ██╗██║  ██║██████╔╝██║██║  ██║
╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝ ╚═╝╚═╝  ╚═╝
```

### Kadir Barquet Bravo

**Full-Stack Developer** · Backend-first · Django · Node.js · React

Building production-grade transactional systems — end-to-end idempotency, RBAC, and clean REST APIs.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kadir-barquet-bravo/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kadir011)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:barquetbravokadir@gmail.com)

</div>

<br>

## About Me

```python
class Developer:
    def __init__(self):
        self.name = "Kadir Barquet Bravo"
        self.role = "Full-Stack Developer"
        self.location = "Guayaquil, Ecuador"
        self.languages = ["Python", "JavaScript"]
        self.backend = ["Django", "FastAPI", "Node.js", "Express.js"]
        self.frontend = ["React", "HTML", "CSS", "Tailwind CSS"]
        self.databases = ["PostgreSQL", "Supabase"]
        self.focus = [
            "end-to-end idempotency",
            "data consistency under concurrency",
            "production-ready architecture",
        ]
        self.workflow = "AI-assisted development (Copilot, Claude Code) with own review & validation"

    def currently(self) -> str:
        return "always learning, always shipping"
```

<br>

## Tech Stack

<div align="center">

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Architecture & Security**

![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge&logo=fastapi&logoColor=white)

**Testing**

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**Data & Infra**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

<br>

## Featured Projects

<table>
<tr>
<td width="100%">

### 🎓 [ApruebaYA](https://github.com/Kadir011/ApruebaYA-Proyecto-Grado) — *Flagship / Thesis Project*

Web platform connecting Ecuadorian university students with qualified tutors, automatically generating AI-powered exam simulations from each session's material.

**Highlights:** standalone FastAPI microservice acting as an orchestration layer for AI-generated simulations (DeepSeek, Grok), decoupling business logic from external model consumption · automatic geographic access restriction by IP · tutor review flow before publishing AI-generated content

`Python` `Django` `FastAPI` `PostgreSQL` `Supabase` `Bootstrap 5`

**[🌐 Live Demo](https://subjectsupport-latammvp-production.up.railway.app/)**

</td>
</tr>
<tr>
<td width="100%">

### 🛒 [MySupermarket](https://github.com/Kadir011/Sistema-de-Ventas-Supermercado)

Full-stack POS + e-commerce platform running on the same database, with end-to-end idempotency, an expiring discount engine, and an inventory-aware AI chatbot.

**Highlights:** idempotency via unique UUID + database-level constraint · simulated checkout with card validation (Luhn algorithm) and masked card data · Strategy, Singleton and Builder patterns · Gemini AI chatbot with role-based prompts · automated test coverage (Pytest, Django TestCase)

`Python` `Django` `PostgreSQL` `Supabase` `Tailwind CSS` `Docker` `Pytest`

**[🌐 Live Demo](https://my-supermarket-6l71.onrender.com/)**

</td>
</tr>
<tr>
<td width="100%">

### 🤖 [ChatBot Survey Platform](https://github.com/Kadir011/Sistema-de-Encuestas-para-Chatbots-Academicos)

Platform centralizing role-based surveys (student/teacher) on AI chatbot usage in education, with enriched statistics and Excel export.

**Highlights:** Repository + Factory + Observer layered architecture · idempotency via HTTP header + unique index · automatic retry with exponential backoff on deadlocks

`React` `Node.js` `Express` `PostgreSQL (Neon)` `Tailwind CSS`

**[🌐 Live Demo](https://chatbot-surveys-frontend.vercel.app/)**

</td>
</tr>
<tr>
<td width="100%">

### 🎭 [Asistente Cultural](https://github.com/Kadir011/Asistente-Cultural) — *In Progress*

Django-based cultural assistant web app, currently under local development.

`Python` `Django`

</td>
</tr>
</table>

<br>

## GitHub Stats

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=Kadir011&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Kadir's GitHub Stats" />

<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Kadir011&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />

</div>

<br>

## Currently

- 🔨 Building full-stack web applications with **React + Django / Express**
- 📡 Designing and consuming **REST APIs**
- 🗄️ Working with **PostgreSQL** and **Supabase**
- 🧪 Backing critical flows with **automated testing** (Pytest, Django TestCase)
- 🤖 Using AI agents (Copilot, Claude Code) as part of my dev workflow — always under my own review and validation
- 📚 Deepening knowledge in software architecture and production-grade design patterns

<br>

<div align="center">

*"First, solve the problem. Then, write the code."*

⭐ **If you find any of my projects useful, consider giving them a star!** ⭐

</div>
