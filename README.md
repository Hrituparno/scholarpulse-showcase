<div align="center">

<img src="icon.svg" width="64" height="64" alt="ScholarPulse logo" />

# ScholarPulse

**Turn a research question into a literature review, with no cloud AI.**

ScholarPulse searches arXiv, pulls each paper's objective, method, results and
limitations out of its abstract, and proposes new research directions. A local
LLM (Ollama) writes the report, or a built-in NLP engine does when no model is available.

[![Live demo](https://img.shields.io/badge/Live%20demo-scholarpulse--dun.vercel.app-7c6cff?style=for-the-badge&logo=vercel&logoColor=white)](https://scholarpulse-dun.vercel.app)

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django)](https://www.djangoproject.com/)
[![Ollama](https://img.shields.io/badge/Local%20AI-Ollama-black)](https://ollama.com/)

**Live demo:** [scholarpulse-dun.vercel.app](https://scholarpulse-dun.vercel.app) (the free backend sleeps when idle, so the first search can take about a minute to start) · [How it works](#-how-it-works) · [Tech stack](#-tech-stack)

<img src="screenshots/landing.jpg" alt="ScholarPulse landing page with a search box over a violet and ember gradient" width="100%" />

</div>

---

## ✨ Features

- 💬 **Answer first, with citations**: a short answer to your question where every finding links to its paper as [1], [2]…, followed by the numbered sources
- ❓ **Ask about the papers**: follow-up questions answered from the retrieved abstracts, each answer citing the sentence it comes from, plus suggested related searches
- 🔍 **Precise paper search**: searches arXiv for your question's key phrases (e.g. "medical image segmentation", not seven loose words), keeps only close matches (10 by default, up to 25) and shows exactly what it searched for. Put a phrase in `"quotes"` to require it, write `-word` to leave a topic out, and add a year filter if you like
- 📊 **Compare and sort**: a side-by-side table of every paper's objective, method, results and limitations; sort by relevance, newest or most cited (citation counts from Semantic Scholar)
- 📚 **Cite**: export references as BibTeX or RIS for Overleaf, Zotero or Mendeley, and the comparison table as CSV
- 🧾 **Grounded findings**: each paper's objective, method, results and limitations are sentences taken from its own abstract, so nothing is invented
- 🧠 **Local AI, no API keys**: when ScholarPulse runs on a computer with Ollama, a local model through [Ollama](https://ollama.com) writes the answer, ideas and report, and your questions never leave your computer. The live demo uses the Classic NLP engine, since a language model doesn't fit the free server
- 📚 **Classic NLP fallback**: TF-IDF ranking, phrase extraction and topic analysis with scikit-learn, used automatically when no model is available (for example on free hosting)
- 💡 **Research ideas** built from method combinations, the papers' stated limitations, transfer to other domains, and benchmarks
- ⏱️ **Live progress**: searches run as background jobs with a 4-step tracker and a Stop button
- 📂 **Library**: every run is saved and has its own link; reopen, share or export it (Markdown, JSON, text)
- 📱 **Responsive web app** in Next.js, TypeScript and Tailwind, with keyboard and screen-reader support
- 💤 **Free-hosting friendly**: explains and waits while a sleeping free server wakes up

---

## 🧭 How it works

```mermaid
flowchart TB
    W["Next.js web app<br/>(Vercel)"] -- "submit question, poll progress" --> A["Django REST API<br/>(Render)"]
    A --> Q[Background job]
    Q --> S
    subgraph Pipeline [Research pipeline]
        direction LR
        S[1. Search arXiv] --> R[2. Extract findings<br/>from abstracts] --> I[3. Propose ideas] --> P[4. Write report]
    end
    I -. "Local AI" .-> O[(Ollama)]
    I -. "no model" .-> C[(Classic NLP)]
    P --> D[(PostgreSQL<br/>on Neon)]
```

1. **Search**: your question becomes an arXiv query (optionally filtered by year).
2. **Read**: for every abstract, cue-phrase analysis picks the sentence that states the objective, the method, the results and the limitations, and spots tools, methods and the application domain.
3. **Propose**: the local model suggests research ideas from the papers. Without a model, ideas come from combining the papers' methods, their stated limitations, domain transfer, and a benchmark proposal.
4. **Write**: an introduction, open problems and a conclusion, ready to export.

| Engine | Writes ideas and report | Runs on | Speed |
|---|---|---|---|
| 🧠 **Local AI** (Ollama) | A language model such as Llama 3.2 or Qwen 2.5 | Your computer, or a server with ~8 GB RAM | 1–3 min per search on a CPU |
| 📚 **Classic NLP** | Extractive and template-based, no model | Anywhere, including a 512 MB free server | A few seconds |

`auto` (the default) uses Local AI when Ollama is reachable and falls back to Classic NLP otherwise. You can also pick the engine for each search in the app.

---

## 🧱 Tech stack

| Layer | Technologies |
|---|---|
| Web app | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Vitest |
| API | Django, Django REST Framework, Gunicorn, WhiteNoise, in-process background worker |
| AI | Ollama (local LLM over HTTP), scikit-learn (TF-IDF, phrase extraction), arXiv API |
| Data | PostgreSQL (Neon) in production, SQLite locally |
| Quality | pytest (offline, SQLite and PostgreSQL), Vitest, ruff, ESLint, GitHub Actions |

<details>
<summary>📊 API endpoints</summary>

| Method | Path | Notes |
|---|---|---|
| GET | `/api/health/` | Status, the active AI engine, and whether the Web mode is available |
| POST | `/api/research/submit/` | `{"query", "mode", "year_filter", "engine", "max_papers"}` → `202` with `task_id` (`200` with an earlier result when the same question was answered recently). `max_papers` is 3–25, default 10; the query may use `"exact phrase"` and `-word` |
| GET | `/api/research/status/{id}/` | Progress (0–100) and current step |
| GET | `/api/research/result/{id}/` | Answer with `[n]` citations, follow-up questions, papers (with year, arXiv id and citation counts), ideas, report sections, engine, and `search` (the phrases searched for) |
| POST | `/api/research/cancel/{id}/` | Stops a queued or running search |
| POST | `/api/research/ask/{id}/` | `{"question"}` → an answer from that run's abstracts with `[n]` citations |
| GET | `/api/research/list/?limit=30` | Recent runs |
| GET | `/api/research/stats/` | Totals |
</details>

---

## 🧪 Quality

- **188 automated tests**: 164 for the API and research pipeline (pytest, run on SQLite and PostgreSQL 16) and 24 for the web app (Vitest), all offline with the local model, arXiv and Semantic Scholar simulated
- **Continuous integration** on GitHub Actions for every push: linting (ruff, ESLint), strict TypeScript, Django deploy and migration checks, tests on Python 3.11 and 3.12 and PostgreSQL, and a production build
- **End-to-end browser checks** of the whole journey: search, live progress, cited answer, follow-up questions, comparison table, exports, library, and phone layout

---

## 🧩 Design decisions

- **No cloud AI.** Using a local model through Ollama keeps queries private and costs nothing. Classic NLP keeps the app useful where no model can run.
- **Extract, don't generate, the facts.** Per-paper fields are sentences copied from the abstract, so the most citable part of the output can't be hallucinated. The model is only used for synthesis.
- **Background jobs plus polling.** A local model can take minutes, longer than an HTTP request should wait. Jobs report real progress, can be cancelled, and are marked interrupted if the server restarts.
- **Built for free hosting.** Postgres via `DATABASE_URL` survives Render's disk wipes, and the UI explains cold starts instead of failing.
- **Security basics.** Debug off by default, a required secret key, rate limits, CORS restricted to known frontends, no tracebacks in API responses, and no raw HTML rendering of paper text.

---

## 🗺️ Roadmap

- Stream the local model's output token by token
- A dedicated job queue (e.g. RQ) for multiple workers
- Sign-in so each user has a private library
- More sources (Semantic Scholar, PubMed) and PDF full-text reading

---

## 🔒 Source code

This repository showcases the project; the source code is private. If you're a recruiter or interviewer and would like a walkthrough or access to the code, please [get in touch](https://github.com/Hrituparno).

---

## 👤 Author

Built by **[Hrituparno](https://github.com/Hrituparno)**.

## 📝 License

Copyright © Hrituparno. All rights reserved.
