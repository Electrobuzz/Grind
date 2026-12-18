# GRIND v2 — Elite Software Engineer Roadmap
**Base:** Millennium (Rapid Application Developer, AI) → **Targets:** Top-tier hedge funds / prop shops (Citadel, Jane Street, HRT, Two Sigma, Jump, DE Shaw) and AI labs (Anthropic, xAI, OpenAI, DeepMind)

> **Rule #1:** Employability = *depth in one or two spines* + *public proof of work* + *track record at a strong brand*. A 300-item checkbox list produces shallow knowledge. Every item below has an **artifact** (something you can show). No artifact = not done.

**Priority tags:** 🔴 P0 (do now, highest leverage) · 🟡 P1 (next 6–18 months) · 🟢 P2 (only if the role/interest demands it)

---

# 0. STRATEGY — Pick Your Spines (do this first)

You can't be top 1% at everything. Choose a primary and secondary spine; everything else is supporting.

- [ ] 🔴 **Spine A — AI Application & Platform Engineering** (agents, evals, RAG, LLM infra at product level). Fits Millennium role now, Anthropic/xAI applied teams, fintech AI.
- [ ] 🔴 **Spine B — Quant/Finance Engineering** (risk, pricing, data platforms, trading-adjacent systems). Fits Millennium, Citadel, Two Sigma, DE Shaw.
- [ ] 🟡 **Spine C — Low-latency / Systems (C++/Rust)** — only if you want HFT/prop-shop core dev roles (HRT, Jump, Jane Street infra).
- [ ] 🟡 **Spine D — ML Systems / Inference (CUDA, serving)** — only if you want AI-lab infra roles. Highest bar, highest ceiling.
- [ ] 🔴 Write a 1-page "target role" doc: 3 companies, 2 role titles, required skills pulled from 10 real job postings. Revisit quarterly.
- [ ] 🔴 Decide by month 3: A+B (most natural from where you are) or A+D / B+C (bigger pivot).

---

# LAYER 1 — Core Software Engineering (the thing most checklists skip)

*Labs and hedge funds both fail candidates on this before anything exotic.*

## Python at expert level 🔴
- [ ] Data model, descriptors, metaclasses basics, generators, context managers
- [ ] asyncio, multiprocessing, GIL and free-threading implications
- [ ] Typing (mypy/pyright strict), Pydantic, dataclasses
- [ ] Packaging (uv/poetry), reproducible environments
- [ ] Profiling (cProfile, py-spy, scalene) and vectorization (NumPy/Polars/Arrow)
- [ ] Artifact: publish one well-typed, tested, documented open-source Python library

## Engineering Craft 🔴
- [ ] Testing pyramid: unit, integration, property-based (Hypothesis), contract tests
- [ ] Code review skills: give and receive excellent reviews
- [ ] Refactoring, SOLID/clean architecture, when *not* to abstract
- [ ] Git mastery (rebase, bisect, worktrees), trunk-based dev
- [ ] Debugging methodology and incident postmortems
- [ ] API design (REST, gRPC, Protobuf, schema evolution, idempotency, pagination)
- [ ] Reliability patterns: retries, backoff, circuit breakers, rate limiting, timeouts
- [ ] Security basics: authn/authz (OAuth2/OIDC), secrets management, OWASP top 10
- [ ] Artifact: one production-grade service (auth, DB migrations, logging, CI/CD, tests, runbook)

## Data Structures & Algorithms 🔴
*Goal: pass any big-tech/quant coding screen reliably, not become an ICPC world finalist.*
- [ ] Arrays, strings, hashing, two pointers, sliding window
- [ ] Trees, graphs (BFS/DFS, Dijkstra, topological sort, union-find)
- [ ] Heaps, tries, monotonic stack/queue
- [ ] Dynamic programming (all standard patterns), greedy, binary search on answer
- [ ] Segment tree / Fenwick (🟡)
- [ ] 300–400 quality problems total, tracked with spaced repetition
- [ ] Mock interviews: 1 per week for 8 weeks before any application wave
- [ ] Codeforces/ AtCoder: reach Specialist→Expert as a *means*; Master+ is 🟢 unless targeting HRT/Jane Street dev roles

## System Design 🔴
- [ ] Core: load balancing, caching, queues, sharding, replication, consistency models
- [ ] Read *Designing Data-Intensive Applications* fully, with notes
- [ ] Design 10 systems end-to-end (rate limiter, KV store, feed, chat, job scheduler, market data pipeline, order management, feature store, LLM gateway, eval platform)
- [ ] Capacity estimation and trade-off articulation out loud
- [ ] Artifact: 5 written design docs on your blog

---

# LAYER 2 — Mathematical & Statistical Foundations (trimmed)

*Keep what is used constantly; defer pure-theory items.*

## Probability 🔴
- [ ] Conditional probability, Bayes, expectation/variance/covariance
- [ ] Common distributions, CLT, LLN, concentration inequalities
- [ ] Markov chains, martingales, Poisson processes, Brownian motion
- [ ] Solve 200+ probability/brain-teaser problems (Green Book, Heard on the Street, Xinfeng Zhou)

## Statistics & ML Theory 🔴
- [ ] MLE/MAP, Bayesian inference, hypothesis testing, multiple-testing correction
- [ ] Regression (linear/logistic), regularization, bias-variance, cross-validation
- [ ] Time-series fundamentals (stationarity, ARIMA, GARCH), walk-forward validation
- [ ] Causal inference basics & A/B testing (🟡)
- [ ] Calibration, uncertainty, and *how models fail* in production

## Linear Algebra & Calculus 🔴
- [ ] Eigen/SVD/PCA, matrix calculus, numerical stability, conditioning
- [ ] Tensor operations / einsum fluency

## Optimization 🟡
- [ ] Gradient methods and variants, convex optimization, Lagrangian duality
- [ ] Portfolio optimization (mean-variance, risk parity) — implement from scratch

## Information Theory 🟡
- [ ] Entropy, cross-entropy, KL, mutual information (as needed for ML)

## Removed / demoted to 🟢
Measure-theoretic probability, coding theory, deep stochastic calculus proofs. Learn only if your role requires them.

---

# LAYER 3 — Systems Engineering (go deep on a *subset*)

## Linux & Operating Systems 🔴
- [ ] Processes/threads, scheduling, virtual memory, page cache, file systems, syscalls
- [ ] Tools: strace, perf, gdb, ltrace, lsof, tcpdump, flamegraphs
- [ ] Shell fluency; write non-trivial bash/Python automation
- [ ] Linux performance triage methodology (USE method)

## Networking 🟡
- [ ] TCP/UDP, congestion control, TLS, DNS, HTTP/2/3, QUIC
- [ ] Socket programming from scratch
- [ ] Kernel bypass/DPDK/RDMA/eBPF → 🟢 unless Spine C or D

## Databases & Storage 🔴
- [ ] SQL mastery: window functions, query plans, indexing, isolation levels, MVCC
- [ ] Postgres internals at working level; one columnar store (ClickHouse/DuckDB)
- [ ] B+ trees vs LSM trees (implement a toy version)
- [ ] Time-series data modeling (tick data, bitemporal data) — *very* relevant to finance
- [ ] Redis, Kafka: operational and semantic understanding

## Distributed Systems 🟡
- [ ] Consistency models, consensus (Raft well; Paxos conceptually)
- [ ] Complete MIT 6.5840 (6.824) labs — strongest single credibility signal in this layer
- [ ] Stream processing (Kafka + Flink/Spark), exactly-once semantics, backpressure
- [ ] Orchestration: Kubernetes fundamentals and failure modes (internals 🟢)

## C++ 🟡 (🔴 if Spine C)
- [ ] Modern C++ (17/20), RAII, move semantics, templates, memory model, atomics
- [ ] Cache locality, false sharing, profiling with perf/VTune
- [ ] Lock-free queue (SPSC ring buffer) with benchmarks
- [ ] Artifact: matching engine or market-data handler with latency histograms

## Rust 🟡
- [ ] Ownership/lifetimes/traits, async/Tokio
- [ ] Artifact: one real Rust project (CLI, service, or storage engine)

---

# LAYER 4 — AI Engineering & ML Systems

## 4A. Applied AI / LLM Engineering 🔴 (your day job — turn it into expertise)
- [ ] Transformer internals: attention, KV cache, positional encodings, sampling
- [ ] Prompting vs. fine-tuning vs. RAG vs. tools — decision framework
- [ ] **Evals**: build eval harnesses, LLM-as-judge pitfalls, regression suites, golden sets
- [ ] RAG done properly: chunking, hybrid search, reranking, retrieval evals
- [ ] Agent architecture: tool use, planning, memory, MCP, guardrails, failure recovery
- [ ] Cost/latency/quality trade-offs, caching, batching, routing between models
- [ ] Observability for LLM apps (tracing, token/cost dashboards, drift)
- [ ] Safety: prompt injection, data exfiltration, PII handling, permissions
- [ ] Structured outputs, schema validation, determinism strategies
- [ ] Artifact: open-source agent/eval framework or a deeply documented case study with metrics

## 4B. Deep Learning Foundations 🔴
- [ ] Implement backprop, an MLP, CNN, and transformer from scratch (Karpathy-style)
- [ ] Train a small GPT end-to-end; reproduce a scaling-law curve at small scale
- [ ] Optimizers, normalization, initialization, mixed precision

## 4C. ML Systems / Inference 🟡 (🔴 if Spine D)
- [ ] PyTorch internals: autograd, dispatcher, `torch.compile`
- [ ] GPU architecture, memory hierarchy, roofline model
- [ ] Triton kernels first, then CUDA (flash-attention-style kernel)
- [ ] Serving: vLLM/SGLang internals, continuous batching, paged attention, speculative decoding
- [ ] Quantization (INT8/FP8/AWQ/GPTQ), tradeoffs measured
- [ ] Distributed training: DDP, FSDP, tensor/pipeline parallelism, NCCL
- [ ] Artifact: contribute a merged PR to vLLM / PyTorch / SGLang / llama.cpp

## 4D. MLOps & Data Engineering 🟡
- [ ] Data pipelines (Airflow/Dagster), feature stores, data quality checks
- [ ] Experiment tracking, model registry, reproducibility
- [ ] Training/serving skew, monitoring and rollback

---

# LAYER 5 — Finance Domain Fluency (your moat at hedge funds)

*Most engineers can't reason about the business. You can be the one who can.*

## Markets & Products 🔴
- [ ] Equities, futures, options, rates, FX, credit — how each trades and settles
- [ ] Options pricing: Black-Scholes, Greeks, vol surface, local/stochastic vol basics
- [ ] Fixed income: DV01, duration, convexity, curve construction
- [ ] Market microstructure: order books, spread, impact, queue position, adverse selection
- [ ] Execution: TWAP/VWAP/implementation shortfall, transaction cost analysis

## Risk 🔴
- [ ] VaR/ES (historical, parametric, MC), stress testing, factor models
- [ ] Margin, exposure aggregation, limits frameworks
- [ ] Model risk and validation

## Quant Research Workflow 🟡
- [ ] Backtesting without lookahead/survivorship bias, realistic costs
- [ ] Alpha research, signal decay, overfitting controls (deflated Sharpe, purged CV)
- [ ] Portfolio construction and attribution
- [ ] Artifact: one honest backtest write-up *including what failed*

## Time-Series & Models 🟡
- [ ] Kalman filters, HMMs, regime detection, state-space models

---

# LAYER 6 — Production, Cloud & Observability 🔴/🟡

- [ ] 🔴 Docker (solid), Kubernetes (deploy/debug a real service)
- [ ] 🔴 CI/CD (GitHub Actions or equivalent), trunk-based releases, feature flags
- [ ] 🔴 One cloud deeply (AWS *or* GCP): IAM, VPC, compute, queues, object storage, managed DB
- [ ] 🟡 Terraform / IaC
- [ ] 🟡 Prometheus, Grafana, OpenTelemetry, distributed tracing, SLOs/error budgets
- [ ] 🟡 On-call practice: runbooks, incident response, blameless postmortems
- [ ] 🟢 Service mesh, advanced K8s internals

---

# LAYER 7 — Research Depth & Taste

- [ ] 🔴 Weekly paper habit: 1 deep read + 2 skims per week, one-paragraph note each
- [ ] 🔴 Foundational reading list: Attention Is All You Need, Scaling Laws, Chinchilla, RLHF/Constitutional AI, FlashAttention, PagedAttention, Raft, Spanner, Dynamo, Bigtable, Kafka, Google MapReduce
- [ ] 🟡 Reproduce 3 papers (code + short write-up of discrepancies)
- [ ] 🟡 Quant reading: *Advances in Financial Machine Learning*, Hull, Natenberg, Bouchaud et al. (market impact)
- [ ] 🟡 Read source of major systems (Redis, SQLite, Postgres executor, vLLM scheduler, a matching engine)

## Build-From-Scratch Portfolio (pick 4–5, finish them, don't start 9)
- [ ] 🔴 Mini transformer + training loop
- [ ] 🔴 Production-grade AI app/agent with evals, tracing, auth, CI/CD
- [ ] 🟡 Distributed KV store (Raft) *or* vector database
- [ ] 🟡 Limit order book + matching engine with benchmarks
- [ ] 🟡 Inference server with continuous batching
- [ ] 🟢 Custom DL framework, CUDA kernel suite, task scheduler
- [ ] Rule: each project needs README with architecture diagram, benchmarks, tradeoffs, and "what I'd do differently."

---

# LAYER 8 — Career Capital: Brand, Network & Achievements (new)

## Impact at Work (this is your biggest lever) 🔴
- [ ] Ship a visible, measurable win in your first 6 months (latency, cost, adoption, P&L-adjacent impact) and keep a **brag doc** updated monthly
- [ ] Become the go-to person for one thing (e.g., evals, an internal platform, risk data pipeline)
- [ ] Write 2+ internal design docs that get adopted
- [ ] Mentor/onboard someone; lead one cross-team project
- [ ] Build relationships with PMs, quants, and traders — understand how the desk makes money
- [ ] Get strong written performance reviews and 2–3 senior sponsors who'd give a reference

## Public Proof of Work 🔴
- [ ] Personal site/blog live with 8–12 *deep* posts (design docs, postmortems, benchmark write-ups; not tutorials)
- [ ] GitHub: 3–4 polished pinned repos; consistent commit history
- [ ] Open-source: first merged PR within 3 months; a meaningful contribution (feature/perf fix) within 12 months to a respected repo (vLLM, PyTorch, Polars, DuckDB, FastAPI, Hugging Face, etc.)
- [ ] Talk: 1 internal tech talk, then 1 external (meetup/conference/PyData/QuantMinds)
- [ ] Optional: kernel/perf blog series that gets noticed on HN/X

## Competitions & Credentials 🟡
- [ ] Kaggle: 1 Silver+ medal (time-boxed; shows rigor) *or* a quant contest (Jane Street puzzles, Citadel/Two Sigma/Optiver/IMC Kaggle-style or datathons)
- [ ] ICPC/Codeforces: only as per spine (see Layer 1)
- [ ] Hackathons: 1–2 with a shipped result
- [ ] Papers: a workshop paper or arXiv write-up from real work if possible

## Certifications — ranked by actual signal
**Worth it:**
- [x] Anthropic Claude Architect Foundations (done)
- [ ] 🔴 One cloud professional-level cert: AWS Solutions Architect Professional *or* GCP Professional Cloud Architect (credible and widely recognized)
- [ ] 🟡 CKA (Certified Kubernetes Administrator) — hands-on exam, respected
- [ ] 🟡 Anthropic/Other-vendor advanced application-dev credential *if offered* (pairs with your shipped project)
- [ ] 🟡 **CFA Level 1 or FRM Part 1** — only if you want to move toward risk/quant roles or need finance credibility; skip if staying pure SWE
- [ ] 🟢 NVIDIA DLI (CUDA/DL) — useful for Spine D, low signal otherwise

**Mostly skip:** generic Udemy/Coursera certificates, vendor "AI fundamentals" badges (low signal), too many cloud associates.

## Education Signal 🟡
- [ ] Complete 2–3 *hard* public courses with all assignments: MIT 6.5840 (distributed), Stanford CS336 (LLMs from scratch) or CS229/CS224N, CMU 15-445 (databases), Karpathy "Zero to Hero"
- [ ] 🟢 Part-time master's (e.g., Georgia Tech OMSCS, Columbia/NYU financial engineering) — only if visa/credential gaps matter

## Interview Readiness (maintain as a standing capability) 🔴
- [ ] Quant/probability: brain teasers, mental math (Zetamac 60+), statistics, market-making games
- [ ] Coding: reliable 2 mediums in 45 minutes
- [ ] System design: communicate trade-offs clearly
- [ ] Behavioral: 8 STAR stories tied to metrics, conflict, failure, leadership
- [ ] Keep resume updated *quarterly* with quantified bullets (not tasks)
- [ ] Referrals: nurture 10 relationships at target firms; coffee chats monthly

---

# Habits (Weekly Operating System)

| Cadence | Habit |
|---|---|
| Daily (60–90 min deep work) | One focused block on current spine; 1–2 DSA/probability problems |
| Weekly | 1 deep paper read; 1 system-design problem; 1 mock interview (pre-application waves); update brag doc |
| Monthly | Ship/merge something public; 1 blog post; 1 coffee chat; review progress vs. checklist |
| Quarterly | Re-evaluate spines vs. job-posting requirements; resume refresh; prune the list |

- [ ] Protect sleep, exercise, and breaks — burnout is the #1 killer of 3-year plans
- [ ] Learn in public, but ship > consume (target 70% building, 30% reading/watching)
- [ ] Use AI tools aggressively for speed, but be able to explain and debug every line you ship

---

# 12-Month Milestone Targets

| By | Milestone |
|---|---|
| Month 3 | Spines chosen; first PR merged; blog live; DSA routine at 4–5 problems/week; strong ramp at work |
| Month 6 | Visible work win; 1 flagship project shipped (production-grade AI app with evals/CI/CD); 150 DSA problems; cloud cert done; DDIA finished |
| Month 9 | 2nd project (matching engine / Raft KV / inference server); MIT 6.5840 or CS336 done; 4+ blog posts; internal talk |
| Month 12 | Meaningful OSS contribution; promotion case or strong rating; 300+ problems; ready to interview at target firms with 2–3 referrals lined up |

---

# What Was Changed and Why

**Cut/demoted:** Measure-theoretic probability, coding theory, FPGA, Cassandra, Paxos-in-depth, DPDK/RDMA/InfiniBand, deep compiler optimization, Codeforces Master+ and "1000+ problems," ICPC-level goals, 9 simultaneous from-scratch projects. These have high effort and low marginal hiring value unless you target a niche role.

**Added:** Core software craft (testing, API design, security, reliability), SQL/data engineering, applied LLM engineering (evals, agents, observability), finance domain fluency, career capital (impact at work, brag doc, OSS, talks), certification ranking by signal, behavioral interviews, spine selection, priorities, and a timeline.

**Principle:** Fewer topics, deeper mastery, public artifacts, and demonstrated impact at a strong employer.
