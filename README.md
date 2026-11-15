# Aman Kashyap

**Backend and Systems Engineer** · Third-year B.Tech, Information Technology at IIIT Allahabad

I build the infrastructure that applications run on top of: a collaborative IDE with CRDT-based editing, a CI engine with DAG scheduling, and an LLM gateway that cuts inference cost through caching and request coalescing.

My work centers on concurrency, isolation, and LLM infrastructure, and I am drawn to problems where all three have to be solved together.

**Currently building:** [Hindsight](https://github.com/AmanKashyapp07/Hindsight), an observability layer for LLM agents.

---

## Selected Projects

### [NexusIDE](https://github.com/AmanKashyapp07/NexusIDE)
**Real-time collaborative development environment**

*The problem:* shared editing usually depends on locks or a central arbiter, and shared terminals tend to leak state between users.

A browser-based IDE where multiple developers edit the same codebase at once, each with an independent terminal inside an isolated Docker environment.

- **Lock-free collaboration:** Yjs CRDTs let concurrent edits merge deterministically, with no central lock
- **Real terminals, not emulation:** per-session Docker containers backed by Linux PTYs
- **Clear separation of state:** Redis for real-time coordination, PostgreSQL for persistence

`React` `TypeScript` `Node.js` `Yjs` `Redis` `PostgreSQL` `Docker`

### [MagnusCI](https://github.com/AmanKashyapp07/MagnusCI)
**Container-native CI/CD execution engine**

*The problem:* pipelines waste time running independent jobs serially, and builds without isolation pollute each other.

A self-hosted CI system that validates pipeline definitions, runs independent jobs in parallel, and executes every stage in a disposable container.

- **Dependency-aware scheduling:** a DAG scheduler tracks a dynamic readiness frontier and dispatches each job the moment its prerequisites finish
- **Decoupled execution:** asynchronous job processing with BullMQ and Redis
- **Clean, observable builds:** Docker-isolated stages with live log streaming to the UI

`Node.js` `Express` `BullMQ` `Redis` `PostgreSQL` `Docker` `React`

### [Token Optimiser](https://github.com/AmanKashyapp07/Token-Optimiser)
**Cost-aware, OpenAI-compatible LLM inference gateway**

*The problem:* LLM spend is dominated by redundant work, such as repeated prompts, oversized outputs, and duplicate in-flight requests.

A CPU-first proxy that sits in front of an LLM provider and removes unnecessary inference work without changing the client API.

- **Output control:** token-budget and output-format constraints to cap response size
- **Dual-tier semantic caching:** reuses answers for similar prompts, not just identical ones
- **Singleflight coalescing:** concurrent identical requests trigger a single upstream call
- **Measurable by design:** request tracing and latency analysis, with applied machine learning layered on top

`Python` `FastAPI` `TypeScript` `React` `scikit-learn` `SQLite`

### [Hindsight](https://github.com/AmanKashyapp07/Hindsight)
**Observability and tracing for LLM agents** *(in development)*

*The problem:* when an agent fails or overspends, it is hard to see which tool call, step, or retry was responsible.

A framework-agnostic tool for capturing agent runs so that tool calls, latency, token usage, cost, and failures can be inspected and debugged.

- **Trace and span capture** through a TypeScript SDK
- **Non-blocking ingestion** with an asynchronous pipeline on Redis and BullMQ
- **Debugging workflow:** trace search, step-by-step replay, and cost analytics

Architecture and roadmap are documented in the repository.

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
