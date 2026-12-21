<div align="center">
  <a href="https://www.maadan.dev" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Yekeen Maadan — AI & Backend Engineer" src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://www.maadan.dev"><b>Portfolio</b></a> ·
  <a href="https://www.maadan.dev/resume"><b>Interactive Resume</b></a> ·
  <a href="https://www.maadan.dev/writing"><b>Writing</b></a> ·
  <a href="https://www.linkedin.com/in/abdulyekeenmaadan"><b>LinkedIn</b></a> ·
  <a href="https://x.com/maadan_dev"><b>X / Twitter</b></a> ·
  <a href="mailto:maadan.dev@gmail.com"><b>maadan.dev@gmail.com</b></a>
</p>

<p align="center">
  <a href="https://github.com/maadan-dev/ai-engineering-lab/actions/workflows/ci.yml">
    <img src="https://github.com/maadan-dev/ai-engineering-lab/actions/workflows/ci.yml/badge.svg" alt="Python Labs CI" />
  </a>
  <a href="https://github.com/maadan-dev/nextrole-ng/actions/workflows/go-ci.yml">
    <img src="https://github.com/maadan-dev/nextrole-ng/actions/workflows/go-ci.yml/badge.svg" alt="Go Backend CI" />
  </a>
  <a href="https://github.com/maadan-dev/python-project-series/actions/workflows/ci.yml">
    <img src="https://github.com/maadan-dev/python-project-series/actions/workflows/ci.yml/badge.svg" alt="Invoice API CI" />
  </a>
</p>

---

### Flagship Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/maadan-dev/ai-engineering-lab"><b>AI Engineering Lab &amp; Math Playground</b></a>
      <br />
      <sub><code>Python</code> · <code>NumPy</code> · <code>Pydantic</code> · <code>Pytest (30/30 CI)</code></sub>
      <p>
        First-principles AI engineering build track &amp; live client-side
        <a href="https://maadan-dev.github.io/ai-engineering-lab/playground.html">Math Playground</a>.
        Completed Lab 01 (vectorized cosine similarity, stable softmax, Log-Sum-Exp, scalar autograd DAG + XOR MLP) and Lab 02 (zero-framework Python ReAct agent, AST-safe calculator, JSON traces).
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/maadan-dev/company-policy-rag"><b>Company Policy RAG</b></a>
      <br />
      <sub><code>FastAPI</code> · <code>FastEmbed</code> · <code>Groq</code> · <code>93.3% Eval</code></sub>
      <p>
        Source-grounded RAG API with section-based Markdown chunking, local ONNX
        <code>BAAI/bge-small-en-v1.5</code> asymmetric embeddings, <code>top_k = 5 → 8</code> recall ablation, two-layer refusal enforcement, and post-generation verbatim citation verification (<code>14/15</code> passing, <code>0</code> hallucinations).
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/maadan-dev/nextrole-ng"><b>NextRole NG</b></a> ·
      <a href="https://www.maadan.dev/projects/nextrole-ng"><sub>Case Study ↗</sub></a>
      <br />
      <sub><code>Go net/http</code> · <code>Groq SSE</code> · <code>React/TS</code> · <code>~88% Go Cov</code></sub>
      <p>
        Nigerian job-market CV analysis &amp; optimization platform (<a href="https://nextroleng.tech">nextroleng.tech</a>).
        Modular Go backend with native PDF/DOCX extraction, two-stage deterministic <code>CVFacts</code> pipeline, 24h SHA-256 Supabase cache, and <code>-race</code> CI.
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/maadan-dev/python-project-series"><b>Python Project Series · Invoice API</b></a> ·
      <a href="https://invoice-api.maadan.dev/docs"><sub>API Docs ↗</sub></a>
      <br />
      <sub><code>FastAPI</code> · <code>SQLite</code> · <code>Pydantic</code> · <code>ReportLab</code></sub>
      <p>
        Five progressive Python builds culminating in a deployed Invoice REST API with relational integrity (<code>PRAGMA foreign_keys = ON</code>, <code>CHECK</code> constraints) and on-demand PDF streaming, alongside <a href="https://github.com/maadan-dev/python-dojo">Python Dojo</a> (80 drills).
      </p>
    </td>
  </tr>
</table>

<div align="center">
  <a href="https://maadan-dev.github.io/ai-engineering-lab/" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/lab-progress-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/lab-progress-light.svg" />
      <img alt="AI Engineering Lab 6-Stage Build Roadmap" src="./assets/lab-progress-dark.svg" width="100%" />
    </picture>
  </a>
</div>

---

### Selected Technical Writing

| Article | Focus |
| :--- | :--- |
| [**How I Stopped My CV Tool From Lying to Users**](https://www.maadan.dev/blog/hallucination-architecture) | Two-phase `CVFacts` extraction vs. generation to eliminate LLM hallucinations in NextRole NG |
| [**The Bug Wasn't Where I Was Looking**](https://www.maadan.dev/blog/the-bug-wasnt-where-i-was-looking) | ε–δ boundary thinking, explicit contracts, and inter-service failure gaps |
| [**How I Built a Client-Side Legal Document Generator**](https://www.maadan.dev/blog/client-side-pdf-generator) | Debugging 7 real `@react-pdf/renderer` & fontkit bugs (including Naira `₦` glyphs & ligatures) |
| [**Motivation Is a Bug. Peer Pressure Is the Fix.**](https://www.maadan.dev/blog/motivation-is-a-bug) | Learn2Earn 01Edu Piscine & environment-driven engineering discipline |

---

### Credentials & Stack

| Track | Highlights |
| :--- | :--- |
| **Education & Fellowship** | **B.Sc. Mathematics** (FUNAAB) · **Learn2Earn AI Engineering Fellowship — Cohort 2** (Lagos; selected from ~50k applicants, 100% Go/Unix Piscine completion, 85% checkpoint) |
| **Certifications** | **Hugging Face AI Agents Course Unit 1** (100%) · **Hugging Face LLM Course Unit 1** (100%) · **freeCodeCamp Python Developer** |
| **AI & LLM Systems** | RAG Architecture · Tool-Calling Agents · Embeddings & Cosine Retrieval · Structured Outputs · Evaluation Harnesses · Groq & Gemini APIs · NumPy |
| **Backend & Tooling** | Python · FastAPI · Go (`net/http`) · Pydantic · SQL / SQLite · Pytest · REST APIs · Supabase · TypeScript · React / Next.js · GitHub Actions |

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/maadan-dev/maadan-dev/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/maadan-dev/maadan-dev/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/maadan-dev/maadan-dev/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</div>
