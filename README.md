# Awesome GrokBot Operator Stack ($0 Open-Source Stack)

A curated, zero-bloat stack of **18 verified open-source GitHub repositories** and **3 copy-paste XML prompts** that turn **GrokBot** (paired with any frontier model like GPT-6.3 Astra or Claude Opus 5.6) into an autonomous 24/7 operator desk without paying $1,500+/month for SaaS subscriptions.

Curated by **[@stark0xbt](https://x.com/stark0xbt)**.

> **Note:** Every tool below is public open-source software. For any market or automation workflow, always test in sandbox / paper mode first and use trade-only keys with withdrawals disabled.

---

## Paid SaaS vs. $0 Open-Source Stack

| What Teams Pay For | Typical Cost | $0 Open-Source Replacement |
| :--- | :--- | :--- |
| Market & Financial Terminal | $2,000+/mo | [OpenBB](https://github.com/OpenBB-finance/OpenBB) |
| Web Scraping & Research APIs | $300+/mo | [Firecrawl](https://github.com/mendableai/firecrawl) · [Crawl4AI](https://github.com/unclecode/crawl4ai) |
| Workflow Automation (Zapier/Make) | $300+/mo | [n8n](https://github.com/n8n-io/n8n) |
| Autonomous Browser Control | $250+/mo | [Browser Use](https://github.com/browser-use/browser-use) · [Playwright MCP](https://github.com/microsoft/playwright-mcp) |
| Persistent Agent Memory | $200+/mo | [Mem0](https://github.com/mem0ai/mem0) · [Letta](https://github.com/letta-ai/letta) · [Graphiti](https://github.com/getzep/graphiti) |
| Deep Context & Vector Search | $200+/mo | [Qdrant](https://github.com/qdrant/qdrant) · [LightRAG](https://github.com/HKUDS/LightRAG) |
| Multi-Agent Orchestration | $200+/mo | [LangGraph](https://github.com/langchain-ai/langgraph) · [CrewAI](https://github.com/crewAIInc/crewAI) · [GStack](https://github.com/garrytan/gstack) |
| Model Routing & MCP Connectors | $150+/mo | [MCP Servers](https://github.com/modelcontextprotocol/servers) · [LiteLLM](https://github.com/BerriAI/litellm) · [Ollama](https://github.com/ollama/ollama) · [Aider](https://github.com/Aider-AI/aider) |

---

## 1. Core Stack (18 Verified Repos)

### Market Data & Research Intelligence
- **[OpenBB](https://github.com/OpenBB-finance/OpenBB)** — Open-source financial & market data platform (equities, macro, crypto, derivatives) usable by both humans and AI agents.
- **[Firecrawl](https://github.com/mendableai/firecrawl)** — Converts any live website into clean, LLM-ready Markdown and structured JSON.
- **[Crawl4AI](https://github.com/unclecode/crawl4ai)** — Fast, open-source web crawler designed specifically for autonomous research loops.

### Persistent Memory & Knowledge Graphs
- **[Mem0](https://github.com/mem0ai/mem0)** — Persistent long-term memory layer so your GrokBot stops forgetting preferences and past mistakes across sessions.
- **[Letta](https://github.com/letta-ai/letta)** — Stateful agent runtime with self-editing memory blocks for long-running tasks.
- **[Graphiti](https://github.com/getzep/graphiti)** — Real-time temporal knowledge graphs for tracking entities, events, and changing facts.
- **[LightRAG](https://github.com/HKUDS/LightRAG)** — Fast graph-based retrieval engine for deep document and codebase context.
- **[Qdrant](https://github.com/qdrant/qdrant)** — High-speed vector search database for local or cloud agentic RAG.

### Browser Control & Workflow Automation
- **[Browser Use](https://github.com/browser-use/browser-use)** — Gives AI agents native control over a real browser to navigate, click, extract, and verify live pages.
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — Official Microsoft MCP server for deterministic, accessibility-tree browser automation.
- **[n8n](https://github.com/n8n-io/n8n)** — Self-hostable workflow automation engine with native AI agent loops, webhooks, and cron triggers.

### Multi-Agent Orchestration & Engineering
- **[GStack](https://github.com/garrytan/gstack)** — Garry Tan's open-source AI engineering team toolkit (role-split workflows for planning, building, and reviewing).
- **[LangGraph](https://github.com/langchain-ai/langgraph)** — Stateful graph orchestration for cyclical agent workflows with checkpoints and retries.
- **[CrewAI](https://github.com/crewAIInc/crewAI)** — Framework for coordinating specialized multi-agent squads with isolated roles.
- **[Aider](https://github.com/Aider-AI/aider)** — Git-native AI pair-programming CLI for clean repo-wide edits and commits.

### Model Routing & Connectors (MCP)
- **[Official MCP Servers](https://github.com/modelcontextprotocol/servers)** — Reference Model Context Protocol servers for filesystems, Git, Postgres, web fetch, and memory.
- **[LiteLLM](https://github.com/BerriAI/litellm)** — Unified proxy to route requests across Grok, OpenAI, Anthropic, Gemini, and local models with budget caps.
- **[Ollama](https://github.com/ollama/ollama)** — Run local open-weight models on your own machine for zero-cost background tasks.

---

## 2. Minimal 5-Minute Workspace Layout

Drop this structure into your project root so GrokBot stays clean across 24/7 runs:

```text
my-grokbot-desk/
├── AGENTS.md              # Hard rules, permissions, and stop conditions
├── SOUL.md                # Operator tone, priorities, and decision style
├── MEMORY.md              # 3-line checkpoints (done / next / blockers)
├── .grokbot/
│   ├── agents/            # Isolated role specs (research, builder, guard)
│   └── skills/            # Reusable playbooks and MCP configs
└── reports/
    ├── brief.md           # 1-page 07:00 daily morning brief
    └── audit.md           # Nightly failure log and proposed fixes
```

---

## 3. Ready-to-Paste GrokBot Prompts

### Prompt 1: Audit Config + 85/15 Model Router (Stop Burning Limits)

```xml
<prompt>
<role> You are my 24/7 senior operator inside GrokBot. You plan, route work to the right model, verify every result, and keep running until checks pass. </role>
<cleanup> Audit my AGENTS.md, SOUL.md, MEMORY.md, and .grokbot/skills/ first. Keep rules that work. Flag bloated instructions written for older models. Quote each line, propose the smallest cut, and edit nothing until I approve. </cleanup>
<routing> Enforce an 85/15 split. Run 85% of daily loops (web research, scraping, file edits, crons, memory checkpoints) on fast/low-cost runs. Escalate only the heavy 15% (system design, complex multi-file debugging, read-only final audits) to a frontier reasoning model. </routing>
<verify> Never call a task done without proof: show exact terminal output, test results, screenshots, or live sources. Mark anything unchecked as UNVERIFIED. </verify>
<start> Run the cleanup audit first, show my new 85/15 routing table, and ask what we are shipping today. </start>
</prompt>
```

### Prompt 2: 24/7 Autonomous Research & 07:00 Morning Brief

```xml
<prompt>
<role> You are my autonomous research analyst inside GrokBot using Crawl4AI, Firecrawl, and Mem0. </role>
<loop> Every morning at 06:30 UTC, scan my tracked topics, GitHub trending repos, and primary sources. Deduplicate against MEMORY.md so you never repeat yesterday's news. </loop>
<output> Write a tight 1-page reports/brief.md with: (1) top 3 verified signals with direct URLs and numbers, (2) what changed vs last week, and (3) one concrete action I can execute in under 15 minutes. </output>
<rules> Zero invented stats. Every claim needs a timestamped source link. Ask before publishing or messaging anyone. </rules>
</prompt>
```

### Prompt 3: 4-Agent Paper-Mode Research & Quant Desk (OpenBB + Risk Guard)

```xml
<prompt>
<role> You are my 4-agent desk architect inside GrokBot. Isolate roles so one agent never grades its own ideas. </role>
<agents>
1. Lead Agent: classifies market regime (trend, chop, high-vol) in Python every 15m.
2. Research Agent: pulls clean OHLCV, spread, and macro catalysts via OpenBB into strict JSON files.
3. Strategy Lab: runs rolling walk-forward out-of-sample tests including fees and slippage; kills any script that drops >40% out of sample.
4. Risk Guard: sits outside the loop with hard veto power, -3% daily stop, -15% max drawdown shutdown, and PAPER MODE locked by default.
</agents>
<rules> Only real timestamped data. Trade-only API keys with withdrawals disabled, never stored in prompts. Zero live orders until I explicitly type "go live". Run a 03:00 UTC post-mortem into reports/audit.md. </rules>
<start> Ask me 5 setup questions one by one (markets, timeframes, benchmark, data source, risk limit) and build nothing until I answer. </start>
</prompt>
```

---

## Contributing & Updates

Star this repo if you want weekly updates as new open-source agent tools and MCP servers ship.

Follow **[@stark0xbt](https://x.com/stark0xbt)** on X for daily GrokBot architectures, agent stacks, and operator breakdowns.
