<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Angel%20Garc%C3%ADa&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Systems%20Engineer%20%C2%B7%20Android%20%C2%B7%20Full-Stack%20%C2%B7%20Pontificia%20Universidad%20Javeriana&descSize=17&descAlignY=60" alt="Angel García — Systems Engineer" width="100%"/>

<a href="https://github.com/DeluxeMovie">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=3DDC84&center=true&vCenter=true&width=700&lines=Native+Android+with+Kotlin+%26+Jetpack+Compose;Spring+Boot+%2B+Angular+full-stack+apps;2FA+%28OTP%29+%C2%B7+JWT+%C2%B7+Docker+%C2%B7+CI%2FCD;1%2C200%2B+automated+tests+in+a+production-style+project" alt="Typing animation" />
</a>

<br/>

[![English](https://img.shields.io/badge/🇬🇧_English-current-2c5364?style=for-the-badge)](README.md)
[![Español](https://img.shields.io/badge/🇨🇴_Español-ver_versión-f5a623?style=for-the-badge)](README.es.md)

![Profile views](https://komarev.com/ghpvc/?username=DeluxeMovie&label=Profile+views&color=2c5364&style=flat-square)
![Followers](https://img.shields.io/github/followers/DeluxeMovie?style=flat-square&color=3DDC84)
![Repos](https://img.shields.io/badge/Public_repos-16-3DDC84?style=flat-square)
![Location](https://img.shields.io/badge/Bogot%C3%A1-Colombia-FCD116?style=flat-square)

</div>

---

## 👋 About me

I'm **Angel Daniel García Santana**, a **Systems Engineer from Pontificia Universidad Javeriana** (Bogotá, Colombia 🇨🇴). I build **native Android apps** and **full-stack web platforms**, and I care about the parts that make software trustworthy: **security, automated testing and reproducible deployments**.

- 📱 Android with **Kotlin, Jetpack Compose, MVVM, Ktor**
- 🌐 Backend with **Java 21 + Spring Boot**, frontend with **Angular** and **React**
- 🔐 Authentication done right: **OTP two-factor login, JWT, BCrypt, role-based authorization**
- 🐳 **Docker** multi-stage images, **GitHub Actions CI**, cloud deployment (Render + Vercel)
- ⚙️ Solid systems foundations: **concurrency, POSIX, IPC, OpenMP** in C
- 🤝 Used to working in a team of 4 with branches, pull requests and code review

> 💼 **Open to opportunities** — internships, junior and full-time roles in mobile or full-stack development.

---

## ⭐ Flagship project: PetHaven

> A complete digital platform for a veterinary clinic that hospitalizes dogs and cats — replacing paper and Excel with **three role-based portals**, a **REST API** and a **companion Android app**. Built with a team of 4.

<div align="center">
  <a href="https://pethaven-zeta.vercel.app">
    <img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/landing.png" alt="PetHaven landing page" width="88%"/>
  </a>
  <br/><br/>
  <a href="https://pethaven-zeta.vercel.app"><img src="https://img.shields.io/badge/▶_Live_demo-pethaven--zeta.vercel.app-000000?style=for-the-badge&logo=vercel"/></a>
  <a href="https://github.com/JoythDev/pethaven"><img src="https://img.shields.io/badge/Web_repo-JoythDev%2Fpethaven-181717?style=for-the-badge&logo=github"/></a>
  <a href="https://github.com/DeluxeMovie/PetHavenApp"><img src="https://img.shields.io/badge/Android_app-PetHavenApp-3DDC84?style=for-the-badge&logo=android&logoColor=white"/></a>
  <a href="https://youtu.be/_tdoiYyxiOo"><img src="https://img.shields.io/badge/Video-5_min_walkthrough-FF0000?style=for-the-badge&logo=youtube"/></a>
</div>

<br/>

### 🔎 At a glance

| | |
|---|---|
| 🧑‍🤝‍🧑 **Roles** | Owner · Veterinarian · Administrator — each with its own portal and permissions |
| 🔐 **Security** | Two-step login (**password + 6-digit OTP by email**, 5-min expiry, 5 attempts, 3 resends), **JWT**, **BCrypt**, `@PreAuthorize` per role *and* per owned resource, SSRF protection |
| 🧪 **Testing** | **1,217 backend tests** (1,113 unit + 104 integration), **JaCoCo ≥ 80%** enforced on services and controllers, **Selenium E2E** on the SPA |
| 🚦 **CI** | **GitHub Actions** on every PR/push: backend `mvn verify`, frontend build, Docker image build, with concurrency cancel |
| 🐳 **Docker** | Multi-stage build (Maven → JRE 21), **non-root user**, production profile by default (no H2 console / SQL log / Swagger) |
| ☁️ **Deployment** | Frontend on **Vercel**, backend on **Render**, transactional email through **Brevo** |
| 📊 **Features** | Appointments with email reminders (`@Scheduled`), treatments with stock deduction, weight history charts, **PDF medical records**, **Excel inventory import (Apache POI)**, admin KPI dashboard, light/dark mode |

### 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Clients
      W["🌐 Angular 19 SPA<br/>PrimeNG · RxJS · Tailwind"]
      A["📱 Android app<br/>Kotlin · Compose · Ktor"]
    end
    W -- "HTTPS + JWT" --> API
    A -- "HTTPS + JWT" --> API
    subgraph Backend["🐳 Docker container"]
      API["☕ Spring Boot 4 · Java 21<br/>REST API · Spring Security"]
    end
    API --> DB[("🗄️ Database")]
    API -- "OTP & reminders" --> M["✉️ Brevo email"]
    GH["⚙️ GitHub Actions CI<br/>tests · build · docker build"] -. validates .-> API
```

### 🔐 How the two-step login works

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant App as Angular / Android
    participant API as Spring Boot API
    participant Mail as Brevo (email)
    U->>App: email + password
    App->>API: POST /api/auth/login
    API->>API: verify BCrypt hash, create OTP challenge
    API->>Mail: send 6-digit code (expires in 5 min)
    Mail-->>U: code in inbox
    U->>App: enter code
    App->>API: POST /api/auth/verify-otp
    API-->>App: JWT (2h) + profile with role
    App->>API: Authorization Bearer token on every request
```

### 📸 Product tour

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/login-otp.png" alt="OTP login"/><br/><sub><b>Two-step login</b> — password + emailed code</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/dashboard-admin.png" alt="Admin dashboard"/><br/><sub><b>Admin KPI dashboard</b> — sales, profit, top drugs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/agenda-veterinario.png" alt="Vet agenda"/><br/><sub><b>Veterinarian agenda</b> — day, week and month views</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/dashboard-admin-dark.png" alt="Dark mode"/><br/><sub><b>Dark mode</b> — across all three portals</sub></td>
  </tr>
</table>

<details>
<summary><b>🧰 Full PetHaven tech stack (click to expand)</b></summary>

<br/>

| Layer | Technologies |
|---|---|
| **Backend** | Java 21 · Spring Boot 4.1 · Spring Data JPA · Spring Security 7 · jjwt · Apache POI · Lombok · OpenAPI/Swagger · Maven |
| **Frontend** | Angular 19 (standalone, lazy loading) · PrimeNG 19 · Tailwind CSS 4 · RxJS 7.8 + signals · Chart.js · jsPDF · TypeScript 5.7 |
| **Mobile** | Kotlin 2.2 · Jetpack Compose + Material 3 · Ktor Client · kotlinx.serialization · Coil · ViewModel + StateFlow |
| **Quality** | JUnit 5 · Mockito · AssertJ · MockMvc · JaCoCo · Selenium 4 |
| **DevOps** | Docker (multi-stage) · GitHub Actions · Render · Vercel · Brevo |

</details>

<details>
<summary><b>📱 PetHavenApp — the Android companion (click to expand)</b></summary>

<br/>

Owners follow their hospitalized pet from the phone: login, pet cards (photo, species, breed, status) and a detail screen with age, weight, diagnosis and full treatment history.

- **Clean layered architecture:** `data` (Ktor + DTOs + repositories) → `viewmodels` (StateFlow) → `ui` (Compose screens/components) → `navigation`
- **Responsive UI** for phone, landscape and tablet
- **Bearer-token auth** injected into API calls *and* image requests (Coil)
- Role check: only `OWNER` accounts can sign in
- Switchable backend (local / Render) and a fake backend mode for UI work

[**→ See the repository**](https://github.com/DeluxeMovie/PetHavenApp)

</details>

---

## 💼 Experience

| | |
|---|---|
| **Software developer — PetHaven** <br/><sub>Team project · 2026</sub> | Co-built a full-stack veterinary platform with a team of 4 (Spring Boot API, Angular SPA, Android app). Worked with feature branches, pull requests, CI on every PR, automated testing and Docker-based deployment. Delivered the **Android client** end to end (Compose UI, Ktor networking, token auth, responsive layouts). |
| **Android developer — Mobile Computing** <br/><sub>Pontificia Universidad Javeriana</sub> | Native Android apps in Kotlin using MVVM and Jetpack Compose, including **FairMeet**, a location-matching app with Google Maps APIs. |
| **Systems programming — Operating Systems** <br/><sub>Pontificia Universidad Javeriana</sub> | Concurrency and IPC in C: producer-consumer with named POSIX semaphores, threads/mutexes and race conditions, client-server over FIFOs, `fork`/`pipe`, OpenMP performance comparison. |
| **Web developer — Interactive science site** <br/><sub>Personal / academic</sub> | [Alvéolos bajo presión](https://github.com/DeluxeMovie/EPOC_QF): interactive simulator of alveolar biomechanics in vaping-related COPD (React 19, Vite, Tailwind 4, Recharts). |

🎓 **Education:** Systems Engineering — **Pontificia Universidad Javeriana**, Bogotá, Colombia.

---

## 🛠️ Tech stack

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=kotlin,java,c,cpp,python,js,ts,r&perline=8" alt="Languages"/>

**Mobile · Web · Backend**<br/>
<img src="https://skillicons.dev/icons?i=androidstudio,spring,angular,react,html,css,bootstrap,tailwind,vite&perline=10" alt="Frameworks"/>

**DevOps · Tools**<br/>
<img src="https://skillicons.dev/icons?i=docker,githubactions,maven,gradle,git,github,vercel,firebase,vscode&perline=9" alt="Tools"/>

</div>

---

## 📊 GitHub metrics

<div align="center">

<img height="170" src="https://github-readme-stats-fast.vercel.app/api?username=DeluxeMovie&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=DeluxeMovie&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>

<img src="https://streak-stats.demolab.com/?user=DeluxeMovie&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DeluxeMovie&theme=tokyonight" alt="Profile details" width="49%"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=DeluxeMovie&theme=tokyonight" alt="Repos per language" width="49%"/>

<img src="https://ghchart.rshah.org/3DDC84/DeluxeMovie" alt="Contribution chart" width="95%"/>

</div>

---

## 📂 More projects

<details>
<summary><b>⚙️ Operating Systems in C</b></summary>

- [Posix_Sem-foros](https://github.com/DeluxeMovie/Posix_Sem-foros) — producer-consumer with named POSIX semaphores
- [PosixConcurrencia](https://github.com/DeluxeMovie/PosixConcurrencia) — threads, mutexes and race conditions
- [Garcia_cliente_servidor](https://github.com/DeluxeMovie/Garcia_cliente_servidor) — client-server over FIFOs
- [LaboratorioSO](https://github.com/DeluxeMovie/LaboratorioSO) — `fork` and `pipe`
- [LaboratorioOpenMP](https://github.com/DeluxeMovie/LaboratorioOpenMP) — OpenMP directives
- [LaboratorioFicheros](https://github.com/DeluxeMovie/LaboratorioFicheros) · [c-challenges](https://github.com/DeluxeMovie/c-challenges)

</details>

<details>
<summary><b>📱 Mobile & 🌐 Web coursework</b></summary>

- [Computaci-n-Movil](https://github.com/DeluxeMovie/Computaci-n-Movil) — Kotlin Android assignments (incl. FairMeet)
- [Desarrollo-Web](https://github.com/DeluxeMovie/Desarrollo-Web) — HTML, CSS Grid/Bootstrap, DOM, RxJS

</details>

<details>
<summary><b>📊 Data & AI</b></summary>

- [Estadística descriptiva en R](https://github.com/DeluxeMovie/Estad-stica-Descriptiva-R-)
- [Introducción a la IA](https://github.com/DeluxeMovie/Introduccion_IA)

</details>

---

## 🎸 Beyond code

I play guitar and love tinkering with effects pedals, and I unwind with video games. I'm always eager to learn new architectures and languages and to raise the quality of my code.

---

## 📫 Let's connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-DeluxeMovie-181717?style=for-the-badge&logo=github)](https://github.com/DeluxeMovie)
<!-- Add your own: -->
<!-- [![LinkedIn](https://img.shields.io/badge/LinkedIn-your--name-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/YOUR-HANDLE) -->
<!-- [![Email](https://img.shields.io/badge/Email-you%40example.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:you@example.com) -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt=""/>

</div>
