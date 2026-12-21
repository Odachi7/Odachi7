<h1 align="center">Ryan Rodrigues</h1>

<p align="center">
  Software Engineer • TypeScript (Node.js / NestJS) • C#/.NET • SaaS &amp; ETL Architecture
</p>

<p align="center">
  Building scalable multi-tenant SaaS platforms, financial engines, reliable backend systems and data-processing pipelines.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ryanrodrigues77/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" />
  </a>
  <a href="mailto:ryanodachi77@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" />
  </a>
</p>

---

## About me

I'm a Software Engineer with almost 4 years of experience across the TypeScript/JavaScript ecosystem, currently focused on backend and full-stack engineering with Node.js (NestJS), React, Next.js and PostgreSQL, including Row-Level Security (RLS).

My current work involves multi-tenant SaaS architecture, critical financial modules such as bank reconciliation and accounts payable/receivable, OIDC authentication, RBAC, fail-closed data isolation and asynchronous queues. I also bring strong complementary experience with C#/.NET Core for corporate APIs, modernizing legacy VB6 systems and building high-performance ETL pipelines.

I'm studying Software Engineering at UNINTER while continuously deepening my knowledge of software architecture, distributed systems and production reliability.

---

## Focus areas

* Multi-tenant SaaS Architecture
* Backend &amp; Full Stack Engineering (TypeScript / Node.js / NestJS)
* Financial Domain &amp; Bank Reconciliation Engines
* ETL Pipelines &amp; Multi-format Data Ingestion (OFX, CSV, XLSX, PDF)
* Security &amp; Data Isolation (OIDC, RBAC, PostgreSQL RLS)
* REST APIs &amp; System Integration
* C#/.NET Core &amp; Legacy System Modernization
* Observability &amp; Production Troubleshooting

---

## Featured projects

### Multi-tenant SaaS Ecosystem &amp; Financial Import Engine

> Production architecture • Private system

**Stack:** TypeScript, NestJS, Next.js, PostgreSQL (RLS), Redis, OIDC, Docker

**Highlights**

* Three-layer architecture: Identity Provider SSO/OIDC with `private_key_jwt` ES256 and PKCE, an administrative ERP and a vertical SaaS platform
* Financial engine with batch settlement, multicategory allocation and both 1:1 and N:1 bank reconciliation
* Multi-format ingestion pipeline for OFX, CSV, XLSX and PDF
* Mathematical balance validation for imported financial data
* Tenant isolation with PostgreSQL RLS
* Automated test suite covering 200+ critical financial routes

This project uses proprietary architecture and data and is not publicly available.

---

### ETL Pipeline Architecture Demo

A production-inspired ETL pipeline built with .NET, designed to demonstrate streaming, parallel processing, backpressure, batch persistence, checkpoint recovery and persistent deduplication.

**Highlights**

* Streaming input with `IAsyncEnumerable`
* Multi-stage producer-consumer pipeline
* Bounded `Channel<T>` with backpressure
* Parallel transformation workers
* PostgreSQL binary `COPY`
* Batch processing and partial-batch flushing
* Checkpoint-based recovery
* Persistent deduplication
* Docker-based local environment

> This is a sanitized architectural demonstration inspired by a private production platform. It contains no proprietary source code, credentials or customer data.

[View repository](https://github.com/Odachi7/etl-pipeline-architecture-demo)

---

### Software Update Platform

A public demonstration of a centralized software distribution platform for desktop applications.

The project explores how a central server can manage releases, distribute signed artifacts and coordinate updates across a fleet of independent agents.

**Planned highlights**

* ASP.NET Core update server
* Cross-platform .NET agent
* Transactional file replacement and rollback
* Signed release manifests
* SHA-256 artifact validation
* Device authentication
* Deployment rings and phased rollouts
* Fleet telemetry and monitoring
* Fleet simulator for local demonstrations

> This project is an independent public implementation inspired by problems encountered in professional software development. It does not reproduce proprietary company code.

[View repository](https://github.com/Odachi7/update_plataform)

---

## Professional experience

**Current:** Building a multi-tenant SaaS platform and financial domain on TypeScript/Node.js (NestJS), React/Next.js, PostgreSQL (RLS), Redis, Docker, Nginx and Grafana.

**Previous — Duesoft Sistemas:** Modernized the official ERP API in C#/ASP.NET Core for 600+ clients, developed web applications with TypeScript/JavaScript and mobile applications with Flutter, and delivered integrations with iFood, Tray, Mercos and ListaMais. I also worked on VB6 → .NET migration ETL pipelines and SQL Server, PostgreSQL and Firebird optimization.

**Previous — The Social Mídia:** Worked as a Front-End Engineer with TypeScript, React, JavaScript, HTML5 and CSS3, REST integrations and payment gateways.

---

## Technologies

### Primary Stack (TypeScript &amp; Web)

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,react,nextjs,tailwind,html,css" />
</p>

### Complementary Backend &amp; Mobile

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,flutter" />
</p>

### Databases &amp; Caching

<p>
  <img src="https://skillicons.dev/icons?i=postgres,redis,mysql,sqlite" />
</p>

Additional experience: SQL Server and Firebird.

### Infrastructure &amp; Observability

<p>
  <img src="https://skillicons.dev/icons?i=docker,nginx,grafana,linux,git,github" />
</p>

---

<p align="center">
  <i>Building reliable software for complex, real-world problems.</i>
</p>
