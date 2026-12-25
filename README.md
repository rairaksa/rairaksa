<h2>Hi, I'm Rai Raksa Muhamad 👋</h2>

**Backend Software Engineer (Go | AWS | Distributed Systems)** from Bandung, Indonesia • **Open to Relocation to Auckland, New Zealand** (Tier 1 Green List pathway; subject to INZ assessment).

I bring **9+ years of software engineering experience** and **4+ years specialising in idiomatic Go (Golang)** backend services on **AWS (SNS, SQS, S3)**, **PostgreSQL**, **MySQL**, and **Redis**—with a focus on payment integrations, event-driven transaction processing, and automated financial reconciliation. I prefer clean, lightweight Go architectures over heavy frameworks.

---

### 🌐 Portfolio & NZ CV
- 🖥️ **Portfolio:** [rairaksa.github.io](https://rairaksa.github.io)
- 📄 **NZ-Standard CV (2-Page ATS PDF):** [Rai_Raksa_Backend_Engineer_CV.pdf](https://rairaksa.github.io/file/Rai_Raksa_Backend_Engineer_CV.pdf)
- 💼 **LinkedIn:** [linkedin.com/in/rairaksa](https://www.linkedin.com/in/rairaksa/)
- ✉️ **Email:** [rairaksa7@gmail.com](mailto:rairaksa7@gmail.com)

---

### 🛠️ Technical Stack

- **Primary (Production):** `Golang (idiomatic, custom boilerplate)` · `PostgreSQL` · `MySQL` · `Redis` · `AWS (SNS, SQS, S3)` · `RESTful APIs` · `GraphQL` · `Grafana (logging & alerting)` · `Linux CLI` · `Git`
- **Integrations & Payments:** `Midtrans` · `Xendit` · `Bank APIs` · `Biteship` · `Automated Settlement Reconciliation` · `Cron-Based Bank Mutation Polling` · `Idempotent Event-Driven Workflows`
- **Secondary / Supporting:** `TypeScript` · `ReactJS` · `Next.js` · `PHP (Laravel, CodeIgniter, Yii)` · `TailwindCSS` · `n8n` · `AI-assisted development (Claude Code, Antigravity)`

<p align="left">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" alt="GraphQL" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel" />
</p>

---

### 🚀 Selected Engineering Highlights

- **Settlement Reconciliation Service (Evermos, Nov 2022 – Nov 2026):** Built from scratch in Go; ingests settlement data via API, dashboard scraping, and email (`n8n`, archived in `AWS S3`), matches records to orders (`Open`, `Settled`, `Orphan`, `Need Review`), and validates totals against bank mutations—**cutting manual finance reconciliation time from a full day to under 1 hour**.
- **NuBi → UFT Integration & Async Invoice Pipeline (Evermos):** Built a `Go` + `PostgreSQL` service ingesting off-app business spreadsheets (up to **70K rows/file**) with schema normalisation, and eliminated **>1-minute HTTP timeouts and OOM service restarts** by redesigning synchronous bulk invoice creation into an asynchronous `AWS SNS/SQS` worker pipeline (`Pending → Creating → Draft`), surfacing crawled bank mutations in UFT to remove manual bank-portal logins.
- **Payment Service (Evermos):** Integrated Midtrans and a direct bank transfer method over bank APIs (configurable cron polling bank mutations and matching orders by unique code) to reduce gateway fees; published order-paid events reliably via `AWS SNS/SQS` with `Redis`.
- **Product Discovery Service (Evermos):** Maintained `Go` + `GraphQL` product-search endpoints backed by Elasticsearch and implemented keyword typo/search correction so misspelled searches return relevant catalog results instead of zero-result dead ends.
- **Halosis (`Dec 2020 – Oct 2022`):** Developed and maintained **Halosis Central** (`halosis.co.id`), a multi-tenant e-commerce platform for mid-to-upper-tier businesses with self-service merchant storefront onboarding (eliminating manual admin/CS provisioning), storefront theming modernised from `Bootstrap` to `TailwindCSS` on `Laravel Blade`, subdomain/custom-domain routing (`brand.halosis.co.id` / `brand.com`), `Xendit` payments, and `Biteship` multi-courier shipping (plus supporting work on **Halo Retail**), and promoted to `Web Development Team Lead` serving as direct engineering liaison with the CEO and CIO (`Laravel`, `Yii`, `TailwindCSS`, `MySQL`).
- **Maintenance Management System (MMS, 2026):** Industrial maintenance platform for PT Peroksida Indonesia Pratama covering preventive/corrective work orders, BOM/runtime tracking, approvals, SLA analytics, and RBAC (`Laravel`, `ReactJS`, `TypeScript`, `TailwindCSS`, `MySQL`).
- **Joinan Securities Crowdfunding (2022 – 2023):** Modular backend APIs and back-office microservices for investor onboarding, KYC, issuer campaigns, transactions, and automated reporting (`Laravel`, `MySQL`, `Redis`, `AWS S3`, `REST API`).
