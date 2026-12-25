# Manish Tiwari

**Backend and full-stack engineer.** Computer science at Sitare University, class of 2027. Former SWE intern at Beans.ai, with 10 merged open-source pull requests. Looking for backend or full-stack internships and early-career roles.

[Portfolio](https://manish-tiwari-2.vercel.app/) · [Resume](https://manish-tiwari-2.vercel.app/Manish-Tiwari-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/manish-tiwari2578/) · [Email](mailto:manishtiwari2578@gmail.com) · [Medium](https://medium.com/@manishtiwari2578)

## Experience

**SWE Intern, Beans.ai · May–July 2026**

Rebuilt the Beans Route iOS app with SwiftUI, MVVM, and Clean Architecture. Reduced third-party dependencies and automated code generation.

## Open source

- **[objectionary/eo](https://github.com/objectionary/eo/pulls?q=is%3Apr+author%3Amanishtiwari2+is%3Amerged)** (compiler): cached inference results and made naming consistent across six modules.
- **[system-design-mastery](https://github.com/mannietech15/system-design-mastery/pulls?q=is%3Apr+author%3Amanishtiwari2+is%3Amerged)**: replaced a full key scan on every request with a min-heap.
- **[ResumeBuilder](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0/pull/13)**: fixed database migrations so a fresh setup works.

## Featured projects

### Alarsio

<a href="./assets/projects/alarsio.png"><img src="./assets/projects/alarsio.png" alt="Screenshot of the Alarsio public site" width="100%"></a>

Offline-first construction platform built by a four-person team, now in pilot. Supervisors capture attendance in the field, and owners review it on the web. I own identity and access, sites, workforce, attendance, and wage summaries. Access is enforced with row-level security, with SQL tests and CI.

<sub>Next.js · Expo · Supabase · Turborepo</sub>

[Source](https://github.com/alarsio-labs/alarsio-web) · [Live site](https://www.alarsio.com/) · [Feature status](https://github.com/alarsio-labs/alarsio-web/blob/main/docs/FEATURES.md) · [Details](./PROJECTS.md#alarsio)

### NextHire

<a href="./assets/projects/nexthire.png"><img src="./assets/projects/nexthire.png" alt="Screenshot of NextHire’s problem editor during a timed contest" width="100%"></a>

Online judge that runs code in a throwaway Docker container: no network, read-only filesystem, non-root user, memory and time limits. A BullMQ worker runs submissions, never the API. 219 server tests. Runs locally; there is no hosted demo.

<sub>React · Node.js · PostgreSQL · Redis · Docker</sub>

[Source](https://github.com/manishtiwari2/nexthire) · [Design notes](https://github.com/manishtiwari2/nexthire/tree/main/docs) · [Testing](https://github.com/manishtiwari2/nexthire/blob/main/docs/TESTING.md) · [Details](./PROJECTS.md#nexthire)

### Agentic RAG over PDFs

<a href="./assets/projects/agentic-rag.png"><img src="./assets/projects/agentic-rag.png" alt="Architecture diagram of PDF ingestion, hybrid retrieval, reranking, and answer generation" width="100%"></a>

Cited question answering over PDFs: OCR, BM25 plus dense retrieval, reranking, and a bounded agent loop, tested with a 76-question benchmark. The agent loop scored lower on faithfulness than the plain hybrid baseline (0.91 vs 0.95, on lightweight stand-in models). Runs locally with Docker Compose.

<sub>Python · BM25 · Cross-encoder reranking · PostgreSQL · Docker</sub>

[Source](https://github.com/manishtiwari2/agentic-rag-pdf) · [Results](https://github.com/manishtiwari2/agentic-rag-pdf#results) · [Limitations](https://github.com/manishtiwari2/agentic-rag-pdf#honest-limitations) · [Details](./PROJECTS.md#agentic-rag-over-pdfs)

## More projects

- **[System Design Lab](https://github.com/manishtiwari2/system-design-lab)**: 28 system design concepts as Python lessons you can run.
- **[AgentSkill Studio](https://github.com/manishtiwari2/AgentSkillStudio)**: build and benchmark skills for AI coding agents (FastAPI, React).
- **[TaskFlow API](https://github.com/manishtiwari2/taskflow-api)**: Django REST API with JWT, tested access rules, and CI.
- **[DevDoctor MCP](https://github.com/manishtiwari2/devdoctor-mcp)**: local MCP server that diagnoses Java and Maven projects.
- **[UPI Gateway](./PROJECTS.md#upi-gateway)** (private source): multi-merchant payments with signed, retried webhooks.
- **[GATE Saathi](https://github.com/manishtiwari2/gate-saathi)**: exam practice with timed mocks and live study rooms.
- **[BLOOP Interpreter](https://github.com/manishtiwari2/bloop-interpreter-java)**: hand-written lexer, parser, and evaluator, with a [web playground](https://bloop-web.onrender.com/).
- **[Customer Churn Predictor](https://github.com/manishtiwari2/customer-churn-predictor)**: Random Forest served through FastAPI, 0.855 ROC-AUC on the test set.

[All projects →](./PROJECTS.md)
