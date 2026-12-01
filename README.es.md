<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Angel%20Garc%C3%ADa&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Ingeniero%20de%20Sistemas%20%C2%B7%20Android%20%C2%B7%20Full-Stack%20%C2%B7%20Pontificia%20Universidad%20Javeriana&descSize=17&descAlignY=60" alt="Angel García — Ingeniero de Sistemas" width="100%"/>

<a href="https://github.com/DeluxeMovie">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=3DDC84&center=true&vCenter=true&width=700&lines=Android+nativo+con+Kotlin+%26+Jetpack+Compose;Apps+full-stack+con+Spring+Boot+%2B+Angular;2FA+%28OTP%29+%C2%B7+JWT+%C2%B7+Docker+%C2%B7+CI%2FCD;M%C3%A1s+de+1.200+pruebas+automatizadas+en+un+proyecto+real" alt="Animación de texto" />
</a>

<br/>

[![English](https://img.shields.io/badge/🇬🇧_English-view_version-2c5364?style=for-the-badge)](README.md)
[![Español](https://img.shields.io/badge/🇨🇴_Español-actual-f5a623?style=for-the-badge)](README.es.md)

![Visitas](https://komarev.com/ghpvc/?username=DeluxeMovie&label=Visitas&color=2c5364&style=flat-square)
![Seguidores](https://img.shields.io/github/followers/DeluxeMovie?style=flat-square&color=3DDC84)
![Repos](https://img.shields.io/badge/Repos_p%C3%BAblicos-16-3DDC84?style=flat-square)
![Ubicación](https://img.shields.io/badge/Bogot%C3%A1-Colombia-FCD116?style=flat-square)

</div>

---

## 👋 Sobre mí

Soy **Angel Daniel García Santana**, **Ingeniero de Sistemas de la Pontificia Universidad Javeriana** (Bogotá, Colombia 🇨🇴). Construyo **apps Android nativas** y **plataformas web full-stack**, y me importa lo que hace confiable al software: **seguridad, pruebas automatizadas y despliegues reproducibles**.

- 📱 Android con **Kotlin, Jetpack Compose, MVVM, Ktor**
- 🌐 Backend con **Java 21 + Spring Boot**, frontend con **Angular** y **React**
- 🔐 Autenticación bien hecha: **login en dos pasos con OTP, JWT, BCrypt, autorización por roles**
- 🐳 Imágenes **Docker** multi-etapa, **CI con GitHub Actions**, despliegue en la nube (Render + Vercel)
- ⚙️ Bases sólidas de sistemas: **concurrencia, POSIX, IPC, OpenMP** en C
- 🤝 Acostumbrado a trabajar en equipo de 4 con ramas, pull requests y revisión de código

> 💼 **Abierto a oportunidades** — prácticas, roles junior y tiempo completo en desarrollo móvil o full-stack.

---

## ⭐ Proyecto estrella: PetHaven

> Plataforma digital completa para una clínica veterinaria de hospitalización de perros y gatos: reemplaza el papel y Excel con **tres portales por rol**, una **API REST** y una **app Android complementaria**. Desarrollado en equipo de 4.

<div align="center">
  <a href="https://pethaven-zeta.vercel.app">
    <img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/landing.png" alt="Landing de PetHaven" width="88%"/>
  </a>
  <br/><br/>
  <a href="https://pethaven-zeta.vercel.app"><img src="https://img.shields.io/badge/▶_Demo_en_vivo-pethaven--zeta.vercel.app-000000?style=for-the-badge&logo=vercel"/></a>
  <a href="https://github.com/JoythDev/pethaven"><img src="https://img.shields.io/badge/Repo_web-JoythDev%2Fpethaven-181717?style=for-the-badge&logo=github"/></a>
  <a href="https://github.com/DeluxeMovie/PetHavenApp"><img src="https://img.shields.io/badge/App_Android-PetHavenApp-3DDC84?style=for-the-badge&logo=android&logoColor=white"/></a>
  <a href="https://youtu.be/_tdoiYyxiOo"><img src="https://img.shields.io/badge/Video-recorrido_de_5_min-FF0000?style=for-the-badge&logo=youtube"/></a>
</div>

<br/>

### 🔎 De un vistazo

| | |
|---|---|
| 🧑‍🤝‍🧑 **Roles** | Dueño · Veterinario · Administrador — cada uno con su portal y permisos |
| 🔐 **Seguridad** | Login en dos pasos (**contraseña + OTP de 6 dígitos por correo**, vence en 5 min, 5 intentos, 3 reenvíos), **JWT**, **BCrypt**, `@PreAuthorize` por rol *y* por recurso propio, protección SSRF |
| 🧪 **Pruebas** | **1.217 pruebas de backend** (1.113 unitarias + 104 de integración), **JaCoCo ≥ 80%** exigido en servicios y controladores, **E2E con Selenium** sobre la SPA |
| 🚦 **CI** | **GitHub Actions** en cada PR/push: `mvn verify` del backend, build del frontend, build de la imagen Docker, con cancelación de ejecuciones concurrentes |
| 🐳 **Docker** | Build multi-etapa (Maven → JRE 21), **usuario sin privilegios**, perfil de producción por defecto (sin consola H2, log SQL ni Swagger) |
| ☁️ **Despliegue** | Frontend en **Vercel**, backend en **Render**, correo transaccional con **Brevo** |
| 📊 **Funciones** | Citas con recordatorios por correo (`@Scheduled`), tratamientos con descuento de stock, curva de peso, **historia clínica en PDF**, **importación de inventario desde Excel (Apache POI)**, dashboard de KPIs, modo claro/oscuro |

### 🏗️ Arquitectura

```mermaid
flowchart LR
    subgraph Clientes
      W["🌐 SPA Angular 19<br/>PrimeNG · RxJS · Tailwind"]
      A["📱 App Android<br/>Kotlin · Compose · Ktor"]
    end
    W -- "HTTPS + JWT" --> API
    A -- "HTTPS + JWT" --> API
    subgraph Backend["🐳 Contenedor Docker"]
      API["☕ Spring Boot 4 · Java 21<br/>API REST · Spring Security"]
    end
    API --> DB[("🗄️ Base de datos")]
    API -- "OTP y recordatorios" --> M["✉️ Correo Brevo"]
    GH["⚙️ CI GitHub Actions<br/>pruebas · build · docker build"] -. valida .-> API
```

### 🔐 Cómo funciona el login en dos pasos

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuario
    participant App as Angular / Android
    participant API as API Spring Boot
    participant Mail as Brevo (correo)
    U->>App: correo + contraseña
    App->>API: POST /api/auth/login
    API->>API: verifica hash BCrypt, crea desafío OTP
    API->>Mail: envía código de 6 dígitos (vence en 5 min)
    Mail-->>U: código en la bandeja
    U->>App: ingresa el código
    App->>API: POST /api/auth/verify-otp
    API-->>App: JWT (2 h) + perfil con rol
    App->>API: Authorization Bearer token en cada petición
```

### 📸 Recorrido del producto

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/login-otp.png" alt="Login OTP"/><br/><sub><b>Login en dos pasos</b> — contraseña + código por correo</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/dashboard-admin.png" alt="Dashboard admin"/><br/><sub><b>Dashboard de KPIs</b> — ventas, ganancia, más vendidos</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/agenda-veterinario.png" alt="Agenda"/><br/><sub><b>Agenda del veterinario</b> — vistas de día, semana y mes</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/JoythDev/pethaven/desarrollo/docs/screenshots/dashboard-admin-dark.png" alt="Modo oscuro"/><br/><sub><b>Modo oscuro</b> — en los tres portales</sub></td>
  </tr>
</table>

<details>
<summary><b>🧰 Stack completo de PetHaven (clic para expandir)</b></summary>

<br/>

| Capa | Tecnologías |
|---|---|
| **Backend** | Java 21 · Spring Boot 4.1 · Spring Data JPA · Spring Security 7 · jjwt · Apache POI · Lombok · OpenAPI/Swagger · Maven |
| **Frontend** | Angular 19 (standalone, lazy loading) · PrimeNG 19 · Tailwind CSS 4 · RxJS 7.8 + signals · Chart.js · jsPDF · TypeScript 5.7 |
| **Móvil** | Kotlin 2.2 · Jetpack Compose + Material 3 · Ktor Client · kotlinx.serialization · Coil · ViewModel + StateFlow |
| **Calidad** | JUnit 5 · Mockito · AssertJ · MockMvc · JaCoCo · Selenium 4 |
| **DevOps** | Docker (multi-etapa) · GitHub Actions · Render · Vercel · Brevo |

</details>

<details>
<summary><b>📱 PetHavenApp — la app Android complementaria (clic para expandir)</b></summary>

<br/>

El dueño sigue a su mascota hospitalizada desde el teléfono: inicio de sesión, tarjetas de mascotas (foto, especie, raza, estado) y una ficha con edad, peso, diagnóstico e historial completo de tratamientos.

- **Arquitectura en capas:** `data` (Ktor + DTOs + repositorios) → `viewmodels` (StateFlow) → `ui` (Compose) → `navigation`
- **UI responsive** para teléfono, horizontal y tableta
- **Autenticación con token Bearer** en las llamadas a la API *y* en las imágenes (Coil)
- Verificación de rol: solo las cuentas `OWNER` pueden entrar
- Backend intercambiable (local / Render) y modo de backend simulado para trabajar la UI

[**→ Ver el repositorio**](https://github.com/DeluxeMovie/PetHavenApp)

</details>

---

## 💼 Experiencia

| | |
|---|---|
| **Desarrollador de software — PetHaven** <br/><sub>Proyecto en equipo · 2026</sub> | Co-construí una plataforma veterinaria full-stack en un equipo de 4 (API Spring Boot, SPA Angular, app Android). Trabajo con ramas por funcionalidad, pull requests, CI en cada PR, pruebas automatizadas y despliegue con Docker. Entregué el **cliente Android** de punta a punta (UI en Compose, red con Ktor, autenticación por token, layouts responsive). |
| **Desarrollador Android — Computación Móvil** <br/><sub>Pontificia Universidad Javeriana</sub> | Apps Android nativas en Kotlin con MVVM y Jetpack Compose, incluyendo **FairMeet**, una app de coincidencia de ubicaciones con APIs de Google Maps. |
| **Programación de sistemas — Sistemas Operativos** <br/><sub>Pontificia Universidad Javeriana</sub> | Concurrencia e IPC en C: productor-consumidor con semáforos POSIX con nombre, hilos/mutex y condiciones de carrera, cliente-servidor con FIFOs, `fork`/`pipe` y comparación de rendimiento con OpenMP. |
| **Desarrollador web — Sitio científico interactivo** <br/><sub>Personal / académico</sub> | [Alvéolos bajo presión](https://github.com/DeluxeMovie/EPOC_QF): simulador interactivo de la biomecánica alveolar en la EPOC por vapeo (React 19, Vite, Tailwind 4, Recharts). |

🎓 **Educación:** Ingeniería de Sistemas — **Pontificia Universidad Javeriana**, Bogotá, Colombia.

---

## 🛠️ Stack tecnológico

<div align="center">

**Lenguajes**<br/>
<img src="https://skillicons.dev/icons?i=kotlin,java,c,cpp,python,js,ts,r&perline=8" alt="Lenguajes"/>

**Móvil · Web · Backend**<br/>
<img src="https://skillicons.dev/icons?i=androidstudio,spring,angular,react,html,css,bootstrap,tailwind,vite&perline=10" alt="Frameworks"/>

**DevOps · Herramientas**<br/>
<img src="https://skillicons.dev/icons?i=docker,githubactions,maven,gradle,git,github,vercel,firebase,vscode&perline=9" alt="Herramientas"/>

</div>

---

## 📊 Métricas de GitHub

<div align="center">

<img height="170" src="https://github-readme-stats-fast.vercel.app/api?username=DeluxeMovie&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Estadísticas de GitHub"/>
<img height="170" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=DeluxeMovie&layout=compact&theme=tokyonight&hide_border=true" alt="Lenguajes principales"/>

<img src="https://streak-stats.demolab.com/?user=DeluxeMovie&theme=tokyonight&hide_border=true" alt="Racha de GitHub"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DeluxeMovie&theme=tokyonight" alt="Detalles del perfil" width="49%"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=DeluxeMovie&theme=tokyonight" alt="Repos por lenguaje" width="49%"/>

<img src="https://ghchart.rshah.org/3DDC84/DeluxeMovie" alt="Gráfica de contribuciones" width="95%"/>

</div>

---

## 📂 Más proyectos

<details>
<summary><b>⚙️ Sistemas Operativos en C</b></summary>

- [Posix_Sem-foros](https://github.com/DeluxeMovie/Posix_Sem-foros) — productor-consumidor con semáforos POSIX con nombre
- [PosixConcurrencia](https://github.com/DeluxeMovie/PosixConcurrencia) — hilos, mutex y condiciones de carrera
- [Garcia_cliente_servidor](https://github.com/DeluxeMovie/Garcia_cliente_servidor) — cliente-servidor con FIFOs
- [LaboratorioSO](https://github.com/DeluxeMovie/LaboratorioSO) — `fork` y `pipe`
- [LaboratorioOpenMP](https://github.com/DeluxeMovie/LaboratorioOpenMP) — directivas de OpenMP
- [LaboratorioFicheros](https://github.com/DeluxeMovie/LaboratorioFicheros) · [c-challenges](https://github.com/DeluxeMovie/c-challenges)

</details>

<details>
<summary><b>📱 Móvil y 🌐 Web (cursos)</b></summary>

- [Computaci-n-Movil](https://github.com/DeluxeMovie/Computaci-n-Movil) — talleres Android en Kotlin (incl. FairMeet)
- [Desarrollo-Web](https://github.com/DeluxeMovie/Desarrollo-Web) — HTML, CSS Grid/Bootstrap, DOM, RxJS

</details>

<details>
<summary><b>📊 Datos e IA</b></summary>

- [Estadística descriptiva en R](https://github.com/DeluxeMovie/Estad-stica-Descriptiva-R-)
- [Introducción a la IA](https://github.com/DeluxeMovie/Introduccion_IA)

</details>

---

## 🎸 Más allá del código

Toco guitarra y me encanta experimentar con pedales de efectos; para desconectarme, videojuegos. Siempre con ganas de aprender nuevas arquitecturas y lenguajes y de subir la calidad de mi código.

---

## 📫 Conectemos

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-DeluxeMovie-181717?style=for-the-badge&logo=github)](https://github.com/DeluxeMovie)
<!-- Agrega los tuyos: -->
<!-- [![LinkedIn](https://img.shields.io/badge/LinkedIn-tu--usuario-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/TU-USUARIO) -->
<!-- [![Correo](https://img.shields.io/badge/Correo-tu%40correo.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tu@correo.com) -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt=""/>

</div>
