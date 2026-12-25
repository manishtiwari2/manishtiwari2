# Manish Tiwari

**@manishtiwari2 · Software engineer**

I build backend systems and full-stack products, with a focus on payment workflows, offline-first operations, and evaluating retrieval systems. I'm studying computer science at Sitare University and graduate in 2027.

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


<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Alarsio</h3>
      <a href="./assets/projects/alarsio.png"><img src="./assets/projects/alarsio.png" alt="Screenshot of the Alarsio public site" width="100%"></a>
      <p><strong>Construction operations</strong></p>
      <p>Owned Sites and Attendance on a four-person team building an offline-first construction platform. Site supervisors capture attendance in the field, and owners review and correct records on the web.</p>
      <p><sub>Next.js · Expo · Supabase · Turborepo</sub></p>
      <p><a href="https://github.com/alarsio-labs/alarsio-web">Source</a> · <a href="https://www.alarsio.com/">Live site</a> · <a href="./PROJECTS.md#alarsio">Project details</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>UPI Gateway</h3>
      <a href="./assets/projects/upi-gateway.png"><img src="./assets/projects/upi-gateway.png" alt="Architecture diagram of the UPI Gateway and its webhook delivery workers" width="100%"></a>
      <p><strong>Payments · Private source</strong></p>
      <p>Built a multi-merchant payments backend with provider-verified payment status, refunds, and signed webhook delivery. Payment events are recorded with the state change and delivered by a retrying worker.</p>
      <p><sub>NestJS · Next.js · PostgreSQL · Redis · BullMQ</sub></p>
      <p><a href="./PROJECTS.md#upi-gateway">Architecture notes</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>NextHire</h3>
      <a href="./assets/projects/nexthire.png"><img src="./assets/projects/nexthire.png" alt="Screenshot of NextHire’s problem editor during a timed contest" width="100%"></a>
      <p><strong>Online judge</strong></p>
      <p>Built a coding practice platform that runs submissions against hidden tests in isolated Docker containers. Verdicts arrive live, and users can enter timed contests or revisit problems through spaced repetition.</p>
      <p><sub>React · Node.js · PostgreSQL · Redis · Docker</sub></p>
      <p><a href="https://github.com/manishtiwari2/nexthire">Source</a> · <a href="./PROJECTS.md#nexthire">Project details</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Agentic RAG over PDFs</h3>
      <a href="./assets/projects/agentic-rag.png"><img src="./assets/projects/agentic-rag.png" alt="Architecture diagram of PDF ingestion, hybrid retrieval, reranking, and answer generation" width="100%"></a>
      <p><strong>Retrieval and evaluation · Private source</strong></p>
      <p>Built cited PDF question answering with OCR, hybrid retrieval, and reranking. Evaluated retrieval and agent-loop variants on 76 human-verified questions and kept the baseline when the agent loop reduced faithfulness.</p>
      <p><sub>Python · FAISS · BM25 · Cross-encoder reranking</sub></p>
      <p><a href="./PROJECTS.md#agentic-rag-over-pdfs">Evaluation notes</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>GATE Saathi</h3>
      <a href="./assets/projects/gate-saathi.png"><img src="./assets/projects/gate-saathi.png" alt="Screenshot of the GATE Saathi homepage and study room preview" width="100%"></a>
      <p><strong>Collaborative exam preparation</strong></p>
      <p>Built a practice platform with previous-year questions, timed mocks, and collaborative study rooms with chat and presence. The AI doubt feature uses Claude.</p>
      <p><sub>Next.js · TypeScript · PostgreSQL · Prisma</sub></p>
      <p><a href="https://github.com/manishtiwari2/gate-saathi">Source</a> · <a href="./PROJECTS.md#gate-saathi">Project details</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>BLOOP Interpreter</h3>
      <a href="./assets/projects/bloop.png"><img src="./assets/projects/bloop.png" alt="Screenshot of the BLOOP web playground with its editor and output panel" width="100%"></a>
      <p><strong>Programming languages</strong></p>
      <p>Built a small object-oriented language with a hand-written lexer, a recursive-descent parser, and a tree-walking evaluator. A companion web playground lets visitors run programs.</p>
      <p><sub>Java · JavaScript</sub></p>
      <p><a href="https://github.com/manishtiwari2/bloop-interpreter-java">Source</a> · <a href="https://bloop-web.onrender.com/">Playground</a> · <a href="./PROJECTS.md#bloop-interpreter">Project details</a></p>
    </td>
  </tr>
</table>

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Customer Churn Predictor</h3>
      <a href="./assets/projects/churn.png"><img src="./assets/projects/churn.png" alt="Screenshot of the churn prediction form and its result panel" width="100%"></a>
      <p><strong>Model serving</strong></p>
      <p>Served a Random Forest model through FastAPI, with a reproducible training pipeline, Docker, tests, and a model card. The selected model reached 0.855 ROC-AUC on the held-out test set.</p>
      <p><sub>Python · scikit-learn · FastAPI · Docker</sub></p>
      <p><a href="https://github.com/manishtiwari2/customer-churn-predictor">Source</a> · <a href="./PROJECTS.md#customer-churn-predictor">Project details</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>URL Shortener</h3>
      <a href="./assets/projects/url-shortener.png"><img src="./assets/projects/url-shortener.png" alt="Architecture diagram of the short-link redirect path and asynchronous analytics" width="100%"></a>
      <p><strong>Backend systems · Private source</strong></p>
      <p>Built a modular Spring Boot service for short links. Redirects use Redis with a PostgreSQL fallback, while click analytics run off the request path.</p>
      <p><sub>Java · Spring Boot · React · PostgreSQL · Redis</sub></p>
      <p><a href="./PROJECTS.md#url-shortener">Architecture notes</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Contest Judge</h3>
      <a href="./assets/projects/contest-judge.png"><img src="./assets/projects/contest-judge.png" alt="Screenshot of the Contest Judge host dashboard" width="100%"></a>
      <p><strong>Developer tools</strong></p>
      <p>Built a lightweight Java and Python contest judge with an in-browser editor, hidden-test grading, and a live host dashboard. Participants can join a contest over a local network.</p>
      <p><sub>Python · Java</sub></p>
      <p><a href="https://github.com/manishtiwari2/contest-self">Source</a> · <a href="./PROJECTS.md#contest-judge">Project details</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>TaskFlow API</h3>
      <a href="./assets/projects/taskflow.png"><img src="./assets/projects/taskflow.png" alt="Screenshot of TaskFlow API’s Swagger documentation showing auth and project routes" width="100%"></a>
      <p><strong>Backend API</strong></p>
      <p>Built a REST API for project membership and task assignments with owner and member permissions, JWT authentication, OpenAPI documentation, and automated checks in CI.</p>
      <p><sub>Django REST Framework · PostgreSQL · OpenAPI</sub></p>
      <p><a href="https://github.com/manishtiwari2/taskflow-api">Source</a> · <a href="./PROJECTS.md#taskflow-api">Project details</a></p>
    </td>
  </tr>
</table>

[More software projects, coursework, and practice repositories →](./PROJECTS.md#other-public-projects)

## Writing

<!-- BLOG-POST-LIST:START -->
- [AI Agents: 25 Essential Terms Every Beginner Should Know](https://medium.com/@manishtiwari2578/ai-agents-25-essential-terms-every-beginner-should-know-918b211f8d50?source=rss-7de4616ce233------2)
- [Dynamic Programming: How I Learned to Convert Memoization &lpar;Top-Down&rpar; to Tabulation &lpar;Bottom-Up&rpar;](https://medium.com/@manishtiwari2578/dynamic-programming-how-i-learned-to-convert-memoization-top-down-to-tabulation-bottom-up-5489ae64d0cd?source=rss-7de4616ce233------2)
- [Why Every AI Engineer Should Learn Hugging Face](https://medium.com/@manishtiwari2578/why-every-ai-engineer-should-learn-hugging-face-510cac9b448e?source=rss-7de4616ce233------2)
- [From RNNs to ChatGPT: Understanding the Architecture Behind Modern AI](https://medium.com/@manishtiwari2578/from-rnns-to-chatgpt-understanding-the-architecture-behind-modern-ai-d701d8296e90?source=rss-7de4616ce233------2)
<!-- BLOG-POST-LIST:END -->

[More on Medium](https://medium.com/@manishtiwari2578)
