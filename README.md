# [MUG Seoul x GDG Korea] Local RAG Prototyping in a Day

This community event, co-hosted by MongoDB User Group (MUG) Seoul and Google Developer Groups (GDG) Korea, is a hands-on session where both ecosystems come together to explore how their technologies connect and complement each other.

This is a hands-on session for developers who want to quickly prototype a RAG system in a local environment before moving to cloud deployment. Using Gemma 4, voyage-4-nano embeddings, and MongoDB, we'll build a fully local RAG pipeline from start to finish.

Registration: https://www.meetup.com/mongodb-usergroup-seoul/events/314765122/

Last verified: 2026-05-17

---

## Session Overview

| Session | Topic | Prerequisites | Hands-on Lab |
|---|---|---|---|
| Session 1 | Gemma 4 Python Hands-on: Ollama Server API and ADK Integration | [→ Prerequisites](hands-on/session-1/prerequisites.md) | [→ Hands-on Guide](hands-on/session-1/README.md) |
| Session 2 | Local RAG Pipeline: MongoDB Vector Search + voyage-4-nano | [→ Prerequisites](hands-on/session-2/prerequisites.md) | [→ Hands-on Guide](hands-on/session-2/README.md) |

---

## Pre-event Installation/Download Summary

Downloading models, Docker images, and Python packages for the first time on the venue network can significantly reduce your lab time. Please prepare the following items before the event.

| Category | Item | Target | Notes |
|---|---|---|---|
| Required | Python + `uv` | Session 1, 2 | [Python + uv Installation Guide](docs/09-python-uv-setup.md) |
| Required | Ollama | Session 1, 2 | [Ollama and Gemma 4 Overview](docs/01-ollama-gemma4-overview.md) |
| Required | `gemma4:e4b` | Session 1, 2 | Default Gemma 4 model |
| Low-spec alternative | `gemma4:e2b` | 8GB memory devices | Only for 8GB laptops |
| Session 2 Required | Docker Desktop | Session 2 | Required for Local Atlas |
| Session 2 Recommended | Atlas CLI + Local Atlas initial setup | Session 2 | Pre-download Docker images |
| Session 2 Recommended | Python packages (`uv sync`) | Session 2 | Prepare notebook execution environment |
| Session 2 Recommended | `voyageai/voyage-4-nano` | Session 2 | Local embedding model, first-time download from HuggingFace |
| Session 2 Required | Jupyter notebook environment | Session 2 | Antigravity IDE, VS Code, or Jupyter Lab |
| Optional | Antigravity IDE or CLI (`agy`) | Session 1 focus | If following the agent-based code generation flow |

Download models:

```bash
ollama pull gemma4:e4b
```

8GB memory devices only:

```bash
ollama pull gemma4:e2b
```

Session 2 embedding model pre-download:

```bash
cd hands-on/session-2/work
uv sync
uv run python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('voyageai/voyage-4-nano', trust_remote_code=True); print('voyage-4-nano cached')"
```

Session 2 Local Atlas image pre-download:

```bash
atlas local setup local-rag
```

---

## Session 1 — Gemma 4 Python Hands-on

Generate and run Python code that connects to Gemma 4 downloaded locally via Ollama, using the Ollama server API and an ADK agent respectively. This is not a pre-written code lab — instead, you'll generate code live during the session using system prompts.

**Prepare before the event:** Ollama installation + Gemma 4 model download + Python + `uv`

**If following the agent-based code generation flow:** Antigravity IDE or Antigravity CLI (`agy`)

Gemma 4 models are several GB, so download times can vary greatly depending on venue network conditions. Make sure to complete this before the event.

→ **[Session 1 Prerequisites Guide](hands-on/session-1/prerequisites.md)**

---

## Session 2 — Local RAG Pipeline

Combine MongoDB Local Atlas, the voyage-4-nano embedding model (running locally), and Ollama Gemma 4 to build a fully local RAG pipeline in a single notebook — no external API keys required.

**Prepare before the event:** Docker installation (required) + Atlas CLI installation and Local Atlas initial setup (recommended) + Python packages/`voyageai/voyage-4-nano` pre-download (recommended) + Jupyter notebook environment

Pre-downloading the Local Atlas Docker image via Atlas CLI and caching the HuggingFace embedding model will let you start immediately at the venue with no waiting.

→ **[Session 2 Prerequisites Guide](hands-on/session-2/prerequisites.md)**
