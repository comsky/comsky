# Hi, I'm Remy (comsky) 👋

Systems / Platform / Full-Stack Engineer at [@dtonic](https://github.com/dtonic)

I build data platforms end-to-end, from product code to production infrastructure,
and make tools for working with coding agents.

## Featured

**[remy-skill-recipes](https://github.com/comsky/remy-skill-recipes)**: SKILL.md recipes for
coding agents, covering code review, commits and PRs, docs, research, and parallel sessions.

    npx skills add comsky/remy-skill-recipes

## Upstream patches

Occasional fixes to projects I use:

- Run all DeltaLake kernel engines on one shared thread pool, so threads no longer grow with the number of tables ([ClickHouse#143007](https://github.com/ClickHouse/ClickHouse/pull/143007))
- Let FFI engines share one task executor instead of keeping a thread each ([delta-kernel-rs#4251](https://github.com/delta-io/delta-kernel-rs/pull/4251))
- Fix a CPU backend crash with encoder-only models ([vllm#24348](https://github.com/vllm-project/vllm/pull/24348))

## What I work on

- Data platforms, backend systems & APIs
- Cloud & Kubernetes platforms, IaC and CI/CD
- React-based web applications
- Observability & reliability engineering

## Tech

TypeScript · React · Node.js · Python · FastAPI · Rust  
Kubernetes · Docker · Terraform · AWS  
PostgreSQL · MongoDB
