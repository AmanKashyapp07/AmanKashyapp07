<p align="center">
  <img src="./assets/hero.svg" alt="Aman Kashyap — Backend and AI infrastructure, IIIT Allahabad" width="100%" />
</p>

I build the systems applications run on: an LLM gateway that cuts inference cost, a collaborative IDE with isolated sandboxes, and a CI engine that schedules jobs the moment they're ready. Concurrency, isolation, and cost are the problems I keep coming back to — and I benchmark what I build instead of guessing.

The three projects below are the best representation of how I work: systems designed around hard constraints, then measured until the numbers hold up.

```console
$ aman --stack
C++ · TypeScript · Python · Node.js · FastAPI · PostgreSQL · Redis · Docker · Linux

$ aman --principles
benchmark it. isolate it. test it.
```

<p align="center">
  <img src="./assets/metrics.svg" alt="−43.5% LLM cost per correct task · 0.326 ms sandbox checkout · 1,363 CI jobs/sec · 667 tests" width="100%" />
</p>

## At a glance

| Project | What it is | Headline result |
| --- | --- | --- |
| **[Token Optimiser](https://github.com/AmanKashyapp07/Token-Optimiser)** | OpenAI-compatible LLM inference gateway | **−43.5%** cost per correct task, 0% truncation |
| **[NexusIDE](https://github.com/AmanKashyapp07/NexusIDE)** | Multiplayer browser IDE, CRDT editing, Docker sandboxes | **0.326 ms** warm checkout (363× vs cold) |
| **[MagnusCI](https://github.com/AmanKashyapp07/MagnusCI)** | Self-hosted, container-native CI/CD engine | **−17.3%** pipeline latency, 1,363 jobs/sec |

## Selected work

### [Token Optimiser](https://github.com/AmanKashyapp07/Token-Optimiser) — cut LLM cost without touching client code

A CPU-first, OpenAI-compatible gateway: point your existing SDK at a new `base_url` and it removes redundant inference work in front of the provider.

- **Two-layer caching** — exact hits in <0.15 ms; semantic hits at 1.85 ms median, guarded by 9 deterministic validation gates so similar-but-different prompts never collide. **0 false hits across 350 adversarial prompt pairs.**
- **Singleflight coalescing, complexity-based model routing, and adaptive output budgeting** — concurrent identical requests become one upstream call, and output caps are predicted per request instead of fixed.
- **Measured, not claimed:** 43.5% lower cost per correct task vs unconstrained GPT-4o on a 250-task benchmark, with 0% truncation where a naive static cap truncates 28%. 284 tests.

`Python` `FastAPI` `Redis` `React` `scikit-learn` `Docker`

### [NexusIDE](https://github.com/AmanKashyapp07/NexusIDE) — multiplayer editing, real terminals, hard isolation

A browser IDE where multiple developers edit the same codebase at once, each with a real bash terminal inside an isolated Docker sandbox.

- **Lock-free collaboration** — Yjs CRDTs merge concurrent edits deterministically: 37.97 ms median convergence at 10 clients, bit-for-bit identical, no central lock.
- **Warm sandbox pool** — 0.326 ms median checkout vs 118.5 ms cold (363×), with cgroup limits on CPU, memory, and process count so one session can't take down the rest.
- **Redis write-behind** — a 500-update burst in 0.24 ms and 98% fewer database writes. 383 tests, plus property-based fuzzing and Playwright E2E.

`TypeScript` `React` `Node.js` `Yjs` `Redis` `PostgreSQL` `Docker`

### [MagnusCI](https://github.com/AmanKashyapp07/MagnusCI) — CI that starts jobs when they're ready, not when the level ends

A self-hosted CI/CD engine: GitHub webhook in, pipeline stages out — each in a disposable container, with live log streaming.

- **Readiness-frontier DAG scheduling** — every job dispatches the moment its direct dependencies finish, instead of waiting for a whole level: **17.3% lower pipeline latency.**
- **1,363 jobs/sec** through BullMQ at concurrency 8, with heartbeat leases, stalled-job recovery, and 0.37 ms log fanout to 20 clients.
- **Isolation by default** — the Docker socket is never mounted into user containers, workspaces are ephemeral, and webhooks are verified with timing-safe HMAC (3 µs median).

`TypeScript` `Node.js` `BullMQ` `Redis` `PostgreSQL` `Docker`

## How I work

- **Benchmark it** — every headline number above comes from a measurement in the repo, with the conditions stated. If I can't measure it, I don't claim it.
- **Isolate it** — sandboxes, cgroup quotas, ephemeral workspaces, and fail-closed auth are defaults, not features.
- **Test it** — 667 tests across Token Optimiser and NexusIDE alone, including adversarial cases designed to break my own caching.

## Stack

| | |
| --- | --- |
| **Languages** | C++ · TypeScript · Python |
| **Backend** | Node.js · Express · FastAPI |
| **Data & messaging** | PostgreSQL · Redis · BullMQ · SQLite |
| **Infrastructure** | Docker · Linux · cgroups |
| **Frontend** | React |

LeetCode Knight (700+ solved) · Codeforces Specialist

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/aman-kashyap-6a9a40288/) · [amankashyap.cloud@gmail.com](mailto:amankashyap.cloud@gmail.com)

<sub>Benchmarks are from local runs documented in each repository (Apple M4, live Docker/Redis/Postgres where stated) — conditions and methodology are in the project READMEs.</sub>
