# Aqsa Siddiqui

**Generative AI Engineer** · production LLM systems, RAG pipelines, multi-agent orchestration, and the evaluation harnesses that keep them honest.

Based in Lucknow, India · open to on-site, hybrid & remote · [aqsa-portfolio-mu.vercel.app](https://aqsa-portfolio-mu.vercel.app)

---

## What I actually do

I build LLM systems that are constrained to be truthful, and I measure them. Retrieval and statistics are deterministic code, the model is confined to the narrowest job that genuinely needs one, and a gate or a scoring harness decides whether its output is allowed through.

Two results that show the approach:

- **Canon** — an analytics agent where hallucinated metrics are unrepresentable: **2.5% silent-wrong answers vs 68.8%** for an LLM-writes-SQL baseline, and **0% under-refusal vs 72%**.
- **Warden** — red-teamed two models from different providers: prose prompt injections failed 0/3, but **data-channel attacks succeeded 3/3 on both**. Defenses have to track provenance, not detect instructions.

## Currently

**Machine Learning & Generative AI Engineer @ Fansify** · Jun 2025 – Present · Remote

- Built and evaluated production ML models with Python and scikit-learn, achieving **15%+ accuracy improvements** through advanced feature engineering and ensemble techniques.
- Architected and deployed Generative AI features into production ML pipelines, and designed REST APIs integrating LLM inference with model predictions — **reducing latency by 40%**.

## Selected work

| Project | What it is | Live |
|---|---|---|
| **[Canon](https://github.com/aqsa-svg/canon)** | Deterministic text-to-SQL analytics agent. The LLM fills a typed intent whose metric names come from a semantic layer, and a compiler writes the SQL. 80-question benchmark: 90.9% vs 32.7% execution accuracy, 2.5% vs 68.8% silent-wrong | — |
| **[Warden](https://github.com/aqsa-svg/Warden-MCP)** | Governed MCP gateway between an agent and its tools. Labels the provenance of everything entering context and denies or escalates tool calls fed by untrusted data. 257 tests, `mypy --strict` clean | — |
| **[Insurance Policy RAG](https://github.com/aqsa-svg/agentic-rag)** | Eval-first QA over Indian health-insurance wordings and IRDAI regulations (197 pages). The harness was built before the retriever; three abstention signals measured and reported, including the ones that failed | [demo](https://agentic-rag-irdai.onrender.com) |
| **[Production RAG Pipeline](https://github.com/aqsa-svg/rag-layer)** | Hybrid BM25 + dense retrieval with Reciprocal Rank Fusion, ONNX cross-encoder reranking, and a RAGAS evaluation layer. No framework — direct API calls | — |
| **[Self-Healing Multi-Agent System](https://github.com/aqsa-svg/multi_agent)** | Five LangGraph agents plan, pull from GitHub, run tests in Docker, review, then patch the failing code and loop back. Retry budget lives in the state schema, so it cannot spin forever; 30 tests run with no keys and no daemon | — |
| **[Job Copilot](https://github.com/aqsa-svg/job-copilot)** | Tailors your resume to a job description without inventing experience — it surfaces the gaps instead, and scores ATS-friendliness with transparent rules rather than an LLM | [API docs](https://job-copilot-api.vercel.app/docs) |
| **[ITC Guard](https://github.com/aqsa-svg/itc-guard)** | Reconciles an Indian business's purchase register against GSTR-2B to surface at-risk input tax credit — and states plainly what the data cannot decide. On a real portal export, all 262 of the portal's own figures agree with the parser; 100% match precision; 555 tests | [demo](https://itc-guard.vercel.app/) |

**Also built:** [Attune](https://github.com/aqsa-svg/attune) ([demo](https://attune-sigma-khaki.vercel.app)) · [Agent Memory](https://github.com/aqsa-svg/agent-memory) ([demo](https://agent-memory-beryl.vercel.app)) · [PocketCode](https://github.com/aqsa-svg/pocketcode-app) ([demo](https://pocketcode-zeta.vercel.app)) · [ConvoRAG](https://github.com/aqsa-svg/rag-chatbot) · [Stroke Risk Prediction](https://github.com/aqsa-svg/stroke-risk-prediction) · [SheetSense](https://github.com/aqsa-svg/SheetSense) · [Adaptive Persona Engine](https://github.com/aqsa-svg/persona-engine)

Every README reports what was actually measured, and marks what wasn't as `[TODO]` with instructions for measuring it.

## Stack

**Generative AI** — RAG (hybrid BM25 + dense, RRF, reranking) · LangGraph · LangChain · MCP · structured outputs · prompt engineering · Hugging Face

**Evaluation** — RAGAS · custom eval harnesses · refusal & silent-error metrics · red-teaming · regression test suites

**LLM & APIs** — Claude API · Gemini API · Groq API · Ollama · FastAPI · Flask · REST APIs

**Vector & data stores** — ChromaDB · Qdrant · PostgreSQL

**Machine learning** — scikit-learn · XGBoost · LightGBM · pandas · feature engineering · model evaluation

**Languages & frontend** — Python · SQL · TypeScript · JavaScript · Next.js · Streamlit

**Tooling** — Docker · Git · Vitest · Playwright · Power BI · Tableau

## Background

- **2025** — Data Science & Generative AI Certification, Top Mentor, India
- **2021–2024** — B.Tech, University of Lucknow

## Reach me

[Portfolio](https://aqsa-portfolio-mu.vercel.app) · [LinkedIn](https://www.linkedin.com/in/aqsa-siddiqui-619695249/) · [aqsasiddiqui3146@gmail.com](mailto:aqsasiddiqui3146@gmail.com)

Open to Generative AI and ML engineering roles.
