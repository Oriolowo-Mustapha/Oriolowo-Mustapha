<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=30&duration=2800&pause=2000&color=A855F7&center=true&vCenter=true&width=940&lines=Hey+there!+I'm+Mustapha+Oriolowo+%F0%9F%91%8B;Software+Engineer;3x+Hackathon+Winner+%F0%9F%8F%86;Building+reliable+systems+%26+AI+products+for+Africa+%F0%9F%9A%80" alt="Typing SVG" />
</div>

<div align="center">

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/oriolowo-mustapha)
  [![Twitter](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Apha_Base)
  [![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://oriolowomustapha.me)
  [![WakaTime](https://img.shields.io/badge/WakaTime-000000?style=for-the-badge&logo=wakatime&logoColor=white)](https://wakatime.com/@Oriolowo_Mustapha)

  ![Hackathon Wins](https://img.shields.io/badge/Hackathon_Wins-3-A855F7?style=for-the-badge&logo=trophy&logoColor=white)
  ![Podium Finishes](https://img.shields.io/badge/Podium_Finishes-3_for_3-FFD700?style=for-the-badge)

  **I design and build dependable backends and AI-powered products for real problems in African agritech, fintech and developer tooling.**

</div>

---

## 👨‍💻 About Me

I'm a **software engineer** and a third-year Computer Science student at the **Federal University of Agriculture, Abeokuta (FUNAAB)**. I have 3+ years of hands-on experience building APIs and web products, and my default approach is simple: get the architecture right first, then ship quickly on top of it.

My core stacks are **C# / .NET (ASP.NET Core)** and **TypeScript / Node.js (Express)**, structured with **Clean Architecture, CQRS and MediatR** so that systems stay testable and easy to change as they grow. I work comfortably across the stack and have coordinated frontend and backend efforts in team builds, agreeing API contracts early so everyone can move in parallel.

In 2026 I have won **three hackathons**, each with a podium finish, building AI products for farmers and developers. Outside hackathons, I'm the backend engineer behind **InstaSafe**, a live escrow platform for Nigerian social commerce.

| | |
|:--|:--|
| 🎯 **Role** | Software Engineer |
| 🎓 **Education** | Computer Science, FUNAAB (3rd year) |
| ⏳ **Experience** | 3+ years |
| 🧰 **Core stack** | C# / .NET · TypeScript / Node.js · PostgreSQL · MongoDB |
| 🏗️ **Engineering style** | Clean Architecture · CQRS · MediatR · well-tested APIs |
| 🌍 **Domains** | Agritech · Fintech · AI developer tooling |
| 🏆 **Track record** | 3x hackathon winner (2026) |
| 🔨 **Currently building** | [AgroGuardian AI](https://github.com/Oriolowo-Mustapha/AgroGuardian_AI) · [InstaSafe](https://github.com/Oriolowo-Mustapha/Insta-Safe----Backend) |

### How I build

- **Architecture first.** Layered Clean Architecture with one command or query plus a validator per operation, so features stay isolated and easy to test.
- **AI where it helps, determinism where it matters.** I use LLMs and vision models to understand messy input, while validators and business rules make every final decision. In InstaSafe, the AI never moves money or writes state.
- **Production habits.** Containerised builds, background workers with a transactional outbox, structured logging and telemetry, and a real test suite.
- **Contracts over guesswork.** Clear API documentation and response envelopes, so frontend teams can integrate without waiting on me.

---

## 🏆 Hackathon Wins

> Three hackathons, three podium finishes, all in 2026.

| # | Hackathon | Project | Result | Built With | Links |
|:-:|-----------|---------|--------|------------|-------|
| 1 | **G-SPARK SUMMIT 1.0**<br>FUNAAB, Abeokuta · 16 May 2026 | **AgroGuardian AI** | 🥉 **2nd Runner-Up** | Node.js, TypeScript, Express 5, React 19, MongoDB, Redis, BullMQ, Gemini, GPT-4o | [Repo](https://github.com/Oriolowo-Mustapha/AgroGuardian_AI) · [Live](https://agroguardian-frontend.vercel.app/) |
| 2 | **Hacktoberfest Hack Day Abeokuta**<br>Build54 Africa Foundation × Major League Hacking | **PatchSignal** | 🏆 **Best Open-Source AI Project** | TypeScript, React, Python, Gemini | [Live](https://patchsignal-o.vercel.app/login) |
| 3 | **DevFest Abeokuta Buildathon** | **FarmHand**<br>(Team HackForge) | 🥉 **3rd Place** | .NET 8 (C#), Clean Architecture, African speech models | [Repo](https://github.com/Oriolowo-Mustapha/Team-HackForge) · [Live](https://team-hack-forge.vercel.app/) |

<!-- TODO: add the PatchSignal repo link to row 2, and the FarmHand pitch deck / demo links to row 3 -->

<details>
<summary><b>🌾 AgroGuardian AI · G-SPARK SUMMIT 1.0 (2nd Runner-Up)</b></summary>
<br>

A multi-LLM precision-agriculture platform that helps smallholder farmers diagnose problems early, understand climate risk and build financial resilience.

- **AI diagnostics:** multimodal image diagnosis with Gemini and GPT-4o vision, using fallback routing, Zod schema enforcement and a JSON-repair parser for reliable structured output
- **Climate risk engine:** 5-factor risk scoring (drought, flood, heat, pest, disease) conditioned on soil and irrigation, rolled into a 0-100 farm resilience score
- **Carbon MRV:** photo verification using EXIF GPS and timestamps, additionality rules and a carbon credit ledger
- **Livestock management:** lifecycle workers, plus breeding and feeding schedules
- **Backend:** Node.js, TypeScript, Express 5, MongoDB/Mongoose, Redis, BullMQ, JWT + Google OAuth, RBAC (Farmers, Vets, Admins), Cloudinary
- **Frontend:** React 19, Vite, TanStack Query, Zustand, Tailwind CSS v4

🔗 [Repository](https://github.com/Oriolowo-Mustapha/AgroGuardian_AI) · [Live app](https://agroguardian-frontend.vercel.app/)

</details>

<details>
<summary><b>🛡️ PatchSignal · Hacktoberfest Hack Day Abeokuta × Build54 (Best Open-Source AI Project)</b></summary>
<br>

**Evidence-based verification for AI-generated code fixes.** AI tools can propose bug fixes in seconds, but how do you know a fix actually solves the problem without introducing new ones? PatchSignal adds an independent verification layer between "the AI says it's fixed" and "we have evidence that it works."

- Takes a repository and a bug report, investigates the codebase and establishes how the bug manifests
- Runs reproducible checks against the affected behaviour and the proposed fix, capturing test output, logs and relevant code changes
- Produces a clear verdict: **Reproduced**, **Not Reproduced** or **Inconclusive**, backed by evidence
- Separates infrastructure failures and incomplete investigations from genuine verification results
- **Built with:** TypeScript, React, Python, Gemini

🔗 [Live workspace](https://patchsignal-o.vercel.app/login)

</details>

<details>
<summary><b>🐄 FarmHand · DevFest Abeokuta Buildathon (3rd Place)</b></summary>
<br>

A livestock health platform for poultry, goat, sheep and cattle farmers. A farmer records a concern by voice, photo or text, gets a clear urgency triage, keeps a case file and can bring in a vet.

- **Report it their way:** voice notes in the farmer's own language, photos or quick text, backed by African speech models
- **Honest triage:** suggests how urgent a report looks and always states where each result came from (an AI model, a transparent rule-based fallback, or the farmer's own entry). Triage is never presented as a diagnosis.
- **Case files:** actions, follow-ups and prevention notes on one timeline per animal or flock
- **Vet access:** remote review or farm visit requests, with the vet's fee shown before payment
- **Built for the field:** installable on a phone's home screen, with drafts kept when the signal drops
- **Backend:** .NET 8 (C#) with Clean Architecture

🔗 [Repository](https://github.com/Oriolowo-Mustapha/Team-HackForge) · [Live MVP](https://team-hack-forge.vercel.app/)

</details>

---

## 🔨 Currently Building

<table>
<tr>
<td width="50%" valign="top">

### 💸 InstaSafe
**Escrow API for Nigerian social commerce.** Vendors sell over WhatsApp, buyers pay into escrow, and money is released only on delivery confirmation (rider OTP or buyer code), with disputes, admin moderation and automatic release behind it.

- Order lifecycle with side exits for refunds, disputes and cancellations
- AI-assisted **WhatsApp order bot** where the LLM only *proposes* and validators decide
- Three audience-specific DTO shapes, pinned by reflection tests so PII can't leak onto public endpoints
- Transactional outbox with background workers for publishing and auto-release
- **222 passing xUnit tests** across unit, domain and integration suites

**Stack:** .NET 10 · Clean Architecture · MediatR · FluentValidation · EF Core + PostgreSQL · Paystack · Groq · Azure App Service · Serilog + Application Insights

🔗 [Backend repo](https://github.com/Oriolowo-Mustapha/Insta-Safe----Backend) · [Live app](https://instasafe-six.vercel.app)

</td>
<td width="50%" valign="top">

### 🌾 AgroGuardian AI
**Precision-agriculture platform for smallholder farmers**, and the project that won me my first hackathon podium at G-SPARK. I'm continuing to build it out beyond the hackathon.

- Multimodal crop and livestock diagnostics with multi-LLM fallback routing
- Climate risk engine and 0-100 farm resilience score
- Carbon credit ledger with photo-verified MRV
- Role-based access for farmers, vets and admins

**Stack:** Node.js · TypeScript · Express 5 · React 19 · MongoDB · Redis · BullMQ · Gemini · GPT-4o

🔗 [Repository](https://github.com/Oriolowo-Mustapha/AgroGuardian_AI) · [Live app](https://agroguardian-frontend.vercel.app/)

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

### **Languages**
<div align="center">

  ![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

</div>

### **Backend & Frameworks**
<div align="center">

  ![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
  ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
  ![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
  ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

</div>

### **Frontend**
<div align="center">

  ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
  ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
  ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

### **Databases**
<div align="center">

  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
  ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
  ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

### **AI & LLMs**
<div align="center">

  ![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
  ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

</div>

### **Cloud, DevOps & Tools**
<div align="center">

  ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
  ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
  ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
  ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
  ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
  ![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
  ![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

</div>

### **Architecture & Patterns**
<div align="center">

  ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-A855F7?style=for-the-badge)
  ![CQRS](https://img.shields.io/badge/CQRS-A855F7?style=for-the-badge)
  ![MediatR](https://img.shields.io/badge/MediatR-A855F7?style=for-the-badge)
  ![Repository + Unit of Work](https://img.shields.io/badge/Repository_+_Unit_of_Work-A855F7?style=for-the-badge)
  ![Transactional Outbox](https://img.shields.io/badge/Transactional_Outbox-A855F7?style=for-the-badge)

</div>

---

## 🌟 More Projects

| Project | What it does | Stack |
|---------|--------------|-------|
| **AjoCore** | Digitises Ajo/Esusu cooperative savings (rotating, accumulated and personal cycles) with Nomba virtual accounts, HMAC-verified webhooks and automated payouts | .NET 10, Clean Architecture, CQRS, EF Core, PostgreSQL, Hangfire |
| **VeriLens** | Multimodal fake-news detection platform combining LLM analysis with web-search verification | Node.js, TypeScript, GPT-4o-mini, Gemini, SerpAPI, Cloudinary |
| **SkillMatrix 2.0** | Gamified skills assessment platform with AI-assisted evaluation and sandboxed code execution | ASP.NET Core 8, React, Groq, Judge0, Hangfire |

<!-- TODO: add repo links to the projects above, and delete any rows you'd rather not show publicly -->

<div align="center">

  [![Portfolio](https://img.shields.io/badge/View_My_Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://oriolowomustapha.me)

</div>

---

## 📊 GitHub Stats

<div align="center">

  <img src="https://github-readme-stats.vercel.app/api?username=Oriolowo-Mustapha&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="GitHub Stats" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Oriolowo-Mustapha&layout=compact&theme=radical&hide_border=true" alt="Top Languages" height="170"/>

</div>

<div align="center">

  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Oriolowo-Mustapha&theme=radical&hide_border=true" alt="GitHub Streak" />

</div>

---

## ⏱️ WakaTime Coding Stats

<div align="center">

  [![wakatime](https://wakatime.com/badge/user/ae96241c-4b65-4219-9505-2a45dbfbd656.svg)](https://wakatime.com/@ae96241c-4b65-4219-9505-2a45dbfbd656)

</div>

<div align="center">

  [![wakatime](https://wakatime.com/badge/user/ae96241c-4b65-4219-9505-2a45dbfbd656/project/d20f8bc6-09bd-44ee-9c1c-b880820b8d33.svg)](https://wakatime.com/badge/user/ae96241c-4b65-4219-9505-2a45dbfbd656/project/d20f8bc6-09bd-44ee-9c1c-b880820b8d33)

</div>

<div align="center">

  <!--START_SECTION:waka-->
  <!--END_SECTION:waka-->

</div>

<div align="center">

  <img src="https://github-readme-stats.vercel.app/api/wakatime?username=Oriolowo_Mustapha&theme=radical&hide_border=true&layout=compact" alt="WakaTime Stats" />

</div>

---

## 🏆 GitHub Trophies

<div align="center">

  ![](https://github-profile-trophy.vercel.app/?username=Oriolowo-Mustapha&theme=radical&no-frame=true&no-bg=false&margin-w=4&row=1)

</div>

---

## 📈 Activity Graph

<div align="center">

  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Oriolowo-Mustapha&theme=react-dark&hide_border=true&area=true" alt="Activity Graph" />

</div>

---

## 💡 Random Dev Quote

<div align="center">

  ![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

</div>

---

## 🤝 Let's Connect!

<div align="center">

  I'm always open to collaborating on projects and innovative ideas. Feel free to reach out!

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's_Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/oriolowo-mustapha)
  [![Twitter](https://img.shields.io/badge/X-Follow_Me-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Apha_Base)
  [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://oriolowomustapha.me)

</div>

---

<div align="center">

  ![Profile Views](https://komarev.com/ghpvc/?username=Oriolowo-Mustapha&color=blueviolet&style=for-the-badge)

  **Thanks for visiting! 😊**

  <img src="https://raw.githubusercontent.com/Trilokia/Trilokia/379277808c61ef204768a61bbc5d25bc7798ccf1/bottom_header.svg" />

</div>
