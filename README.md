<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                    tareq@github  ::  README                     -->
<!-- ═══════════════════════════════════════════════════════════════ -->

```console
tareq@github:~$ ./boot.sh

  [ OK ] Loading profile ......... mdtareqhasan
  [ OK ] Mounting stack .......... Java · Spring Boot · Docker
  [ OK ] Starting services ....... postgres · nginx · grafana
  [ OK ] Health check ........... ● all systems operational
```

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=1400&color=7aa2f7&background=1a1b26&center=false&vCenter=true&repeat=true&width=560&height=36&lines=%E2%9D%AF+whoami;Backend+Developer+%C2%B7+Java+%26+Spring+Boot;Build+%C2%B7+Deploy+%C2%B7+Monitor;Docker+%C2%B7+Nginx+%C2%B7+VPS+%C2%B7+HTTPS;DSA+%26+System+Design+%E2%80%94+learning+daily" alt="❯ whoami">

# Md. Tareq Hasan

**Backend Developer · Java & Spring Boot**

I build REST APIs, then deploy and monitor them on a Linux VPS — with Docker, Nginx and HTTPS.

🟢 **Open to Work** &nbsp;·&nbsp; 🎓 Comilla University — CSE &nbsp;·&nbsp; 📍 Bangladesh

[GitHub](https://github.com/mdtareqhasan) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/md-tareq-hasan-801801343/) &nbsp;·&nbsp; [Email](mailto:hasantareqoishi@gmail.com)

```console
tareq@github:~$ tareq --stats

┌────────────────────────────────┐
│  projects ............ 4       │
│  vps deployments ..... 2       │
│  cgpa ................ 3.54    │
│  location ............ BD      │
│  status .............. open    │
└────────────────────────────────┘
```

```console
tareq@github:~$ ls -1 ./sections
```

<p>
<a href="#about">about</a> ·
<a href="#skills">skills</a> ·
<a href="#projects">projects</a> ·
<a href="#education">education</a> ·
<a href="#stats">github</a> ·
<a href="#achievements">achievements</a> ·
<a href="#contact">contact</a>
</p>

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                            ABOUT                                -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="about"></a>
```console
tareq@github:~$ cat about.md
```

I'm a CSE student at Comilla University focused on backend engineering. I build secure REST APIs with **Java and Spring Boot**, work with **PostgreSQL** and **MySQL**, and have deployed real applications end-to-end using **Docker, Docker Compose, a Linux VPS, Nginx and HTTPS**. I also build **Flutter** and **React** clients, and I'm actively practising **DSA** and learning **System Design**.

```console
❯ ./workflow

  [ build ]  ── REST APIs · authentication · database design
  [ ship  ]  ── containers · reverse proxy · HTTPS · monitoring
  [ learn ]  ── DSA · System Design  →  things that last
```

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                            SKILLS                               -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="skills"></a>
```console
tareq@github:~$ cat skills.yml
```

```yaml
backend:   [ Java, Spring Boot, Spring Security, Spring Data JPA,
             Hibernate, REST API, JWT, OAuth2 ]
database:  [ PostgreSQL, MySQL, Firebase, Flyway ]
devops:    [ Docker, Docker Compose, Linux, Nginx, VPS,
             HTTPS, Prometheus, Grafana ]
frontend:  [ React, TypeScript, Tailwind CSS, Flutter, Dart ]
fundamentals: [ DSA, OOP, System Design ]
```

<p align="center">
<img src="https://skillicons.dev/icons?i=java,spring,postgres,docker,nginx,linux,react,flutter,grafana&perline=9&theme=dark" alt="Core technologies">
</p>

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                          PROJECTS                               -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="projects"></a>
```console
tareq@github:~$ tree ./projects --depth 1

projects/
├── cou-bus-tracker/          ● production
├── fuel-supply-intelligence/ ● vps demo
├── medicare-hms/             ● full-stack
└── smart-contact-manager/    ● web app
```

---

```console
❯ cd ./projects/cou-bus-tracker && cat README.md
```

### 🚌 CoU Bus Tracker (CoU Jatra)
`● Deployed in production` &nbsp; Java 21

A transport platform for Comilla University students, teachers and staff, with live bus tracking.

```console
stack:  Spring Boot · Spring Security · JWT · PostgreSQL · Flyway
        Flutter · React · Docker Compose · Nginx
```

- REST API secured with Spring Security, JWT and role-based access (student, teacher, admin, super admin)
- Phone OTP and Google sign-in integrations
- Flutter mobile app (Bengali-first) and a React admin dashboard
- PostgreSQL with versioned Flyway migrations
- Docker Compose setups for dev and prod; Linux VPS with Nginx, custom subdomains and HTTPS

<p align="center">
<img src="https://raw.githubusercontent.com/mdtareqhasan/cou-bus-tracker-api/main/kubi_jatra_images_api/home_page.jpeg" width="32%" alt="Home">
<img src="https://raw.githubusercontent.com/mdtareqhasan/cou-bus-tracker-api/main/kubi_jatra_images_api/bus_schedule_page.jpeg" width="32%" alt="Bus schedule">
<img src="https://raw.githubusercontent.com/mdtareqhasan/cou-bus-tracker-api/main/kubi_jatra_images_api/bus_location_view.jpeg" width="32%" alt="Live bus location">
</p>

**[Repository ↗](https://github.com/mdtareqhasan/cou-bus-tracker-api)**

---

```console
❯ cd ./projects/fuel-supply-intelligence && cat README.md
```

### ⛽ Fuel Supply Intelligence
`● Reviewer demo on VPS (access-gated)` &nbsp; Java 25

An operator platform that turns simulator snapshots into risk analysis, forecasts and shipment proposals that a human must approve.

```console
stack:  Spring Boot 3.5 · React · TypeScript · PostgreSQL 16
        Flyway · Prometheus · Grafana · Docker Compose · Nginx
```

- Explainable risk analysis, forecasting and rule-based anomaly detection
- Operator-approved decisions through a persisted, idempotent command flow
- Circuit breaker, bounded retries and an SSE refresh path with REST polling fallback
- Prometheus and Grafana monitoring with 8 alert rules as code
- 150+ backend tests and 31 frontend tests; 6-service Docker Compose stack behind Nginx and HTTPS

<p align="center">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Fuel-Management-System/main/images/system-architecture.svg" width="49%" alt="System architecture">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Fuel-Management-System/main/images/station-inventory-console.png" width="49%" alt="Station inventory console">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Fuel-Management-System/main/images/risk-anomaly-summary.png" width="49%" alt="Risk and anomaly summary">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Fuel-Management-System/main/images/grafana-overview-metrics.png" width="49%" alt="Grafana metrics overview">
</p>

**[Repository ↗](https://github.com/mdtareqhasan/Fuel-Management-System)**

---

```console
❯ cd ./projects/medicare-hms && cat README.md
```

### 🏥 Medicare HMS
`● 2025 · Full-stack` &nbsp; Java 17

A hospital management system covering patients, doctors, pharmacy, laboratory and billing, with an AI assistant.

```console
stack:  Spring Boot 3.2 · React 18 · TypeScript · MySQL
        Tailwind CSS · Groq AI · JWT
```

- Patient records, doctor scheduling with conflict detection
- Pharmacy inventory and laboratory test workflow
- Billing in BDT and an analytics dashboard
- JWT authentication with 6 user roles
- "CureBot" AI assistant (Groq) for medical FAQs and appointment guidance

<p align="center">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Medicare_HMS/main/screenshots/dashboard-dark.png" width="49%" alt="Dashboard">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Medicare_HMS/main/screenshots/curebot.png" width="49%" alt="CureBot AI assistant">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Medicare_HMS/main/screenshots/appointment-booking.png" width="49%" alt="Appointment booking">
<img src="https://raw.githubusercontent.com/mdtareqhasan/Medicare_HMS/main/screenshots/analytics.png" width="49%" alt="Analytics">
</p>

**[Repository ↗](https://github.com/mdtareqhasan/Medicare_HMS)**

---

```console
❯ cd ./projects/smart-contact-manager && cat README.md
```

### 📒 Smart Contact Manager
`● 2024 · Web application`

A contact management web app with social login and email features.

```console
stack:  Java · Spring Boot · MySQL · Thymeleaf
        OAuth2 · Cloudinary · AWS
```

- Email signup with a verification link
- Google and GitHub login (OAuth2)
- Contact photo upload with Cloudinary / AWS
- Send emails with attachments from the app
- Excel export, search, pagination and favorites

**[GitHub profile ↗](https://github.com/mdtareqhasan)**

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                          EDUCATION                              -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="education"></a>
```console
tareq@github:~$ cat education.log
```

```console
[ 2023 – 2027 ]  B.Sc. in Computer Science & Engineering
                 Comilla University
                 status: running        cgpa: 3.54 / 4.00
```

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                          GITHUB STATS                           -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="stats"></a>
```console
tareq@github:~$ gh stats --user mdtareqhasan
```

<p align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=mdtareqhasan&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub streak">
</p>

<p align="center">
<img src="https://ghchart.rshah.org/7aa2f7/mdtareqhasan" alt="GitHub contribution graph" width="100%">
</p>

<p align="center">
<img src="https://img.shields.io/github/followers/mdtareqhasan?style=flat-square&logo=github&labelColor=1a1b26&color=7aa2f7" alt="Followers">
<img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fmdtareqhasan&query=%24.public_repos&label=public%20repos&style=flat-square&labelColor=1a1b26&color=bb9af7" alt="Public repositories">
</p>

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                        ACHIEVEMENTS                             -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="achievements"></a>
```console
tareq@github:~$ cat achievements.md
```

```console
✅  CoU Bus Tracker            deployed to production on a VPS
✅  Fuel Supply Intelligence   reviewer demo live on VPS with HTTPS
🥇  HackFusion 2026            participant · Leading University, Sylhet
📊  DSA & System Design        ongoing practice (notes PDF included)
```

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                           CONTACT                               -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<a name="contact"></a>
```console
tareq@github:~$ cat contact.txt
```

```console
email     hasantareqoishi@gmail.com
linkedin  /in/md-tareq-hasan-801801343
github    /mdtareqhasan
```

<p align="center">
<a href="mailto:hasantareqoishi@gmail.com"><img src="https://img.shields.io/badge/Email-hasantareqoishi%40gmail.com-bb9af7?style=flat-square&logo=gmail&logoColor=white&labelColor=1a1b26" alt="Email"></a>
<a href="https://www.linkedin.com/in/md-tareq-hasan-801801343/"><img src="https://img.shields.io/badge/LinkedIn-md--tareq--hasan-7aa2f7?style=flat-square&logo=linkedin&logoColor=white&labelColor=1a1b26" alt="LinkedIn"></a>
<a href="https://github.com/mdtareqhasan"><img src="https://img.shields.io/badge/GitHub-mdtareqhasan-9ece6a?style=flat-square&logo=github&logoColor=white&labelColor=1a1b26" alt="GitHub"></a>
</p>

&nbsp;

<!-- ═══════════════════════════════════════════════════════════════ -->
<!--                            FOOTER                               -->
<!-- ═══════════════════════════════════════════════════════════════ -->

```console
tareq@github:~$ exit
logout
Connection to github.com closed.
```

<p align="center">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=2800&pause=2000&color=bb9af7&background=1a1b26&center=true&vCenter=true&repeat=true&width=560&height=36&lines=%E2%9D%AF+echo+%22Still+learning.+Still+building.%22;%E2%9D%AF+_" alt="Still learning. Still building.">
</p>
