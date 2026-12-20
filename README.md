<div align="center">

# Hi there, I'm Amr Mousa 👋
### Full-Stack Developer with a backend focus — Node.js, Express, PostgreSQL, TypeScript, and systems that hold under concurrency

<img src="https://komarev.com/ghpvc/?username=3mrmousa&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />

<a href="https://linkedin.com/in/3mrmousa" target="_blank">
  <img src="https://skillicons.dev/icons?i=linkedin" width="45" />
</a>

</div>

<br>

## 🚀 About Me

- 🎓 4th-year **Computer Science** student, CS specialization, at **October 6 University (O6U)**
- 💻 **Full-Stack Developer with a backend focus**, based in **Egypt**
- 🎯 I build with **Node.js, Express 5, TypeScript, PostgreSQL, Prisma, Redis, and Socket.IO** — and I can build the React / Next.js side too, so a project ships as one piece
- 🔐 I care about the part that breaks when two requests arrive at once: transactions, row locks, token rotation, session revocation
- 🐳 I run my stacks with **Docker Compose + Nginx** behind a single origin
- 🤖 Comfortable wiring AI into real systems: my graduation project backend validates DICOM studies, calls a separate FastAPI inference service, and stores every analysis session in PostgreSQL — integrating a model into a product, not training one
- 📚 Completed the **Digital Egypt Pioneers Program (DEPI)** — React Frontend Web Developer track
- 🛠️ Learning by building real, full-stack projects rather than just following tutorials

<br>

## 🧩 Languages I Know

<p align="left">
  <img src="https://skillicons.dev/icons?i=cs,cpp,java" />
</p>

## 🌱 Currently Learning

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,go,bash" />
</p>

## 🛠️ Tech I Work With

**Frontend**

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js,ts,bootstrap,tailwind,react,nextjs" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge" height="48" />
  <img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge" height="48" />
</p>

**Backend**

<p align="left">
  <img src="https://skillicons.dev/icons?i=nodejs,express,nestjs" />
  <img src="https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=jsonwebtokens&logoColor=white" height="48" />
</p>

**Databases & ORMs**

<p align="left">
  <img src="https://skillicons.dev/icons?i=mongodb,postgresql,prisma" />
  <img src="https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Drizzle-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black" height="48" />
</p>

**Infrastructure, caching & real-time**

<p align="left">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logoColor=white" height="48" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" height="48" />
</p>

<br>

## 💼 Experience

**Backend Developer (NestJS) — DevOra**

## 🧱 What I've Built

### [SOUT](https://github.com/3mrmousa/SOUT) — real-time messaging platform (web + Android)
A 3-app monorepo: Next.js 16 web client, Capacitor 8 Android app, and an Express 5 + TypeScript server.
- Auth that survives multiple devices: JWT access tokens plus SHA-256 single-use refresh-token rotation inside a PostgreSQL transaction using `FOR NO KEY UPDATE` row locks, with a `tokenVersion` column that revokes every session at once.
- Multi-session presence through a modular Socket.IO gateway, one room per session, `force_logout` on revocation.
- Runs as 5 Docker Compose services (Nginx, client, server, PostgreSQL 16, Redis 7) behind one same-origin Nginx gateway that also proxies the WebSocket upgrade.

### [Wasla](https://github.com/3mrmousa/Wasla) — 1-on-1 WebRTC calls with no accounts
- 9-digit rooms generated with `node:crypto`, with a `WAITING → ACTIVE → CLOSED` lifecycle stored in PostgreSQL and a 24-hour TTL on unused rooms.
- Express 5 + Socket.IO handle signaling only; audio, video and screen share go peer-to-peer over WebRTC with STUN/ICE, and screen sharing swaps tracks live via `RTCRtpSender.replaceTrack()`.
- Layered `routes → controller → service → repository` with Zod validation and one error middleware; a single Compose command brings up PostgreSQL, the API and the client behind Nginx.

### [MealBridge](https://github.com/3mrmousa/MealBridge) — food-waste platform where claiming is concurrency-safe
- Express 5 + TypeScript + Prisma + PostgreSQL + Redis + Socket.IO, with role-based access for donors, recipients, volunteers and admins.
- Claiming a donation runs `SELECT ... FOR UPDATE`, so two recipients cannot take the same meal; cancellations restore the whole multi-hop chain, and a volunteer can hold only one active delivery.
- Token versioning for session revocation, plus real-time chat channels locked to the delivery lifecycle.

### [PressIt](https://github.com/3mrmousa/PressIt) — image compression with plans and limits
- Express 5 + TypeScript API, a Next.js 16 client and a separate admin dashboard; Sharp compresses server-side and binary-searches the quality setting to hit a target file size.
- Tiered plans with daily compression limits, OTP email verification (6-digit codes hashed with SHA-256 and stored in Redis with a 10-minute TTL), Google OAuth, and JWTs in httpOnly cookies.

### Graduation project — knee MRI abnormality analysis (RSNA)
- Backend for a knee-MRI analysis system: it validates incoming DICOM studies, calls a separate FastAPI inference service, and persists each analysis session and its result in PostgreSQL.
- The model runs as its own service, so the backend owns study intake, session state and storage rather than the inference itself. *(Repo is private, so there is no link here.)*

**Also on this profile**

- **Dr. Nagham** — clinic website built for a real client (Next.js).
- **ahwa**, **fahm**, **honey-and-hibiscus**, **olive-and-ember** — Arabic-first, RTL restaurant and café templates (Next.js, Tailwind CSS v4, GSAP).
- **CareerHub-Backend**, **Nizak** — Express + Prisma APIs.

<br>

## 🏆 Certifications

<table>
<tr>
<td width="60%">

**Software Development — React Frontend Web Developer**
Digital Egypt Pioneers Program (MCIT) · Jun–Dec 2025

</td>
<td width="40%" align="center">

`Certificate of Achievement`

</td>
</tr>

<tr>
<td width="60%">

**Business English Track — Round 3**
Digital Egypt Pioneers Initiative, delivered by SYE English Community · Jun–Dec 2025

</td>
<td width="40%" align="center">

`Certificate of Completion`

</td>
</tr>

<tr>
<td width="60%">

**Database Design Fundamentals for Software Engineers**
Educative · 8 hours

</td>
<td width="40%" align="center">

[🔗 Verify](https://www.educative.io/verify-certificate/99FJNLVDWZ)

</td>
</tr>

<tr>
<td width="60%">

**Database Design and Basic SQL in PostgreSQL**
University of Michigan, via Coursera — *Postgres for Everybody*

</td>
<td width="40%" align="center">

[🔗 Verify](https://coursera.org/share/7ea75aa1274d28f70ce27caeb3d0faa1)

</td>
</tr>

<tr>
<td width="60%">

**Learn HTTP Servers in TypeScript**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/d3296948-f8ff-4bd5-a1bf-a9253f0347d0" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/d3296948-f8ff-4bd5-a1bf-a9253f0347d0.jpeg?v=1786982662" width="180" alt="Boot.dev Learn HTTP Servers in TypeScript certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn HTTP Clients in TypeScript**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/eca1036a-680a-496e-be15-ebc7b9b6264e" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/eca1036a-680a-496e-be15-ebc7b9b6264e.jpeg?v=1787578035" width="180" alt="Boot.dev Learn HTTP Clients in TypeScript certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Introduction to Python Course Certificate**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/a8579c78-858b-4e8b-b259-f490ea794bce" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/a8579c78-858b-4e8b-b259-f490ea794bce.jpeg?v=1787735425" width="180" alt="Introduction to Python Course Certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn Linux**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/65ba4c8d-f0c4-4f9b-bea8-fd6a0b74dca4" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/65ba4c8d-f0c4-4f9b-bea8-fd6a0b74dca4.jpeg?v=1788350141" width="180" alt="Boot.dev Learn Linux certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn Git**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/767e60c6-32b2-42b6-a082-35cc5d50fadf" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/767e60c6-32b2-42b6-a082-35cc5d50fadf.jpeg?v=1788802981" width="180" alt="Boot.dev Learn Git certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn Object Oriented Programming in Python**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/cf61849b-aeff-48e3-90a4-01acd61fad36" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/cf61849b-aeff-48e3-90a4-01acd61fad36.jpeg?v=1789581476" width="180" alt="Boot.dev Learn Object Oriented Programming in Python certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn Go**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/6e25e133-10e3-41e5-8dfa-5dc5e6d95fb6" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/6e25e133-10e3-41e5-8dfa-5dc5e6d95fb6.jpeg?v=1790905327" width="180" alt="Boot.dev Learn Go certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn HTTP Clients in Go**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/bcf9d13f-64cc-40b0-8c68-88879e85d782" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/bcf9d13f-64cc-40b0-8c68-88879e85d782.jpeg?v=1791151948" width="180" alt="Boot.dev Learn HTTP Clients in Go certificate" />
</a>

</td>
</tr>

<tr>
<td width="60%">

**Learn HTTP Servers in Go**
Boot.dev

</td>
<td width="40%" align="center">

<a href="https://www.boot.dev/certificates/cf500b25-bda5-46d8-8521-9cc1fcff29ef" target="_blank">
  <img src="https://qvault-webapp-dynamic-assets.storage.googleapis.com/certificates/cf500b25-bda5-46d8-8521-9cc1fcff29ef.jpeg?v=1791308499" width="180" alt="Boot.dev Learn HTTP Servers in Go certificate" />
</a>

</td>
</tr>

</table>

<br>

## 🌐 Connect With Me

<p align="center">
  <a href="https://linkedin.com/in/3mrmousa" target="_blank">
    <img src="https://skillicons.dev/icons?i=linkedin" width="50" />
  </a>
  <a href="mailto:heyamrmousa@gmail.com" target="_blank">
    <img src="https://skillicons.dev/icons?i=gmail" width="50" />
  </a>
</p>

<p align="center">
  📧 <a href="mailto:heyamrmousa@gmail.com">heyamrmousa@gmail.com</a> &nbsp;|&nbsp; 📱 +20 101 505 2567
</p>

<div align="center">

*Always open to feedback, collaboration, and interesting projects.*

</div>

<br>

## 📝 Draft changelog (delete this section before publishing)

Nothing was removed. These are the only changes, with the old wording quoted so you can put it back.

1. **Headline** — was `### Frontend Developer building full-stack projects | React, Next.js, Node.js & TypeScript` → now `### Full-Stack Developer with a backend focus — Node.js, Express, PostgreSQL, TypeScript, and systems that hold under concurrency`.
2. **About Me, line 2** — was `- 💻 Frontend & Web Developer based in **Egypt**` → now `- 💻 **Full-Stack Developer with a backend focus**, based in **Egypt**`.
3. **About Me, line 3** — was `- 🎯 Focused on **React, Next.js, TypeScript, Tailwind CSS**, and building clean, well-structured UI` → now the Node / Express / PostgreSQL line. React and Next.js stay in it, in the second half.
4. **About Me, line 4** — was `- 🧠 Also comfortable with **backend fundamentals** — Node.js, Express, and database design` → now the transactions / row locks / token rotation line, which SOUT and MealBridge both back in code.
5. **Added** — one About Me bullet (Docker + Nginx), an "Infrastructure, caching & real-time" badge row, and the "What I've Built" section with four projects and a short list of the rest.
6. **Added at your request** — Zustand and TanStack Query badges in the Frontend row, and a NestJS badge in the Backend row. NestJS is not attached to any project here: there is no NestJS repo yet. Its real home is the Experience section near the top.
7. **Added at your request** — one About Me bullet and a graduation-project entry: DICOM validation, a separate FastAPI inference service, and each analysis session stored in PostgreSQL. Worded as integrating an AI service into a real system, not as training models. No repo link on it, because that repo is private.
8. **Added at your request** — a short Experience section: `Backend Developer (NestJS) — DevOra`, in your own wording. No dates, no responsibilities, no numbers. You said the details get filled in when you finish it, so it stays that light.
9. **Untouched** — Languages, Currently Learning, the Frontend / Backend / Databases badge rows, all 12 certifications with their links, Connect With Me, and the email and phone line.

