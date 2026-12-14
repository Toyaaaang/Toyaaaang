<h1 align="center">Hi, I'm John Estoya</h1>

<p align="center">
  <b>Full-Stack Developer</b> · Next.js · TypeScript · PostgreSQL<br/>
  I build web apps that model real operations — inventory, users, workflows — and keep them correct under load.
</p>

<p align="center">
  <a href="mailto:workestoya8@gmail.com"><img src="https://img.shields.io/badge/Email-workestoya8%40gmail.com-D14836?style=flat-square" alt="Email"/></a>
  <!-- TODO: replace with your real LinkedIn / portfolio URLs, or delete the line -->
  <a href="https://www.linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square" alt="LinkedIn"/></a>
  <a href="https://YOUR-PORTFOLIO.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Visit-111111?style=flat-square" alt="Portfolio"/></a>
</p>

---

```ts
const john = {
  role: "Full-Stack Developer",
  based: "Philippines",
  education: "BS Information Technology",
  shipsWith: ["Next.js", "TypeScript", "Prisma", "PostgreSQL", "Tailwind CSS"],
  alsoUses: ["Django REST Framework", "Express", "Redis", "React Native / Expo"],
  currentlyDigging: ["System Design", "WebSockets", "CI/CD", "Cloud Deployment"],
  openTo: ["Full-Stack", "Backend", "Software Engineering"],
} as const;
```

---

## Featured Build — Warehouse Operations Management System

> Progressive web app for running warehouse operations: inventory tracking, stock movements, user roles, and reporting. Built as my capstone.

<!-- TODO: add these once available. A live demo link is the single biggest upgrade to this profile. -->
**[Live Demo](https://YOUR-DEMO-URL)** · **[Source Code](https://github.com/Toyaaaang/YOUR-REPO)** · **[Case Study](https://YOUR-WRITEUP-URL)**

<!-- TODO: add 1 screenshot or GIF here. Store it in this repo, e.g. ./assets/wms-dashboard.png -->
<!-- <img src="./assets/wms-dashboard.png" alt="WMS dashboard" width="800"/> -->

### Architecture

```mermaid
flowchart LR
    U["Warehouse staff<br/>(PWA · mobile & desktop)"] -->|HTTPS| N["Next.js App Router<br/>Server Components + API routes"]
    N --> A["NextAuth<br/>sessions · role-based access"]
    N --> P["Prisma ORM"]
    P --> DB[("PostgreSQL")]
    N --> R[("Redis<br/>caching")]
```

### Engineering decisions

<!-- Keep ONLY rows that are true for your project, and rewrite them in your own words.
     An interviewer WILL ask you about each one. -->

| Decision | Why |
|---|---|
| **Stock changes run inside database transactions** | Prevents negative or mismatched inventory when two users move the same item at once. |
| **Role-based access via NextAuth session data** | Staff, supervisors, and admins see and do different things; enforced on the server, not just hidden in the UI. |
| **Progressive Web App** | Warehouse staff use phones and tablets on the floor; installable without an app store. |
| **Redis for frequently-read data** | Dashboard and report queries are read-heavy; caching keeps them fast without hammering Postgres. |
| **Prisma + typed schema** | One source of truth for the data model, with typed queries and versioned migrations. |

<!-- TODO: add 1–3 concrete numbers if you have them, e.g. modules built, user roles, test coverage. -->

---

## Tech I Work With

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,react,nextjs,tailwind,nodejs,express,django,postgres,mysql,prisma,redis,git,github,vercel,figma&perline=9" alt="Tech stack"/>
</p>

<sub>Also: Django REST Framework · JWT Auth · React Native / Expo · Chakra UI · Radix UI · Bootstrap</sub>

---

## Now

- **Building:** <!-- TODO: what you're working on right now, e.g. "real-time stock updates with WebSockets" -->
- **Learning:** System design, CI/CD with GitHub Actions, cloud deployment
- **Looking for:** Full-Stack or Backend roles where I can ship production code and learn from senior engineers

---

## GitHub Activity

<!-- The public instance is rate-limited. Self-host (see notes) and swap the domain below. -->
<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Toyaaaang&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true"/>
    <img src="https://github-readme-stats.vercel.app/api?username=Toyaaaang&show_icons=true&hide_border=true&include_all_commits=true" alt="GitHub stats" height="165"/>
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Toyaaaang&layout=compact&theme=github_dark&hide_border=true"/>
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Toyaaaang&layout=compact&hide_border=true" alt="Top languages" height="165"/>
  </picture>
</p>
