# Jorge Benjumea

**AI Solutions Architect · Hands-on Tech Lead** · Madrid, Spain · remote (CET)

I design and build practical AI systems, from agentic workflows and MCP integrations to retrieval-augmented generation and document intelligence. With 25+ years across software engineering, infrastructure and technical leadership, I connect architecture decisions to working software.

### Start here

New here? Run the first one: [install it](https://github.com/jorgitobg/public-sector-copilot#run-it-no-keys-no-network), then `python -m public_sector_copilot.demo` (no API keys).

- **[public-sector-copilot](https://github.com/jorgitobg/public-sector-copilot)** — integration demo: a scripted offline agent triages recorded public tenders, answers BOE questions with citations or abstains, and asks permission before saving a report.
- **[rag-agent-evals](https://github.com/jorgitobg/rag-agent-evals)** — RAG and agent evaluation harness over 11 public BOE documents: BM25 + dense retrieval with rank fusion and a reranker, a LangGraph agent that must cite or abstain, per-run budgets and Langfuse tracing. Offline results are deterministic and CI-checked; no real-LLM metrics are published.
- **[agent-harness](https://github.com/jorgitobg/agent-harness)** — typed tools, permissions, a budgeted agent loop and tracing; examples and evaluations use scripted models, so they are not model benchmarks.

### More projects

- **[open-tender-radar](https://github.com/jorgitobg/open-tender-radar)** — explains GO / REVIEW / NO_GO, rule by rule, for recorded TED and PLACSP tenders against a fictional company profile.
- **[sovereign-rag](https://github.com/jorgitobg/sovereign-rag)** — dependency-free baseline: extractive question answering over BOE documents with citations and abstention, no neural retrieval or LLM.
- **[mcp-toolbox](https://github.com/jorgitobg/mcp-toolbox)** — read-only BOE search and tender triage over stdio, using the official MCP SDK and a real client/server integration test.
- **[llm-gateway](https://github.com/jorgitobg/llm-gateway)** — bounded requests, ordered fallback, a circuit breaker and content-free logs. Its OpenAI-shaped chat endpoint is text-only: no tool calling, streaming or usage reporting.
- **[durable-outbox](https://github.com/jorgitobg/durable-outbox)** — a dependency-free SQLite job outbox: idempotent enqueue, leased claims, bounded retries and dead-lettering. Delivery is at-least-once, not exactly-once; the demo shows why consumers must handle duplicates.
- **[jobwatch](https://github.com/jorgitobg/jobwatch)** — watches public job-board APIs for new remote roles, with per-source baselines, atomic state and safe output. Includes an offline demo.

### Try it without API keys

After following each repository's installation instructions:

- [Copilot demo](https://github.com/jorgitobg/public-sector-copilot#run-it-no-keys-no-network): `python -m public_sector_copilot.demo --deny --primary-down` exercises operator refusal and provider fallback.
- [RAG evaluation](https://github.com/jorgitobg/sovereign-rag#evaluation): `python -m sovereign_rag.eval` reports retrieval, answer, citation and abstention results separately.
- [Outbox demo](https://github.com/jorgitobg/durable-outbox#reproduce-locally): `python -m durable_outbox.demo` exercises retries, lease recovery and duplicate delivery.

Built with AI assistance. I document specifications, trade-offs and reproducible failures rather than make unsupported benchmark claims.

### Technologies

Python · FastAPI · TypeScript · React · Angular · Node.js · PHP · Odoo · PostgreSQL · Docker · Kubernetes · Linux · Claude · Gemini · OpenAI · Ollama · MCP

[LinkedIn](https://www.linkedin.com/in/jbenjumea)
