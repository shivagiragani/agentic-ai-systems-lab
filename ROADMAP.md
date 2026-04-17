# Roadmap

## Current Scope (v0.1.0)

- [x] Core enterprise operating contract and architecture docs
- [x] Agent skeletons (planner, executor, critic, memory)
- [x] Tooling interfaces (SQL/API/file/log/security)
- [x] RAG primitives (loader/chunker/embed/retrieve)
- [x] Baseline orchestration and state model
- [x] Starter evaluation and regression harness

## Near-Term (v0.2.x)

- [ ] Add robust SQL safety policy and allowlist
- [ ] Add configurable LLM providers and secret-based auth
- [ ] Add richer dataset-driven evaluator with weighted metrics
- [ ] Add API service mode with auth and request limits
- [ ] Add decision replay and trace export

## Mid-Term (v0.3.x)

- [ ] Introduce policy engine for tool execution constraints
- [ ] Add incident-oriented reliability test packs
- [ ] Add judge ensemble for answer quality and safety
- [ ] Add budget-aware planner constraints (latency + cost)

## Long-Term (v1.0)

- [ ] Multi-tenant execution model
- [ ] SSO/RBAC enforcement
- [ ] Advanced observability dashboards
- [ ] Production-grade deployment templates
