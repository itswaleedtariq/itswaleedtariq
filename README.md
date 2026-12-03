<h1 align="center">Hi, I'm Waleed Tariq 👋</h1>

<p align="center">
  <b>Software Engineering student at GIKI</b> · full-stack and DevOps · I build secure SaaS products and ship them to production.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/waleed-tariq-80914a292"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:waleedtariq305@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.facebook.com/share/18nxPfmaML/"><img src="https://img.shields.io/badge/Facebook-1877F2?logo=facebook&logoColor=white" alt="Facebook"></a>
  <a href="https://www.instagram.com/waleed__tariq_"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

---

## 💫 About me

- 🎓 Software Engineering student at **GIKI**, covering the full SE curriculum, from programming fundamentals to software architecture, testing, security and project management.
- 🚀 I don't stop at "it works on my laptop". My projects have a requirements spec, a threat model, automated tests, CI and a live deployment.
- 🔐 I care about security and usability, so I build to OWASP ASVS, NIST and WCAG rather than to tutorials.
- 💼 Open to internships, freelance work and collaboration.

---

## 🛠️ What I'm building

### 🛡️ Assay: Cyber Resilience Act compliance desk
**Live:** [assay-coral-sigma.vercel.app](https://assay-coral-sigma.vercel.app) · Dec 2026

A SaaS product for small makers of devices, firmware and software. It helps them meet the EU Cyber Resilience Act.
- Imports CycloneDX/SPDX SBOMs and matches every component against **OSV.dev** and the **CISA KEV** list.
- An **Article 14 incident desk** runs the 24-hour, 72-hour and final-report clocks, writes report drafts and sends reminders.
- A public vulnerability-disclosure page with an **encrypted researcher inbox**, plus VEX export and a draft technical file.
- **Security:**
  - TOTP two-factor with recovery codes
  - AES-256-GCM field encryption and Argon2id passwords
  - nonce-based CSP and HSTS preload
  - an append-only audit log enforced by a database trigger
  - HMAC-verified payment webhooks
- **Quality:**
  - 60 unit and integration tests (Vitest, real Postgres)
  - 17 end-to-end tests (Playwright), with axe-core accessibility checks
  - GitHub Actions CI and Dependabot
- **Engineering documents:**
  - SRS (ISO/IEC/IEEE 29148) and architecture (IEEE 1016)
  - STRIDE threat model and OWASP ASVS L2 control mapping
  - test plan (ISO/IEC/IEEE 29119-3) and traceability matrix
- `Next.js 16` `TypeScript` `PostgreSQL (Neon)` `Drizzle` `Vercel (Frankfurt)` `Paddle` `Gmail SMTP`

### 🧾 Mohr: filing-season desk for tax consultants in Pakistan
**Live:** [mohr-navy.vercel.app](https://mohr-navy.vercel.app) · Nov 2026

Replaces WhatsApp, Excel and paper for tax firms during the July–October filing season.
- Firm workspaces with owner, staff and viewer roles and email invites; client CNIC and phone numbers are encrypted.
- A six-stage returns pipeline with document checklists in **English and Urdu**, plus WhatsApp upload links protected by a CNIC check.
- A fees ledger, deadline desk, CSV import, audit log, and JazzCash/Easypaisa subscription payments with admin approval.
- **Plan limits that can't be gamed:**
  - an append-only usage ledger, checked inside the same database transaction that opens a return
  - HMAC fingerprints that block repeat free accounts
  - a 7-day hold that stops seat rotation
- Document storage on **Vercel Blob**, with Cloudflare R2/S3 as an alternative.
- `Next.js 16` `TypeScript` `PostgreSQL (Neon)` `Drizzle` `Vercel Blob` `AWS S3 SDK` `Nodemailer`

### 💬 Parley: the CRM that fills itself in from your chats
**Live demo:** [parley-crm.netlify.app](https://parley-crm.netlify.app) · Nov–Dec 2026

A CRM for businesses of 1–50 people, worldwide.
- Collects messages from WhatsApp (Cloud API), email and a website chat widget into one timeline per customer.
- **AI with a human in the loop:**
  - It uses the Claude API (forced tool schema) to suggest contacts, deals, tickets and reply drafts.
  - Nothing is sent until a person approves it.
  - A rule-based fallback works in English, Spanish, Portuguese and Arabic.
- The website is in four languages, including **Arabic (RTL)**, with hreflang tags and a sitemap.
- A public demo builds an isolated sandbox for each visitor, rate-limited and deleted within 24 hours.
- **Security:**
  - blind indexes for encrypted lookups
  - signed or token-checked webhooks, processed only once
  - GDPR export and deletion
- `Next.js 16` `TypeScript` `PostgreSQL` `PGlite` `Claude API` `Netlify Functions` `Paddle`

> The source code of these products is private because they are commercial. I'm happy to walk through it on request.

---

## 🎓 Degree fundamentals, and where I've applied them

| Area | Where it shows up in my work |
|---|---|
| **Programming fundamentals and OOP** | C, C++, Java, C#, Python in coursework; strict TypeScript in production |
| **Data structures and algorithms** | version-range matching for vulnerabilities, CVSS 3 scoring, deadline and timezone calculations |
| **Database systems** | relational schema design, migrations, transactions, constraints, triggers and indexes in PostgreSQL |
| **Operating systems and Linux** | Bash and PowerShell scripting, Linux build and server environments |
| **Computer networks** | HTTP and TLS, HSTS, CORS and CSP, webhooks, SMTP, rate limiting |
| **Software requirements engineering** | SRS written to ISO/IEC/IEEE 29148, with requirement IDs traced to code and tests |
| **Software design and architecture** | multi-tenant design, architecture documents to IEEE 1016, server-side rendering and server actions |
| **Software construction** | type safety, linting, pure domain logic kept apart from input/output code, code review |
| **Software quality and testing** | unit, integration, end-to-end and accessibility tests; test plans to ISO/IEC/IEEE 29119-3 and IEEE 1012 |
| **Process models and project management** | incremental and V-model development under ISO/IEC/IEEE 12207, with a definition of done for every change |
| **Human–computer interaction** | ISO 9241-110/210, WCAG 2.2 AA, Nielsen heuristics, Urdu and Arabic (RTL) interfaces |
| **Information security** | OWASP ASVS L2, NIST SP 800-63B, NIST SSDF, STRIDE threat modeling, encryption and MFA |
| **Cloud computing and DevOps** | CI/CD, serverless deployment, managed Postgres, secrets management, scheduled jobs |
| **AI / ML** | LLM integration with tool schemas and fallbacks; TensorFlow, PyTorch and scikit-learn in coursework |
| **Professional practice and ethics** | the ACM/IEEE-CS Software Engineering Code of Ethics, privacy-first design, GDPR |
| **Entrepreneurship** | market-gap research, pricing, customer validation and outreach for my own SaaS products |

**Maths and computing foundations:** calculus, linear algebra, discrete structures, probability and statistics, digital logic design, and computer organization and assembly.

---

## ⚙️ DevOps: how my projects get to production

```text
 git push ──► GitHub Actions CI ──► Vercel / Netlify build ──► DB migrations ──► live (HTTPS, security headers)
             typecheck · lint ·      own SBOM generated        run on every       cron jobs · runtime logs ·
             unit + e2e tests ·      at build time             deploy             rollback-ready deploys
             npm audit
```

- **CI/CD:**
  - GitHub Actions runs typecheck, lint, unit, integration and Playwright end-to-end tests on every push.
  - Vercel and Netlify deploy automatically from `main`.
- **Infrastructure:**
  - Vercel (with chosen regions, crons and Blob storage)
  - Netlify (Functions and Scheduled Functions)
  - Neon serverless Postgres, using a connection pooler for the app and a direct connection for migrations
- **Secrets and configuration:**
  - each environment has its own variables; secrets are marked sensitive and generated fresh, never committed
  - settings are validated with zod when the app starts
  - the app fails closed when something is misconfigured
- **Supply chain:**
  - Dependabot, `npm audit` with zero known vulnerabilities, and a CycloneDX SBOM of the app itself
  - `security.txt` and a published vulnerability-disclosure policy
- **Operations:**
  - scheduled jobs protected by a bearer secret and safe to run twice
  - runtime error monitoring, rate limits stored in Postgres, and automatic cleanup jobs
- **Also used:** Docker, Git/GitHub/GitLab, AWS, Azure, Google Cloud, Firebase, OpenStack.

---

## 💻 Tech stack

**Used in production projects**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Neon](https://img.shields.io/badge/Neon_Postgres-00E599?style=for-the-badge&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Dependabot](https://img.shields.io/badge/Dependabot-025E8C?style=for-the-badge&logo=dependabot&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-191919?style=for-the-badge&logo=anthropic&logoColor=white)

**Languages**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=dotnet&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

<details>
<summary><b>More frameworks, databases, cloud and tools I've worked with</b></summary>
<br>

**Frameworks:**
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![AngularJS](https://img.shields.io/badge/AngularJS-E23237?style=for-the-badge&logo=angularjs&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Jasmine](https://img.shields.io/badge/Jasmine-8A4182?style=for-the-badge&logo=jasmine&logoColor=white)
![Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

**Databases:**
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![CrateDB](https://img.shields.io/badge/CrateDB-009DC7?style=for-the-badge&logo=cratedb&logoColor=white)

**Cloud and DevOps:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![OpenStack](https://img.shields.io/badge/OpenStack-ED1944?style=for-the-badge&logo=openstack&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Subversion](https://img.shields.io/badge/Subversion-809CC9?style=for-the-badge&logo=subversion&logoColor=white)
![CloudBees](https://img.shields.io/badge/CloudBees-1997B5?style=for-the-badge&logo=cloudbees&logoColor=white)

**Data and machine learning:**
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

**Design:**
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logoColor=white)
![Adobe](https://img.shields.io/badge/Adobe-FF0000?style=for-the-badge&logo=adobe&logoColor=white)

</details>

---

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=itswaleedtariq&show_icons=true&theme=dark&count_private=true" alt="GitHub stats" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=itswaleedtariq&layout=compact&theme=dark" alt="Top languages" height="165">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=itswaleedtariq&theme=dark" alt="GitHub streak">
</p>
<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=itswaleedtariq&theme=radical&no-frame=true&no-bg=true&margin-w=4" alt="Trophies">
</p>

---

<p align="center">
  <i>Currently: validating Assay with EU product makers and looking for an internship where I can ship real software.</i><br><br>
  <img src="https://visitcount.itsvg.in/api?id=itswaleedtariq&icon=0&color=0" alt="Profile visits">
</p>
