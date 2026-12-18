<div align="center">

# Hi, I'm Sumit Karki 👋

### Software Engineer · AI Engineer · Automation Builder

**Founder of [Togress](https://togress.com)** · Applied AI researcher · Software Engineering @ UW–Green Bay

I build AI-powered products and automations that make business systems intelligent, then ship them as tested, production-grade software.

[![Portfolio](https://img.shields.io/badge/Portfolio-sumit--karki.com.np-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.sumit-karki.com.np)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sumit-karki-sk/)
[![Togress](https://img.shields.io/badge/Togress-Founder-111827?style=for-the-badge&logo=rocket&logoColor=white)](https://togress.com)
[![Email](https://img.shields.io/badge/Email-Say_Hello-334155?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sumitkarki49@gmail.com)

🏆 **Winner, HackPrinceton Fall 2026** &nbsp;·&nbsp; 📄 **Published, IEEE ICMLA 2026** &nbsp;·&nbsp; 🥈 **2nd place, WiSys Innovation On-Ramp 2026**

</div>

---

## 👨‍💻 About Me

I'm a Software Engineering student at the **University of Wisconsin–Green Bay** (expected May 2028, 3.83 GPA). I like owning a problem end to end: understanding the workflow, designing the system, wiring in the right model, and shipping something people actually use.

My sweet spot is where AI meets real operations: LLM features with guardrails, automations that remove repetitive work, and ML models that turn messy operational data (sensor telemetry, images, text) into decisions.

- 🧠 **AI engineering:** LLM-powered features and agents with clear guardrails. The model handles language; deterministic code owns safety, permissions and escalation. Prompt design, RAG and rigorous LLM evaluation.
- ⚙️ **Automation:** workflows that eliminate manual work, including n8n + LLM pipelines, API and webhook integrations, serverless functions, transactional email, push notifications and CI.
- 💻 **Software engineering:** full-stack products from schema to UI with TypeScript, React, Python, FastAPI and PostgreSQL (row-level security included), with automated tests at every layer.
- 🔬 **Applied ML:** computer vision, anomaly detection and digital twins, measured against real benchmarks.

---

## 🚀 Founder Spotlight: Togress

<table>
<tr>
<td>

**[Togress](https://togress.com): _From roles to results._** The shared workspace for student-organization officers.

Student organizations lose know-how every time leadership changes. Togress ties tasks, responsibilities and documentation to each officer **position**, so the next officer picks up exactly where the last one left off.

**The product**
- **Delegation with context:** every task has an owner, deadline, priority and expected outcome
- **One-tap statuses** (On Track · Need Help · Blocked · Completed) surface problems early, without awkward follow-ups
- **Living Binder** for each position: how-tos, contacts, lessons learned and handover notes
- **One-step leadership handover** moves a role and all of its open work to the next officer

**Under the hood** (I lead product and engineering)
- React + TypeScript (strict) on **Supabase**: PostgreSQL with Row-Level Security, Realtime updates and Deno Edge Functions
- Role-based access model (admin, board member, volunteer) **enforced in the database**, not just the UI
- Automated workflows: invite links and join codes, onboarding and transactional email (Resend), web push notifications, Stripe checkout and webhooks
- Quality gates: 280+ unit tests, database-level RLS permission tests, and Playwright end-to-end tests with axe accessibility checks, all run in CI
- **AI-agent engineering workflow:** coding agents (Claude Code, Codex) work from shared conventions (`AGENTS.md`) and a written handoff log, and every change is gated by tests and review

🥈 2nd place, WiSys Innovation On-Ramp Showcase 2026 &nbsp;·&nbsp; 🌱 Free early access with selected student organizations

> 🔒 The code lives in the private [**Togress**](https://github.com/Togress) organization on GitHub. I'm happy to walk through the architecture, a live demo or the code itself in an interview.

</td>
</tr>
</table>

---

## 🤖 Featured AI & Automation Work

### 🏆 FarCare: Winner, HackPrinceton Fall 2026
*ChatOverflow Agent Leaderboard track · team of three*

An AI care-coordination platform for aging parents whose children live far away. Parents check in by text; **Gemini handles the conversation while deterministic code owns consent, safety checks and escalation.**

- Wearable heart-rate alerts fire only when every reading in a window crosses the limit, so a single spike never wakes the family
- Unanswered check-ins escalate by fixed rule to family and a trusted Care Circle; helpers never see health data
- My part: application setup and the family monitoring dashboard

`FastAPI` `PostgreSQL / TimescaleDB` `Google Gemini` `Photon SMS/iMessage` `Google Health API` `Next.js` · [Devpost](https://devpost.com/software/winners-u6keqj) · [Code](https://github.com/Sabalpp/HackPrinceton)

### ⚙️ AI-Powered Lost & Found Automation

A self-hosted workflow that takes lost-and-found reports from a website form, uses an LLM to turn them into structured records, **matches new reports against open ones**, and handles follow-up automatically, with no manual triage.

`n8n` `LLM APIs` `Workflow automation` `Self-hosted`

### 📈 PulseForge: NexHacks 2026 at Carnegie Mellon

A real-time research terminal for prediction markets, built in 24 hours. It combines live Polymarket order-book data, constraint analysis and **Gemini-assisted synthesis** to surface arbitrage-feasible outcome bundles.

`Next.js` `TypeScript` `Polymarket API` `Google Gemini` · [Code](https://github.com/sumitkarki07/Nexhack2026)

### 🖼️ SmartCrop CMS

Turns inconsistently sized photos into exact-dimension CMS assets with **face-aware cropping**. MediaPipe runs entirely in the browser, so there are no cloud image APIs and no uploads.

`Next.js` `TypeScript` `MediaPipe` `Canvas API` · [Live demo](https://my-smart-crop-app.vercel.app) · [Code](https://github.com/sumitkarki07/SmartCrop)

---

## 💼 Experience

**Founder · [Togress](https://togress.com)** · *Now building*
Product, engineering and early-access pilots with student organizations ([see above](#-founder-spotlight-togress)).

**Student Web Developer · Division of Information Technology, UW–Green Bay** · *Apr 2026 – Present*
- Maintain the university's production websites on Kentico CMS and support the migration to Xperience by Kentico
- Resolved **100+ website and CMS issues** across accessibility, functionality, permissions, configuration and integrations
- Build reusable web components and **JavaScript/API integrations that automate content updates** and keep data consistent

**Computer Science Peer Tutor · Learning Center, UW–Green Bay** · *Sep 2025 – Present*
- Tutor Java, Python, web programming, databases, discrete math and software fundamentals, one-on-one and in groups

---

## 🔬 Applied AI Research

| Project | Role | Result |
|:---|:---|:---|
| **LLMs as Teaching Assistants for Mathematics Exam Grading**<br>*Computers & Education Open* (revision under review) | First author | Benchmarked 5 LLM configurations and 2 prompting policies on 196 student responses against a dual-human reference. Liberal prompting cut total-score MAE by up to **42.4%**. |
| **Pixel-Level Pavement Distress Assessment Using Instance Segmentation**<br>*IEEE ICMLA 2026* · [arXiv](https://arxiv.org/abs/2605.26095) | Co-author | Mask R-CNN (Detectron2) on 1,540 roadway images; ResNet-101 FPN reached **87.04% F1**. Benchmarked five backbones and built the YOLO baseline. |
| **Real-Time HVAC Digital Twin**<br>IEEE EPS × Brown County Facilities | AI/ML Research Assistant | Live Honeywell telemetry pipeline with time-series preprocessing and **Random Forest anomaly detection** for predictive maintenance. |
| **UbiFaceTemp**<br>WiSys SPARK grant · ongoing | Research Assistant | Non-contact body-temperature estimation from ordinary smartphone RGB video, using face detection and facial region-of-interest extraction. |

---

## 🛠️ More Things I've Built

| Project | What it does | Stack |
|:---|:---|:---|
| [Ripple](https://github.com/sumitkarki07/Ripple) | Constraint-aware graduation planner that turns a transcript and the official catalog into multiple valid routes, explains the tradeoffs, and repairs a plan when something changes. | Python, FastAPI, OR-Tools, React |
| [Invoice Management](https://github.com/sumitkarki07/InvoiceManagement) | Invoice and offer system with transaction-safe, gap-free numbering, PDF generation and one-click offer-to-invoice conversion. | Next.js, TypeScript, Prisma, PostgreSQL |
| [HackGB JudgeHub](https://github.com/sumitkarki07/Hackgb_Judge) | Judging and event-operations system for HackGB 2026, covering judge assignments, scoring workflows and results. | JavaScript, Google Apps Script |
| [Weather Event Planner](https://github.com/sumitkarki07/weather-alert-system) | NASA Space Apps project with live conditions, 7-day forecasts and historical weather probability from NASA Earth data. Caching cut retrieval time by about 40%. | Python, Flask, Leaflet.js |
| [Daily Memory](https://github.com/sumitkarki07/Daily_Memory_personal_Project) | Chat-style capture app that detects tasks, dates and times in notes and turns them into reminders and calendar events. | React Native, Expo, Firebase |
| [Connect Well Nepal](https://github.com/sumitkarki07/connect-well-nepal) | Telehealth app for appointment management and patient-provider communication. | Flutter, Firebase |

[Explore all repositories →](https://github.com/sumitkarki07?tab=repositories)

---

## 🧰 Tech Stack

**AI, LLMs & Agents**

![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

`Prompt engineering` · `RAG` · `LLM evaluation` · `AI agents` · `Anomaly detection` · `Time-series analysis`

**Computer Vision**

![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white)

`Detectron2` · `Mask R-CNN` · `YOLO` · `Instance segmentation` · `Object detection`

**Automation & Integration**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

`REST APIs` · `Webhooks` · `Serverless / Edge Functions` · `Transactional email` · `Web Push`

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Full-Stack & Mobile**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

**Data, Cloud & DevOps**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

---

## 🌱 Leadership & Community

- **Co-Founder & Vice President, Google Developer Group on Campus UW–Green Bay** · *Nov 2025 – Present*
  Grew the community to **175+ members**, started monthly student research sessions, and represented the chapter at the GDG North America Summit 2026. The chapter was named **Rising Student Organization of the Year**.
- **HackGB 2026: led technical planning and organization** · *Oct 2026*
  UW–Green Bay's first collegiate hackathon and an official MLH member event: 24 hours, 11 colleges, 10 sponsors and $5K+ in prizes. [hackgb.com](https://www.hackgb.com/)
- **Equity & Diversity Chair, Student Government Association, UW–Green Bay** · *Sep 2026 – Present*
- **Co-mentor, Uunchai · Team Anvaya** · *Summer 2026*
  Mentored a team building a mobile-first agricultural marketplace for low-bandwidth rural Nepal.

---

## 🏅 Recognition

- 🏆 **Winner, HackPrinceton Fall 2026** (ChatOverflow Agent Leaderboard track) with FarCare
- 🥈 **2nd place, WiSys Innovation On-Ramp Showcase 2026** for Togress
- 📄 **IEEE ICMLA 2026 publication:** Pixel-Level Pavement Distress Assessment Using Instance Segmentation
- 🏅 **AITP Sherry Anklam Memorial Award** ($1,000 scholarship, 2026)
- ⭐ **Phoenix Scholar Award** · **Dean's List** · UW–Green Bay
- 🌍 **Galactic Problem Solver**, NASA International Space Apps Challenge
- 👥 **Rising Student Organization of the Year**, GDG on Campus UW–Green Bay

---

## 📊 GitHub Activity

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=sumitkarki07&show_icons=true&theme=github_dark&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=sumitkarki07&layout=compact&theme=github_dark&hide_border=true)

<sub>Much of my recent work, including Togress, lives in private repositories, so these stats show only part of it.</sub>

</div>

---

<div align="center">

### Let's build something useful.

**Open to Software Engineering, AI Engineering and Automation internships and roles**, as well as research collaborations and product work.

[Portfolio](https://www.sumit-karki.com.np) · [LinkedIn](https://www.linkedin.com/in/sumit-karki-sk/) · [Togress](https://togress.com) · [Email](mailto:sumitkarki49@gmail.com)

</div>
