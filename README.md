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

### TaskFlow API

<a href="./assets/projects/taskflow.png"><img src="./assets/projects/taskflow.png" alt="Screenshot of TaskFlow API’s Swagger documentation showing auth and project routes" width="100%"></a>

Django REST API for projects, members, and tasks, with JWT authentication and tested access rules. A test caps the project list at 3 queries. 46 tests, 99% coverage, and CI on PostgreSQL 16.

<sub>Django REST Framework · PostgreSQL · OpenAPI</sub>

[Source and setup](https://github.com/manishtiwari2/taskflow-api) · [Interview notes](https://github.com/manishtiwari2/taskflow-api/blob/main/docs/INTERVIEW_NOTES.md) · [Details](./PROJECTS.md#taskflow-api)

## More projects

- **[UPI Gateway](./PROJECTS.md#upi-gateway)** (private source): multi-merchant payments with signed, retried webhooks.
- **[Agentic RAG over PDFs](./PROJECTS.md#agentic-rag-over-pdfs)** (private source): cited PDF answers, evaluated on 76 human-verified questions.
- **[GATE Saathi](https://github.com/manishtiwari2/gate-saathi)**: exam practice with timed mocks and live study rooms.
- **[BLOOP Interpreter](https://github.com/manishtiwari2/bloop-interpreter-java)**: hand-written lexer, parser, and evaluator, with a [web playground](https://bloop-web.onrender.com/).
- **[Customer Churn Predictor](https://github.com/manishtiwari2/customer-churn-predictor)**: Random Forest served through FastAPI, 0.855 ROC-AUC on the test set.

[All projects →](./PROJECTS.md)
