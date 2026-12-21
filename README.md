# Yekeen Maadan

**AI & Backend Engineer** · **B.Sc. Mathematics (FUNAAB)** · **AI Engineering Fellow at Learn2Earn (Talent Nation), Lagos**

I build reliable LLM pipelines, retrieval & evaluation systems, and backend APIs in Python and Go — grounded in first-principles mathematics and verified with automated tests.

## Featured AI & Backend Engineering

### [AI Engineering Lab & Math Playground](https://github.com/maadan-dev/ai-engineering-lab)
Hands-on AI engineering build repository, 68-problem DSA gym, and live client-side [Math for AI Playground](https://maadan-dev.github.io/ai-engineering-lab/playground.html) (30/30 offline `pytest` passing in CI).

- **Lab 01 — Math & Autograd from Scratch:** Vectorized NumPy cosine similarity, numerically stable softmax, Log-Sum-Exp cross-entropy, scalar autograd DAG (`Value`), and a vanilla-SGD XOR MLP verified against finite differences.
- **Lab 02 — Zero-Framework Tool-Calling Agent:** Pure-Python ReAct loop with Pydantic tool schemas, AST-safe calculator (no `eval()`), structured error recovery, `max_steps` guardrails, JSON execution traces, and live Groq CLI support.
- **Next Up:** Hybrid RAG (BM25 + dense RRF + cross-encoder reranker + Recall@k/MRR evals), PyTorch + MLflow, Mini-GPT, and LoRA fine-tuning.

### [Company Policy RAG](https://github.com/maadan-dev/company-policy-rag)
Source-grounded FastAPI Retrieval-Augmented Generation service answering company policy questions with verifiable `doc_id#section` citations.

- Section-based Markdown chunking, local ONNX `BAAI/bge-small-en-v1.5` asymmetric embeddings (`FastEmbed`), and exact cosine retrieval (`top_k = 8` after `top_k = 5 → 8` recall ablation).
- Two-layer refusal enforcement + post-generation verbatim quote verification (`app/validation.py`) with strict JSON schema outputs (`temperature = 0`).
- **14/15 (93.3%)** fully correct across answerable & refusal benchmarks in `results.csv` with **0** hallucinated answers and documented cross-document failure analysis.

### [NextRole NG](https://github.com/maadan-dev/nextrole-ng) · [Case Study](https://www.maadan.dev/projects/nextrole-ng)
AI-powered CV analysis and optimization platform tailored for the Nigerian job market ([live app](https://nextroleng.tech)).

- Modular Go `net/http` backend with native PDF/DOCX extraction, SSE streaming, 24h SHA-256 Supabase caching, and a two-stage deterministic Groq pipeline (`CVFacts` extraction → grounded generation).
- ~88% Go test coverage with GitHub Actions CI (`-race`, `go vet`, `gofmt`).

### [Python Project Series — Invoice REST API](https://github.com/maadan-dev/python-project-series)
Five progressively built Python applications culminating in a deployed FastAPI + SQLite Invoice REST API ([API Docs](https://invoice-api.maadan.dev/docs)) with relational constraints (`PRAGMA foreign_keys = ON`, `CHECK`) and on-demand ReportLab PDF streaming.

### [Python Dojo](https://github.com/maadan-dev/python-dojo)
Deliberate practice repository with 80 exercises across recursion, Big O complexity, hashing, and decorators — complete with specs, test suites, and complexity explanations.

## Credentials & Foundation

- **Hugging Face AI Agents Course — Unit 1: Fundamentals of Agents** (100%, Dec 2026)
- **Hugging Face LLM Course — Unit 1: Fundamentals of LLMs** (100%, Dec 2026)
- **Learn2Earn AI Engineering Fellowship — Cohort 2** (Selected from ~50k applicants; 100% Go/Unix Piscine quest completion, 85% final checkpoint)
- **B.Sc. Mathematics** — Federal University of Agriculture, Abeokuta (FUNAAB)
- **Python Developer Certification** — freeCodeCamp

## Cohort Contributions

- Contributed test cases, starter stubs, and specifications to weekly cohort Python drills.
- Reviewed peers' pull requests and facilitated a cohort teaching session on Python closures & decorators.
- Built study trackers and learning tools adopted by fellow cohort members.

## Tech Stack

- **AI & LLM Systems:** RAG Architecture · Tool-Calling Agents · Embeddings & Cosine Retrieval · Structured Outputs · Evaluation Harnesses · Groq & Gemini APIs · NumPy
- **Backend & Data:** Python · FastAPI · Go (`net/http`) · Pydantic · SQL / SQLite · Pytest · REST APIs · Supabase
- **Frontend & Tooling:** TypeScript · React / Next.js · Git & GitHub Actions · Shopify Admin GraphQL

## Connect

- Portfolio & Writing: [maadan.dev](https://www.maadan.dev) · [Resume](https://www.maadan.dev/resume)
- LinkedIn: [Abdulyekeen Maadan](https://www.linkedin.com/in/abdulyekeenmaadan)
- X / Twitter: [@maadan_dev](https://x.com/maadan_dev)
- Email: maadan.dev@gmail.com
