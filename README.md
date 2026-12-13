# Manish Tiwari

**@manishtiwari2 · Backend and full-stack engineer**

I'm studying computer science at Sitare University and graduate in 2027. I'm looking for backend or full-stack internships and early-career roles.

I build payment workflows, offline-first apps, and services with real tests. Start with [Alarsio](#alarsio) (offline-first construction app, in pilot), [NextHire](#nexthire) (sandboxed code judge), and [TaskFlow API](#taskflow-api) (Django REST, CI on every pull request).

[Portfolio](https://manish-tiwari-2.vercel.app/) · [Resume](https://manish-tiwari-2.vercel.app/Manish-Tiwari-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/manish-tiwari2578/) · [Email](mailto:manishtiwari2578@gmail.com)

## Experience

**SWE Intern, Beans.ai · May–July 2026**

Rebuilt the Beans Route iOS app with SwiftUI, MVVM, and Clean Architecture. Reduced third-party dependencies and automated code generation.

## Open source

One pull request merged into [ResumeBuilder_Ver1.0](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0), an AI resume builder made with Next.js and PostgreSQL (merged 25 Dec 2026):

- [#13](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0/pull/13): the Prisma migrations now match the schema, so `prisma migrate deploy` on an empty database creates every table and column the app needs. Closes [#5](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0/issues/5).

Six pull requests merged into [objectionary/eo](https://github.com/objectionary/eo), the compiler and runtime for EOLANG, an experimental object-oriented language (merged 22 Dec 2026):

- [#10371](https://github.com/objectionary/eo/pull/10371): the compiler now caches the results of its `eo:infer` step, so an unchanged program is not inferred again. Closes [#10331](https://github.com/objectionary/eo/issues/10331).
- [#10372](https://github.com/objectionary/eo/pull/10372), [#10373](https://github.com/objectionary/eo/pull/10373), [#10374](https://github.com/objectionary/eo/pull/10374), [#10375](https://github.com/objectionary/eo/pull/10375) and [#10376](https://github.com/objectionary/eo/pull/10376): `receiver` meant two things, so the parser, printer, runtime, inference, lowering and Maven plugin modules now say "parent" or "dispatch target". Closes [#10317](https://github.com/objectionary/eo/issues/10317).

Three pull requests merged into [system-design-mastery](https://github.com/mannietech15/system-design-mastery), a Python project for learning system design by running it (my first open-source contributions, merged 19 Dec 2026):

- [#251](https://github.com/mannietech15/system-design-mastery/pull/251): the idempotency store no longer scans every stored key on each request. Finished keys sit in a min-heap ordered by start time, so cleanup only touches keys that expired. Closes [#209](https://github.com/mannietech15/system-design-mastery/issues/209).
- [#253](https://github.com/mannietech15/system-design-mastery/pull/253) and [#254](https://github.com/mannietech15/system-design-mastery/pull/254): an optional `--seed N` for the demos of chapters 10, 13, 15, 18, 19, 20, 21, 23 and 24, with unchanged default output.

## Featured projects

[Full project index](./PROJECTS.md) · [Public repositories](https://github.com/manishtiwari2?tab=repositories)

### Alarsio

**Construction operations**

<a href="./assets/projects/alarsio.png"><img src="./assets/projects/alarsio.png" alt="Screenshot of the Alarsio public site" width="100%"></a>

Offline-first construction platform built by a four-person team. Site supervisors capture attendance in the field, and owners review and correct records on the web. The repo README lists Identity and Access, Sites, Workforce, Attendance, and Wage Summaries under my name. Some of these were handed to me when a teammate left.

**Evidence:** row-level security on every table, SQL test suites, written architecture decisions in `docs/`, and CI for typecheck, lint, tests, and database tests. Pilot stage; the Android build is an internal pilot APK.

<sub>Next.js · Expo · Supabase · Turborepo</sub>

[Source](https://github.com/alarsio-labs/alarsio-web) · [Live site](https://www.alarsio.com/) · [Feature status](https://github.com/alarsio-labs/alarsio-web/blob/main/docs/FEATURES.md) · [Project details](./PROJECTS.md#alarsio)

### NextHire

**Online judge**

<a href="./assets/projects/nexthire.png"><img src="./assets/projects/nexthire.png" alt="Screenshot of NextHire’s problem editor during a timed contest" width="100%"></a>

Code runs against hidden tests in a throwaway Docker container with no network, a read-only filesystem, a non-root user, and memory and time limits. The API never runs user code. A BullMQ worker does, and verdicts reach the browser over Socket.IO, with polling as a fallback. Users can enter timed contests or revisit problems through spaced repetition.

**Evidence:** 219 server tests, a seed step that refuses any problem whose reference solution fails its own tests, and an end-to-end smoke script. 12 judged problems. Local only: there is no hosted demo because the judge needs a Docker host.

<sub>React · Node.js · PostgreSQL · Redis · Docker</sub>

[Source](https://github.com/manishtiwari2/nexthire) · [Design notes](https://github.com/manishtiwari2/nexthire/tree/main/docs) · [Testing](https://github.com/manishtiwari2/nexthire/blob/main/docs/TESTING.md) · [Project details](./PROJECTS.md#nexthire)

### TaskFlow API

**Backend API**

<a href="./assets/projects/taskflow.png"><img src="./assets/projects/taskflow.png" alt="Screenshot of TaskFlow API’s Swagger documentation showing auth and project routes" width="100%"></a>

Django REST API for projects, members, and tasks, with JWT authentication. Non-members get 404. Members who are not the owner get 403 on changes. A task can only be assigned to a project member. A test caps the project list at 3 queries.

**Evidence:** 46 tests and 99% coverage reported in the repo. GitHub Actions runs the tests, lint, and a migration check on PostgreSQL 16; the latest run on `main` passed. Runs locally in about two minutes. No hosted demo.

<sub>Django REST Framework · PostgreSQL · OpenAPI</sub>

[Source and setup](https://github.com/manishtiwari2/taskflow-api) · [Interview notes](https://github.com/manishtiwari2/taskflow-api/blob/main/docs/INTERVIEW_NOTES.md) · [Project details](./PROJECTS.md#taskflow-api)

### UPI Gateway

**Payments · Private source**

<a href="./assets/projects/upi-gateway.png"><img src="./assets/projects/upi-gateway.png" alt="Architecture diagram of the UPI Gateway and its webhook delivery workers" width="100%"></a>

Multi-merchant payments backend with provider-verified payment status, refunds, and signed webhook delivery. Payment events are written in the same database transaction as the state change and delivered by a retrying worker.

**Evidence:** architecture diagram and design notes only. The source is private.

<sub>NestJS · Next.js · PostgreSQL · Redis · BullMQ</sub>

[Architecture notes](./PROJECTS.md#upi-gateway)

### Agentic RAG over PDFs

**Retrieval and evaluation · Private source**

<a href="./assets/projects/agentic-rag.png"><img src="./assets/projects/agentic-rag.png" alt="Architecture diagram of PDF ingestion, hybrid retrieval, reranking, and answer generation" width="100%"></a>

Cited PDF question answering with OCR, hybrid retrieval, and reranking. I compared a baseline with a bounded agent loop on 76 human-verified questions and kept the baseline when the agent loop reduced faithfulness.

**Evidence:** pipeline diagram and evaluation notes only. The source is private.

<sub>Python · FAISS · BM25 · Cross-encoder reranking</sub>

[Evaluation notes](./PROJECTS.md#agentic-rag-over-pdfs)

### GATE Saathi

**Collaborative exam preparation**

<a href="./assets/projects/gate-saathi.png"><img src="./assets/projects/gate-saathi.png" alt="Screenshot of the GATE Saathi homepage and study room preview" width="100%"></a>

Practice platform with previous-year questions, timed mocks, and collaborative study rooms with chat and presence. The AI doubt feature uses Claude.

<sub>Next.js · TypeScript · PostgreSQL · Prisma</sub>

[Source](https://github.com/manishtiwari2/gate-saathi) · [Project details](./PROJECTS.md#gate-saathi)

## More projects

- **BLOOP Interpreter** — object-oriented language with a hand-written lexer, recursive-descent parser, and tree-walking evaluator, plus a web playground. [Source](https://github.com/manishtiwari2/bloop-interpreter-java) · [Playground](https://bloop-web.onrender.com/) · [Details](./PROJECTS.md#bloop-interpreter)
- **Customer Churn Predictor** — Random Forest served through FastAPI, with Docker, tests, and a model card. 0.855 ROC-AUC on the held-out test set. [Source](https://github.com/manishtiwari2/customer-churn-predictor) · [Details](./PROJECTS.md#customer-churn-predictor)
- **URL Shortener** (private source) — Spring Boot service with Redis redirects, a PostgreSQL fallback, and analytics off the request path. [Architecture notes](./PROJECTS.md#url-shortener)
- **Contest Judge** — local Java and Python contest judge with hidden-test grading and a host dashboard. [Source](https://github.com/manishtiwari2/contest-self) · [Details](./PROJECTS.md#contest-judge)

[More software projects, coursework, and practice repositories →](./PROJECTS.md#other-public-projects)

## Writing

<!-- BLOG-POST-LIST:START -->
- [AI Agents: 25 Essential Terms Every Beginner Should Know](https://medium.com/@manishtiwari2578/ai-agents-25-essential-terms-every-beginner-should-know-918b211f8d50?source=rss-7de4616ce233------2)
- [Dynamic Programming: How I Learned to Convert Memoization &lpar;Top-Down&rpar; to Tabulation &lpar;Bottom-Up&rpar;](https://medium.com/@manishtiwari2578/dynamic-programming-how-i-learned-to-convert-memoization-top-down-to-tabulation-bottom-up-5489ae64d0cd?source=rss-7de4616ce233------2)
- [Why Every AI Engineer Should Learn Hugging Face](https://medium.com/@manishtiwari2578/why-every-ai-engineer-should-learn-hugging-face-510cac9b448e?source=rss-7de4616ce233------2)
- [From RNNs to ChatGPT: Understanding the Architecture Behind Modern AI](https://medium.com/@manishtiwari2578/from-rnns-to-chatgpt-understanding-the-architecture-behind-modern-ai-d701d8296e90?source=rss-7de4616ce233------2)
<!-- BLOG-POST-LIST:END -->

[More on Medium](https://medium.com/@manishtiwari2578)
