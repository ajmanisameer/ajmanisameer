### Sameer Ajmani

Full-stack engineer, 6 years in startups. These days I build and ship production AI systems end to end: the retrieval, the evals, the cost and latency, the failure modes, not just the prompt.

I work with no DevOps or QA behind me, so I own the whole thing from architecture to deploy, and I measure before I ship.

**What I'm building**

- **EstateEngine**: a voice and WhatsApp AI agent for Dubai real-estate agencies. It works the buyer enquiries a team never got to across both channels, detects intent, qualifies each against the agency's checklist, answers only from an approved knowledge base, remembers each contact across calls, and books the real ones into agents' calendars. Compliance is enforced in code with a per-call audit trail, not the prompt.
- **Grounded tax RAG**: a retrieval system over US tax publications with a citation guardrail that refuses rather than invent a number, and a held-out eval scored on accuracy, latency, and cost.
- **A shared RAG engine** behind a finance-education academy and domain copilots for tax, Medicare, and Social Security. One retrieval engine, swap the corpus.

**Open source**

- [rag-grounding-mcp](https://github.com/ajmanisameer/rag-grounding-mcp): an MCP server for retrieval with a deterministic grounding gate that refuses to ship a number no source backs.
- [rag-eval-kit](https://github.com/ajmanisameer/rag-eval-kit): a grounding checker that flags figures no cited source supports, plus an eval harness with Wilson confidence intervals.
- [ai-portfolio](https://github.com/ajmanisameer/ai-portfolio): sanitized write-ups of the systems above, the architecture and the decisions behind them, each with a diagram.

**How I work**

Hybrid retrieval, evals with real ground truth, model and cost tradeoffs measured instead of guessed. I can defend every decision I ship.

**Stack**

TypeScript, Next.js, Node, React. PostgreSQL, Supabase (pgvector), MongoDB. Vercel, AWS. LLM integration, RAG, evals, prompt and context engineering.

[portfolio](https://ajmanisameer.github.io) · [LinkedIn](https://www.linkedin.com/in/sameerajmani)
