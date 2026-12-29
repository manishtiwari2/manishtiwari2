# Project index

[Back to @manishtiwari2’s profile](./README.md)

## Portfolio projects

### Alarsio

Offline-first construction operations for contractors running multiple sites. I co-founded it. On a four-person team, I own Identity and Access, Sites, Workforce, Attendance, and Wage Summaries. The Expo app captures field attendance and site visits. A Next.js dashboard lets owners review and correct records. Supabase Postgres and row-level security enforce access, while the team’s SQLite outbox supports offline capture.

[Source and architecture](https://github.com/alarsio-labs/alarsio-web) · [Live site](https://www.alarsio.com/) · [Site screenshot](./assets/projects/alarsio.png)

### UPI Gateway

A multi-merchant UPI gateway with dynamic QR checkout, provider-verified payments, refunds, and signed merchant webhooks. The NestJS API writes payment and refund events in the same PostgreSQL transaction as the state change. A Redis-backed BullMQ worker delivers signed webhooks with retries. Next.js provides the merchant and admin interfaces.

Private source · [Architecture diagram](./assets/projects/upi-gateway.png)

### NextHire

A coding practice platform with a browser editor, timed contests, and spaced repetition. A background judge runs Python, C++, and Java submissions against hidden tests in isolated Docker containers. Socket.IO pushes verdicts to the React client, with polling as a fallback. The repo documents 219 server tests and an end-to-end smoke script. It runs locally only; there is no hosted demo because the judge needs a Docker host.

[Source](https://github.com/manishtiwari2/nexthire) · [Design notes](https://github.com/manishtiwari2/nexthire/tree/main/docs) · [Editor screenshot](./assets/projects/nexthire.png)

### Agentic RAG over PDFs

A Python pipeline for cited PDF question answering. It uses OCR for scanned pages, combines FAISS and BM25 retrieval, and reranks the fused candidates. Page references resolve from retrieved passages. I compared a baseline with a bounded agent loop using 76 human-verified questions across five PDFs and kept the baseline after the agent loop reduced faithfulness. These runs use lightweight stand-in models.

[Source](https://github.com/manishtiwari2/agentic-rag-pdf) · [Pipeline diagram](./assets/projects/agentic-rag.png)

### GATE Saathi

A collaborative exam-preparation app with a previous-year question library, official timed mocks, a Claude-powered doubt feature, and study rooms with chat, presence, and focus timers. Next.js serves the interface and API, Prisma handles PostgreSQL access, and Supabase Auth powers sign-in.

[Source](https://github.com/manishtiwari2/gate-saathi) · [Home screenshot](./assets/projects/gate-saathi.png)

### BLOOP Interpreter

A team-built, object-oriented scripting language. The Java implementation turns source text into tokens, parses them into an abstract syntax tree with a hand-written recursive-descent parser, and evaluates that tree. A separate web interface exposes the interpreter as a playground.

[Interpreter source](https://github.com/manishtiwari2/bloop-interpreter-java) · [Web interface source](https://github.com/manishtiwari2/bloop-web) · [Playground](https://bloop-web.onrender.com/) · [Playground screenshot](./assets/projects/bloop.png)

### Customer Churn Predictor

A churn prediction service for the IBM Telco Customer Churn dataset. The training pipeline compares models and serves the selected Random Forest through FastAPI. The repo includes prediction explanations, a model card, Docker, and automated tests. Held-out metrics reported in the repo are 0.855 ROC-AUC and 0.81 recall.

[Source and evaluation](https://github.com/manishtiwari2/customer-churn-predictor) · [Prediction UI screenshot](./assets/projects/churn.png)

### URL Shortener

A Spring Boot and React application with Base62 codes, custom aliases, expiry, and click analytics. PostgreSQL stores link ownership and state. Redis caches frequent redirects, with a database fallback if the cache is unavailable. Analytics run outside the redirect request.

Private source · [Redirect-path diagram](./assets/projects/url-shortener.png)

### Contest Judge

A local Java and Python programming-contest judge with hidden-test grading, a browser editor, and a host dashboard for participants and verdicts. Supports solo use and shared contests with join codes.

[Source](https://github.com/manishtiwari2/contest-self) · [Host dashboard screenshot](./assets/projects/contest-judge.png)

### TaskFlow API

A Django REST API for creating projects, inviting members, and assigning tasks. It uses PostgreSQL, JWT authentication, and project-scoped permissions. OpenAPI docs are available in a local Swagger UI, and CI runs API tests for permissions, filters, throttling, and query counts.

[Source and setup](https://github.com/manishtiwari2/taskflow-api) · [Swagger screenshot](./assets/projects/taskflow.png)

## Other public projects

### Applications and tools

| Repository | Project |
| --- | --- |
| [Canteen API](https://github.com/manishtiwari2/canteen-api) | Campus canteen food-ordering API built as a backend practice project. |
| [Myers Diff Algorithm](https://github.com/manishtiwari2/myers-diff-algorithm) | Java implementation of Myers’ diff algorithm. |
| [Exam Seating Allocation](https://github.com/manishtiwari2/exam-seating-allocation) | Java seating allocator that keeps students from the same branch apart. |
| [Samvad](https://github.com/manishtiwari2/samvad) | Frontend for the CampusConnect application. |
| [InAmigos Foundation](https://github.com/manishtiwari2/inamigos-foundation) | Website for the InAmigos Foundation. |
| [Portfolio (earlier version)](https://github.com/manishtiwari2/portfolio-old) | Earlier personal site built with HTML, CSS, and JavaScript. |

### Applied AI and data

| Repository | Project |
| --- | --- |
| [Indian Food CLIP](https://github.com/manishtiwari2/indian-food-clip) | Deep-learning course experiment comparing zero-shot and few-shot Indian food recognition with CLIP. |
| [Video Agent](https://github.com/manishtiwari2/video-agent) | Meeting-video assistant for transcripts, summaries, action items, and questions. |
| [AI Travel Lead Assistant](https://github.com/manishtiwari2/ai-travel-lead-assistant) | AI-assisted travel lead intake. |
| [RideFair Estimator](https://github.com/manishtiwari2/RideFair-estimater) | Ride-fare estimation and scam detection using regression and classification. |
| [SEIR Projects](https://github.com/manishtiwari2/SEIR_Projects) | Python data collection script. |
| [LinkedIn Network Analysis](https://github.com/manishtiwari2/linkedIn-network-analysis) | Network-analysis notebooks. |
| [Basic Machine Learning Projects](https://github.com/manishtiwari2/basic-machine-learning-projects) | Foundational machine-learning notebooks and exercises. |

### Practice, coursework, and resources

| Repository | Contents |
| --- | --- |
| [DSA in Java](https://github.com/manishtiwari2/dsa-in-java) | Data structures and algorithms solutions with approaches. |
| [DSA Practice in Java](https://github.com/manishtiwari2/dsa-practice-java) | Independent Java problem-solving practice. |
| [45 Days SDE Sheet Challenge](https://github.com/manishtiwari2/45-Days-SDE-Sheet-Challenge) | Solutions and notes from a structured interview-preparation challenge. |
| [CSES Problems](https://github.com/manishtiwari2/cses-problems) | Java solutions for the CSES Problem Set. |
| [NeetCode Submissions](https://github.com/manishtiwari2/neetcode-submissions-vim2e07q) | Synced NeetCode submissions. |
| [GATE CSE 2027 Resource Hub](https://github.com/manishtiwari2/GATE-CSE-2027-Resource-Hub) | Curated GATE CSE notes and previous-year papers. |
| [Generative AI Learning](https://github.com/manishtiwari2/generative-ai-learning) | Notes and experiments on LLMs, RAG, and agents. |
| [System Design Lab](https://github.com/manishtiwari2/system-design-lab) | 29 system design concepts as runnable Python lessons. |
| [AgentSkill Studio](https://github.com/manishtiwari2/AgentSkillStudio) | Build and benchmark skills for AI coding agents. |
| [DevDoctor MCP](https://github.com/manishtiwari2/devdoctor-mcp) | MCP server that diagnoses Java and Maven projects. |
| [Swift OOP Labs](https://github.com/manishtiwari2/swift-oop-labs) | Object-oriented programming exercises in Swift. |
| [Advanced OOP Java Labs](https://github.com/manishtiwari2/advance-oop-java-labs) | Advanced object-oriented programming exercises in Java. |
| [Startup](https://github.com/manishtiwari2/startup) | Project research and planning materials, including a tracker and roadmap. |

### Archived repositories

| Repository | Contents |
| --- | --- |
| [C Programming Codes](https://github.com/manishtiwari2/c-programming-codes) | C programming exercises. |
| [LDU Factorisation](https://github.com/manishtiwari2/LDU-factorisation) | Linear algebra project on LDU factorisation. |
| [100 Days of Machine Learning](https://github.com/manishtiwari2/100Days-of-machine-learning) | Machine-learning practice notebooks. |
| [AI Course Algorithms](https://github.com/manishtiwari2/AI-course-Sem03-algorithm) | Semester-three AI coursework notebooks. |
| [Chai aur React](https://github.com/manishtiwari2/chai-aur-react) | Exercises from Hitesh Choudhary’s React series. |
| [Chai with JavaScript](https://github.com/manishtiwari2/Chai-with-JavaScript) | JavaScript learning exercises. |
