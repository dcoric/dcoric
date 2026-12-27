# Denis Ćorić

Senior full-stack engineer on the open-source team at **G-Research**. I build web and cloud products with TypeScript, React and Go, and increasingly the infrastructure around AI systems: AI gateways, LLM observability, retrieval-grounded SQL generation, and the tooling that lets coding agents work safely in real codebases.

I co-maintain [FINOS git-proxy](https://github.com/finos/git-proxy), contributed ClickHouse Cloud JWT authentication to [Langfuse](https://github.com/langfuse/langfuse), and build [ReportPilot](https://github.com/dcoric/report-pilot), a self-hosted NL-to-SQL reporting workspace. Off the clock I swap the keyboard for a 7-iron or a Blender session.

## Snapshot
- 🌍 Based in Belgrade, collaborating remotely across EU/UK time zones
- 🤖 Current focus: LLM application infrastructure, from observability and RAG pipelines to evals and agent tooling
- 🧠 10+ years of experience spanning frontend platforms, API design, and DevOps automation
- 🧑‍🤝‍🧑 Leadership focus on mentoring, design systems, testing strategies, and observability culture
- 📬 Always open to OSS collaborations, AI infrastructure work, DX initiatives, and data-heavy products

## What I'm focused on
1. **AI & LLM infrastructure**: evaluating and extending open-source AI gateways (identity, budgets, policy) with a test harness that keeps the evidence, observability for LLM applications and agents (Langfuse, OpenTelemetry), RAG over database schemas and business definitions, provider-agnostic model integration (hosted APIs and local OpenAI-compatible servers), evaluation sets and regression gates.
2. **Agentic engineering**: agent skills and repository conventions that keep coding agents inside a codebase's contracts, with human review where it matters.
3. **Full-stack product engineering**: Next.js/React architectures, design systems and data visualisation up front; event-driven Node.js and Go services, GraphQL/REST APIs, PostgreSQL, ClickHouse and Redis behind them.
4. **DevEx & platform enablement**: CI/CD, policy automation, traceability, and the tooling that helps teams ship faster without sacrificing quality.

## Live metrics
<p align="center">
  <img
    src="https://streak-stats.demolab.com?user=dcoric&theme=transparent&hide_border=true"
    alt="GitHub contribution streak"
  />
</p>

<p align="center">
  <sub>Powered by <a href="https://github.com/DenverCoder1/github-readme-streak-stats">github-readme-streak-stats</a>.</sub>
</p>

## Toolbox

| AI & LLM | Frontend | Backend & Data | Platform & Ops |
| --- | --- | --- | --- |
| OpenAI, Gemini, OpenRouter, local OpenAI-compatible models | React, Next.js, Remix | Node.js, TypeScript, Go, Python, Java | AWS, Docker, Kubernetes |
| RAG, embeddings, NL-to-SQL, eval datasets | Tailwind, Styled Components, CSS/Sass | GraphQL, REST, gRPC | Terraform, GitHub Actions, Argo |
| Langfuse, OpenTelemetry tracing, agent skills | Storybook, Testing Library, Jest | PostgreSQL, ClickHouse, MongoDB, Redis | Observability (Grafana, Tempo, OpenObserve), OpenTelemetry |

## Selected projects
- [`langfuse`](https://github.com/langfuse/langfuse): open-source AI engineering platform for agent observability, evals and prompt management, built on OpenTelemetry. I contributed [JWT authentication for ClickHouse Cloud](https://github.com/langfuse/langfuse/pull/19893): static, file and OAuth client-credentials token sources with background renewal, plus a Go wrapper so migrations authenticate the same way. The matching driver change is [open upstream in golang-migrate](https://github.com/golang-migrate/migrate/pull/1467).
- [`report-pilot`](https://github.com/dcoric/report-pilot): self-hosted NL-to-SQL reporting workspace for PostgreSQL and SQL Server. RAG over schema and business definitions, a two-step pipeline (schema linking, then SQL generation), read-only checks and query budgets, a 60-question evaluation set, and a choice of OpenAI, Gemini, DeepSeek, OpenRouter or local models.
- [`git-proxy`](https://github.com/finos/git-proxy): FINOS compliance layer that enforces push policies between developers and Git remotes, built for regulated industries (maintainer). Recent work: the PostgreSQL sink backend, and an agent skill that keeps AI coding agents inside the storage-parity contract.
- [`openobserve-traces-grafana-plugin`](https://github.com/dcoric/openobserve-traces-grafana-plugin): Grafana data source for searching and exploring distributed traces stored in OpenObserve, with the native waterfall, node graph and trace-to-logs.
- [`grafana-incremental-trace-viewer`](https://github.com/G-Research/grafana-incremental-trace-viewer): Grafana plugin enabling incremental navigation through massive Tempo traces, built with TypeScript + Tailwind (G-Research OSS).
- [`redstone`](https://github.com/dcoric/redstone): knowledge management application offering markdown file storage with seamless web and mobile synchronization for cross-platform note-taking.
- [`ip-geolocation`](https://github.com/dcoric/ip-geolocation): drop-in GeoIP enrichment service combining Cloudflare headers, MaxMind fallbacks, and resilient caching strategies for edge workloads.
- [`news-feed`](https://github.com/dcoric/news-feed): aggregates breaking news headlines and search capabilities across curated sources via a clean REST API.
- [`sentry-teams-webhook`](https://github.com/dcoric/sentry-teams-webhook): converts Sentry alerts into actionable Microsoft Teams notifications for streamlined incident response.

## Outside of code
- Speak and mentor on TypeScript ergonomics, observability-first delivery, and OSS governance
- Hobbies: golf, experimental 3D modelling, and keeping Grafana dashboards aesthetically pleasing

## Connect
- 🌐 Portfolio: [dcoric.dev](https://dcoric.dev)
- 💻 GitHub: [@dcoric](https://github.com/dcoric)
- 💼 LinkedIn: [coricdenis](https://www.linkedin.com/in/coricdenis)
- 🐦 X / Twitter: [@_dcoric_](https://x.com/_dcoric_)
