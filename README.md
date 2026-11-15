# Aman Kashyap

**Backend and Systems engineer** · Third-year B.Tech, Information Technology at IIIT Allahabad

I build the infrastructure that applications run on top of. My projects include a collaborative IDE with CRDT-based editing, a CI engine with DAG scheduling, and an LLM gateway that cuts inference cost through caching and request coalescing. I am drawn to problems where concurrency, isolation, and cost have to be solved together.

Currently building **Hindsight**, an observability layer for LLM agents.

[GitHub](https://github.com/AmanKashyapp07) · [Projects](#selected-projects)

---

## Engineering Focus

- **Concurrency and coordination:** conflict-free replication, job scheduling, and request coalescing
- **Isolation and execution:** containerized workloads, PTY-backed sessions, and disposable build environments
- **LLM infrastructure:** cost control, caching, tracing, and failure analysis for inference and agent workloads

---

## Selected Projects

### [NexusIDE](https://github.com/AmanKashyapp07/NexusIDE)
*Real-time collaborative development environment*

A browser-based IDE where multiple developers edit the same codebase simultaneously, each with an independent terminal running inside an isolated Docker environment.

- Conflict-free collaborative editing using Yjs CRDTs, so concurrent edits merge without a central lock
- Per-session terminals backed by Docker containers and Linux PTYs
- Redis for real-time coordination and PostgreSQL for persistence

`React` `TypeScript` `Node.js` `Yjs` `Redis` `PostgreSQL` `Docker`

### [MagnusCI](https://github.com/AmanKashyapp07/MagnusCI)
*Container-native CI/CD execution engine*

A self-hosted CI system that validates pipeline definitions, runs independent jobs in parallel, and executes every build stage in a disposable container.

- Dependency-aware DAG scheduling that tracks a dynamic readiness frontier, dispatching each job the moment its prerequisites complete
- Asynchronous job processing with BullMQ and Redis
- Docker-isolated stages with live build-log streaming to the UI

`Node.js` `Express` `BullMQ` `Redis` `PostgreSQL` `Docker` `React`

### [Token Optimiser](https://github.com/AmanKashyapp07/Token-Optimiser)
*Cost-aware, OpenAI-compatible LLM inference gateway*

A CPU-first proxy that sits in front of an LLM provider and cuts unnecessary inference work without changing the client API.

- Token-budget and output-format controls to constrain response size
- Dual-tier semantic caching to reuse answers for similar prompts
- Singleflight request coalescing so concurrent identical requests trigger one upstream call
- Request tracing and latency analysis, with applied machine learning for routing and optimization decisions

`Python` `FastAPI` `TypeScript` `React` `scikit-learn` `SQLite`

### [Hindsight](https://github.com/AmanKashyapp07/Hindsight)
*Observability and tracing for LLM agents* (in development)

A framework-agnostic tool for capturing agent runs and making tool calls, latency, token usage, cost, and failures easy to inspect and debug.

- TypeScript SDK for trace and span capture
- Asynchronous ingestion pipeline built on Redis and BullMQ
- Trace search, step-by-step replay, and cost analytics

The architecture and roadmap are documented in the repository.

`TypeScript` `Node.js` `Express` `Redis` `BullMQ` `PostgreSQL` `React`

---

## Core Skills

| Area | Technologies |
| --- | --- |
| Languages | TypeScript, JavaScript, Python |
| Backend | Node.js, Express, FastAPI |
| Data and messaging | PostgreSQL, Redis, BullMQ, SQLite |
| Infrastructure | Docker, Linux |
| Frontend | React |
| Specialties | Distributed systems, concurrency, caching, system design, LLM infrastructure |

---

## Connect

[GitHub](https://github.com/AmanKashyapp07)
