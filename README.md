# ICN Consult v1.0.0

A self-hosted, research-grade web platform that reviews proposed plant names against the **International Code of Nomenclature for algae, fungi, and plants** (Madrid Code, 2025; Regnum Vegetabile 162).

Designed to run on a **4 GB / 2 vCPU Ubuntu 24.04 VPS** with **no local LLMs** — inference uses Gemini and DeepSeek cloud APIs only.

---

## What it does

1. The user picks one of **nine case types** (Effective Publication, Valid Publication, Publish a New Taxon, Find the Correct Name, Typification, Conservation/Rejection, Citing Authors, Algae/Fungi/Fossils/Hybrids, Other Inquiry).
2. A **Pydantic gate** enforces the minimum inputs the Code requires for that case type *before any LLM call*. Missing inputs return a 422 with the article-anchored explanation — no quota slot consumed.
3. **Stage 1**: The AI reads the **simplified flowcharts** for that case and produces a preliminary verdict with article citations.
4. **Stage 2**: A **deterministic article index** confirms every cited article exists, and a second LLM call cross-checks each claim against the verbatim Madrid Code text. Fabricated citations are caught before they reach the user. The system **abstains** if too many citations are disputed.
5. The verdict is presented in a fixed JSON structure (conclusion, verified citations, disputed citations, confidence, open questions).
6. **Follow-up chat** at the bottom of every case preserves memory for the lifetime of that case.

---

## Tech stack

| Layer | Choice |
|---|---|
| Web | FastAPI 0.115 + Jinja2 + HTMX (no SPA, no build step) |
| Auth | FastAPI-Users + bcrypt + signed cookies |
| DB | SQLite (WAL) + `sqlite-vec` + FTS5 — one file, one backup target |
| Embeddings | Gemini `gemini-embedding-001` (default) or `fastembed` BGE-small ONNX (fallback) |
| Retrieval | Hybrid BM25 + dense, fused with Reciprocal Rank Fusion |
| LLMs | Gemini 2.5 Flash and DeepSeek-Chat behind a single provider interface |
| Proxy | Nginx + Let's Encrypt |
| Process | systemd with `MemoryHigh=900M` |
| Backup | restic to Backblaze B2 (10 GB free tier) |

See `DEPLOYMENT.md` for the full step-by-step guide.

---

## Quickstart (local development)

```bash
# 1. Clone and enter
git clone https://github.com/Dinush-R/icn_consultant.git
cd icn_consultant

# 2. Create a virtual environment and install dependencies
python3.12 -m venv .venv
source .venv/bin/activate
pip install -U pip wheel
pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
# Edit .env — at minimum set APP_SECRET and GEMINI_API_KEY (or DEEPSEEK_API_KEY)

# 4. Place the three corpus files at data/corpus/
mkdir -p data/corpus
cp /path/to/ICN_Madrid_Code_2025_Complete.md data/corpus/
cp /path/to/ICN_Flowcharts_Master.md         data/corpus/
cp /path/to/ICN_Input_Checklists_Master.md   data/corpus/

# 5. Initialise the database and ingest the corpus
python -m scripts.init_db
python -m scripts.ingest_corpus

# 6. Create an admin user
python -m scripts.create_admin --email you@example.com --password 'choose-something'

# 7. Run the dev server
uvicorn app.main:app --reload
# Open http://localhost:8000
```

---

## Repository layout

```
icn_consult/
├── app/
│   ├── auth/            # FastAPI-Users wiring (manager, routers, models)
│   ├── case_types/      # The 9 case-type Pydantic schemas + registry
│   ├── llm/             # LLMProvider interface + Gemini, DeepSeek, MCP stub
│   ├── models/          # ORM models: Case, CaseMessage, Quota, ArticleIndex
│   ├── pipeline/        # orchestrator.py (Stage 1+2), memory.py, quota.py
│   ├── prompts/         # Versioned prompt templates (v1.0.0)
│   ├── rag/             # chunker, embedder, vector_store (sqlite-vec + FTS5)
│   ├── routers/         # FastAPI HTML routes
│   ├── templates/       # Jinja2 templates (HTMX-friendly)
│   ├── config.py        # Typed Settings (pydantic-settings)
│   ├── database.py      # Async SQLAlchemy + sqlite-vec extension loader
│   └── main.py          # FastAPI app entry point
├── static/              # CSS + bundled htmx.min.js (no CDN dep)
├── scripts/             # init_db, ingest_corpus, create_admin
├── deploy/              # systemd unit, nginx.conf, logrotate, backup.sh
├── tests/               # pytest smoke tests (no API keys required)
├── data/                # SQLite DB + corpus (gitignored)
├── DEPLOYMENT.md        # Step-by-step Hetzner CX22 deployment guide
├── requirements.txt
└── .env.example
```

---

## Quota & cost

- **3 cases per user per rolling 24 hours**, enforced server-side in SQLite before any LLM call.
- Typical case cost on **DeepSeek-Chat**: ≈ $0.003 (Stage 1 + Stage 2 + 5 follow-ups).
- Typical case cost on **Gemini 2.5 Flash**: ≈ $0.023.
- Even 3,000 cases/month stays under $10 on DeepSeek or $61 on Gemini Flash — both well below the €4.49/month Hetzner CX22.

---

## License & attribution

- ICN Consult itself is released under your chosen open-source license (we suggest MIT or Apache-2.0).
- **The Madrid Code text is CC BY-NC-ND 4.0** and **must not be redistributed** in a derivative format. See `DEPLOYMENT.md` § L for the ingestion-script pattern that keeps the public repo clean of IAPT-licensed content.
- Every verdict cites: *Turland, N.J. et al. (eds.) (2025). International Code of Nomenclature for algae, fungi, and plants (Madrid Code). Regnum Vegetabile 162. Chicago: University of Chicago Press.*

---

## Research-paper materials

- Pinned model IDs and `requirements.txt` for reproducibility.
- Prompt versioning (`PROMPT_VERSION` in `app/prompts/templates.py`).
- Suggested target venue: **Taxon** (IAPT) + paired **JOSS** submission.
- Suggested evaluation set: the 433 Madrid 2024 proposals (Turland & Wiersema, *Taxon* 73: 325–404, DOI 10.1002/tax.13114) with mail-vote and Congress-action verdicts as ground truth.
