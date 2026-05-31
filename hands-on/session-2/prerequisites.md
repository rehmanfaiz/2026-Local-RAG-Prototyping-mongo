# Session 2 Prerequisites Guide

Session 2 assumes Session 1 preparation ([→ Session 1 Prerequisites](../session-1/prerequisites.md)) is complete. Additionally, complete the following items before the event.

---

## Summary

To avoid waiting during the on-site lab, we recommend completing these items in advance:

1. Docker Desktop installation and verification
2. Atlas CLI installation
3. Local Atlas instance creation (downloads Docker image on first run)
4. Session 2 Python package installation (`uv sync`)
5. `voyageai/voyage-4-nano` embedding model pre-download
6. Editor with Jupyter notebook support and Jupyter extension

The MongoDB document lab dataset (`data/mongodb_docs.json`) is included in the repository — no separate download needed. No external API keys are required.

---

## Required: Verify Gemma 4 Model

Session 2 uses Ollama Gemma 4 as the LLM. The default model is `gemma4:e4b`.

```bash
ollama list
ollama pull gemma4:e4b
```

Only prepare `gemma4:e2b` as an alternative on 8GB memory devices:

```bash
ollama pull gemma4:e2b
```

---

## Required: Docker Installation

MongoDB Local Atlas runs as a Docker container.

```bash
docker --version
docker ps
```

If not installed: https://docs.docker.com/get-docker/

If Docker Desktop is installed, launch the app to verify the daemon is active. `docker ps` should output a list without errors.

---

## Recommended: Atlas CLI Installation and Local Atlas Initial Setup

Install Atlas CLI and create a Local Atlas instance once. The first run includes Docker image download, so completing it before the event means no waiting on-site.

### Atlas CLI Installation

macOS (Homebrew):

```bash
brew install mongodb-atlas-cli
atlas --version
```

Windows and other installation methods: https://www.mongodb.com/docs/atlas/cli/current/

### Local Atlas Instance Initial Creation

First run takes about 3–5 minutes including Docker image download:

```bash
atlas local setup local-rag
```

Questions during setup:

- **Setup method**: Select `With default settings`
- **Connection method**: Select `Skip` (will connect manually via `.env`)

After creation, check status and connection info:

```bash
atlas local list
atlas local connect local-rag --connectWith connectionString
```

> [!NOTE]
> If you already have a created instance, skip `atlas local setup`. On-site, restart with `atlas local start local-rag`.

---

## Recommended: Pre-install Packages

Since venue network may be unstable, we recommend pre-installing packages:

```bash
cd hands-on/session-2/work
uv sync
```

`uv sync` reads `pyproject.toml`, creates `.venv`, and installs all required packages.

---

## Recommended: Pre-download Embedding Model

Session 2 needs the local embedding model `voyageai/voyage-4-nano` to convert documents and queries to vectors. The notebook's embedding step auto-downloads from HuggingFace via `sentence-transformers`, but since the first-time download is required, please cache it before the event.

```bash
cd hands-on/session-2/work
uv run python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('voyageai/voyage-4-nano', trust_remote_code=True); print('voyage-4-nano cached')"
```

First run may take 1–2 minutes for model file download. When `voyage-4-nano cached` is printed, pre-download is complete.

---

## Recommended: Notebook Editor Environment

Session 2 lab uses `hands-on/session-2/work/rag_pipeline.ipynb`. Prepare an editor like Antigravity IDE or VS Code that can open and run Jupyter notebooks.

Required/recommended extensions:

- **Jupyter** (`ms-toolsai.jupyter`) [Required]: Needed for notebook execution and kernel selection. Open `rag_pipeline.ipynb` and click **Select Kernel** (top right) → **Install/Enable suggested extensions Python + Jupyter**.
- **MongoDB for VS Code** (`mongodb.mongodb-vscode`) [Recommended]: View collections and documents loaded in Local Atlas directly in the editor.
- **Markdown Preview Mermaid Support** (`bierner.markdown-mermaid`) [Optional]: For graphically viewing the Mermaid architecture diagrams in the README.

After `uv sync`, select the `hands-on/session-2/work/.venv` environment when choosing a kernel in the notebook.

---

## Troubleshooting

**Docker won't start**

Launch the Docker Desktop app. `docker ps` should output a container list without errors. If errors persist, restart or reinstall Docker Desktop.

**`atlas local setup` fails**

This occurs when Atlas CLI cannot communicate with the Docker daemon. First check that Docker Desktop is running.

**`voyageai/voyage-4-nano` download fails**

Check network connection or HuggingFace access policies. Corporate/school networks may block HuggingFace downloads, so run the model cache command on a different network before the event if possible.

---

## Learn More

- [The Voyage 4 model family](https://blog.voyageai.com/2026/01/15/voyage-4/) — Introduction to the Voyage AI open-weight model family including voyage-4-nano used in this lab
- [voyageai/voyage-4-nano](https://huggingface.co/voyageai/voyage-4-nano) — HuggingFace model card
- [MongoDB Atlas CLI](https://www.mongodb.com/docs/atlas/cli/current/) — Official documentation for managing Atlas clusters and local deployments via CLI
- [Create a Local Atlas Deployment](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-deploy-local/) — How to set up a local MongoDB environment with `atlas local setup`
