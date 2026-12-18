<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Ruan Pereira, Full Stack Developer in Manaus: a git push travels through tests, Docker build and deploy until it is live in production">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Coding%20since-2018%20(age%2013)-B45309?style=flat" alt="Coding since 2018, at age 13">
  <img src="https://img.shields.io/badge/Conecthus-Mid--level%20Full%20Stack-0B1220?style=flat" alt="Instituto Conecthus · Mid-level Full Stack">
  <img src="https://img.shields.io/badge/Smart%20ESD-Peer--reviewed%20paper-166534?style=flat" alt="Smart ESD · Peer-reviewed paper">
  <img src="https://img.shields.io/badge/AI-RAG%20%26%20LLMs%20in%20production-0369A1?style=flat" alt="AI · RAG and LLMs in production">
  <img src="https://img.shields.io/badge/Fucapi-Software%20Engineering-7C3AED?style=flat" alt="Fucapi · Software Engineering">
</p>

I'm a full stack developer from **Manaus, Brazil**, and I've been writing code **since 2018, when I was 13**. I turned that into a career as an intern in 2021, and today I'm a **mid-level developer at Instituto Conecthus**, building enterprise and industrial software end to end: web apps, APIs, dashboards, integrations (SSO, SAP, IoT devices), CI/CD and production deploys. I also build AI into products (RAG, embeddings, vector search, LLM agents), tested and running in production like any other part of the system.

### Where it started

<p align="center">
  <img src="assets/timeline.svg" width="100%" alt="Timeline: 2018 first line of code at 13 modding AoTTG, 2019 to 2021 the Void mod, 2021 intern, 2023 junior developer, 2025 mid-level, 2026 Smart ESD paper">
</p>

I learned to program at **13, modding AoTTG** (*Attack on Titan Tribute Game*), a multiplayer Unity game kept alive by its community. Nobody taught me: I decompiled the game, read code that wasn't mine, broke it and fixed it until it did what I wanted.

From 2019 to 2021 I co-developed **Void**, a C# mod for the game, with a friend: **61 commits** on the in-game **chat command system**, the game manager and the **Photon networking** layer that keeps players in sync. Working inside a ~100k-line decompiled codebase I didn't write, on a real-time multiplayer game, as a teenager.

That's still how I work: read the system, understand how it really behaves, and ship.

### Smart ESD · from the factory floor to a journal

<img src="assets/esd.svg" align="right" width="42%" alt="Digital twin of a production line: one workstation's wrist strap disconnects, it turns red and an alert is raised in 160 ms">

An **IIoT platform that monitors operators' ESD wrist straps in real time** on an electronics manufacturing line: LoRa sensor nodes, RFID operator identification, Python microservices, and a React **digital twin** updated over WebSockets every second. It replaced manual strap checks and took monitoring coverage on the pilot line **from 5% to 100%**.

The project became a peer-reviewed paper that I co-authored:

> **Smart ESD: An IIoT and Digital Twin Cyber-Physical Framework for Real-Time Electrostatic Discharge Monitoring in Electronics Manufacturing Lines**<br>
> *Journal of Computer Science and Technology Studies*, Vol. 8, No. 12 · Nov 2026<br>
> [Read the paper](https://al-kindipublisher.com/index.php/jcsts/article/view/13483) · DOI [10.32996/jcsts.2026.8.21](https://doi.org/10.32996/jcsts.2026.8.21)

<br clear="right">

### AI assistant in production

<img src="assets/assistant.svg" align="left" width="42%" alt="Chat where the assistant queries live data and answers citing the exact section and page of an internal procedure">

I **technically led** the AI built into an industrial client's procurement and approvals platform: screen-focused agents with tools that query live data, and a **per-procedure expert that answers citing the exact section and page** of internal documents (RAG + LLM). Validated with an **evaluation suite and 128 automated tests**.

On the same client I digitized **150+ operating procedures** into executable workflows, built contract dashboards for the Sourcing team, Lean Manufacturing indicators (OEE, losses), **SSO** across systems, **automatic purchase orders posted into SAP**, and a **deploy observability panel** that tracks CI runs and containers for every system.

<br clear="left">

### Ficha do Carro

<img src="assets/ficha.svg" align="right" width="42%" alt="The owner asks when the oil was last changed and the agent answers with date and mileage, citing the service order PDF">

**[fichadocarro.online](https://fichadocarro.online)** keeps every car service order (PDF) in one place and answers questions about the car's history, citing the source documents.

A function-calling agent where sums and comparisons come from **exact SQL, not from the model**; **hybrid search on Qdrant** (local embeddings + BM25 with RRF fusion); and queued PDF extraction (BullMQ) with fallback across Groq, OpenRouter, and Gemini.

<sub>React 19 · Fastify · Prisma · MySQL · Qdrant · Redis · MinIO · Docker</sub>

<br clear="right">

### More things I built

| Project | What it is |
| --- | --- |
| [**MAINTENIX**](https://github.com/ruanssh/MAINTENIX) | Industrial maintenance management: work orders, real-time dashboard, email notifications and PDF reports. React + NestJS + Prisma. |
| **SAP Script Management** | Test scripts and plans for SAP projects: modules, transactions, defects, multi-client approvals, Excel export. *(private)* |
| [**Doca Cakes**](https://docacakes.com.br) | Freelance site for a cake shop in Manaus: every cake in the gallery becomes a ready-made WhatsApp order. Astro, 100% static. |
| [**SleepTime**](https://github.com/ruanssh/sleep-time-ios) | Passive sleep detection on iPhone, no Apple Watch: reads inactivity gaps and logs sleep to HealthKit. Swift. |
| [**wallpaper-engine-mac**](https://github.com/ruanssh/wallpaper-engine-mac) | An open source animated wallpaper engine for macOS. Swift. |

Before Conecthus I spent 3 years at **Salcomp** (intern → developer): computer vision on the production line integrated with the MES, material traceability, and the PHP/SQL systems a high-volume factory runs on.

### Stack

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=ts,react,nodejs,nestjs,python,php,tailwind,astro,prisma,mysql,postgres,redis,docker,kubernetes,githubactions,linux&perline=16" alt="TypeScript, React, Node.js, NestJS, Python, PHP, Tailwind, Astro, Prisma, MySQL, PostgreSQL, Redis, Docker, Kubernetes, GitHub Actions, Linux"></a>
</p>

<p align="center">
  <a href="https://portifolio-ruanssh.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0B1220?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/ruanppereira/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ruanssh/ruanssh/output/github-contribution-grid-snake.svg" width="100%" alt="Snake eating my GitHub contribution grid">
</p>

<sub>Most of my work lives in private repositories under client NDA.</sub>
