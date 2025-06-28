# AI-Deep-Research-Agent — Project Overview

**“🤖 Production-ready AI research assistant powered by Google Gemini 2.5 Pro.”**

Welcome to the AI-Deep-Research-Agent Wiki!  
This page explains **what the project is, why it exists, and how it is put together**—your 10-minute executive briefing before you dive into code, docs, or contributions.

---

## 1. Mission & Value Proposition

Modern language models are great at summarising text, yet **serious research still demands a disciplined, multi-step workflow**: gathering evidence, checking claims, citing sources, iterating on open questions, and packaging results in a reproducible format.

AI-Deep-Research-Agent automates that workflow so you can:

* Ask **a single natural-language question** and receive a **rigorously sourced, six-stage research report**.
* **Resume, refine, or fork** research sessions as projects evolve.
* Seamlessly **interact from the CLI, VS Code, Jupyter, or an HTTP API**.
* Deploy anywhere—from your laptop to serverless infra—while keeping control over keys, data, and privacy.

---

## 2. Key Features

| Category | Highlights |
| -------- | ---------- |
| 6-Stage Research Pipeline | Question Refinement → Search & Crawl → Evidence Extraction → Critical Appraisal → Synthesis → Presentation |
| Evidence-Based | Inline citations, reliability scoring, automatic de-duplication, anti-hallucination checks |
| Gemini 2.5 Pro Integration | Streaming responses, adaptive chunking, function calls for structured output |
| Session Management | JSON/Markdown artefacts, diffable history, CLI commands (`research run`, `research resume`, `research export`) |
| VS Code Extension | Sidebar chat, code lenses for in-file questions, progress panel, error diagnostics |
| Extensibility | Plugin hooks (`pre_stage`, `post_stage`), custom prompt templates, additional LLM back-ends |
| DevOps Ready | Dockerfile, GitHub Actions CI, optional Docker Compose with vector DB for RAG |
| Pythonic Core | 100 % type-annotated, pydantic config, asyncio for parallel scraping and LLM calls |

---

## 3. Architecture at a Glance

```
┌──────────────────────────────────┐
│  CLI / VS Code / API Endpoints   │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│   Session Manager (asyncio)      │
│  • creates run folder            │
│  • loads config & prompts        │
└────────────┬─────────────────────┘
             ▼
┌──────────────────────────────────┐
│  SIX-STAGE PIPELINE (Plug-in)    │
│  1. Refine Question              │
│  2. Search & Crawl               │
│  3. Extract Evidence             │
│  4. Appraise Sources             │
│  5. Synthesize Findings          │
│  6. Present Report               │
└────────────┬─────────────────────┘
             ▼
┌──────────────────────────────────┐
│  Output Artefacts                │
│  • report.md (human-readable)    │
│  • citations.json                │
│  • stage_logs/                   │
└──────────────────────────────────┘
```

Key internals:

* **`agent/core/runner.py`** — Orchestrates stage classes using an event bus.
* **`agent/prompts/*.jinja`** — Templated prompts with Jinja2, selected per stage.
* **`agent/providers/gemini.py`** — Thin wrapper around Google Generative AI SDK with auto-retry, streaming and quota guards.
* **`agent/evidence/`** — Pluggable fetchers (Requests, Playwright), parsers (BeautifulSoup, trafilatura), and citation normalisers.

---

## 4. Six-Stage Research Workflow

1. **Refine Question**  
   Gemini analyses the user’s query, clarifies ambiguities, and sets measurable objectives.

2. **Search & Crawl**  
   Parallel web + academic search (DuckDuckGo, arXiv, Semantic Scholar). Results cached locally.

3. **Evidence Extraction**  
   HTML/PDF → clean text → LLM summarisation. Stores source snippets with metadata.

4. **Critical Appraisal**  
   Each source scored for credibility (e.g., peer-reviewed, recency, journal impact).

5. **Synthesis**  
   Multi-document reasoning; contradictions highlighted; knowledge gaps flagged.

6. **Presentation**  
   Final Markdown or JSON report with sections, tables, and inline citations `[^1]`.

---

## 5. Typical Use Cases

* Literature reviews for academic papers or grant proposals  
* Competitive intelligence & market landscaping  
* Rapid due-diligence on emerging technologies  
* Summarising RFCs, standards, or large codebases for engineering onboarding  
* Generating teaching material backed by primary sources

---

## 6. Getting the Code

```bash
# clone repo
git clone https://github.com/lumensparkxy/ai-deep-research-agent
cd ai-deep-research-agent

# install (pipx, venv, or conda)
pip install -e .

# run a one-liner research session
research "What are the current SOTA methods for protein structure prediction?"
```

For a full walkthrough—including VS Code extension setup—see **Quick-Start Guide**.

---

## 7. Roadmap Snapshot

* 🔜 **Vector-DB powered Retrieval-Augmented Generation** (RAG) mode  
* 🔜 **Multi-LLM Fallback** (OpenAI, Anthropic) + cost optimiser  
* 🛠️ Improved **citation export** (BibTeX, CSL-JSON)  
* 🌐 Launch **community plug-in registry**

---

## 8. License & Governance

This project is distributed under the **Apache 2.0 license**.  
We welcome issues, discussions, and pull requests—please read `CONTRIBUTING.md` for coding standards and branch conventions.

---

*Happy researching!* 🚀