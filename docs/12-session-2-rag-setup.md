# Session 2 Local RAG Prerequisites Guide

[Back to main guide](../README.md)

Session 2 assumes Session 1 preparation is complete. In addition, please prepare MongoDB Local Atlas, Python packages, local embedding model, and Jupyter notebook environment before the event.

## Summary

To avoid waiting during the on-site lab, we recommend completing the following items in advance:

1. Docker Desktop installation and verification
2. Atlas CLI installation
3. Local Atlas instance creation (downloads Docker image on first run)
4. Session 2 Python package installation (`uv sync`)
5. `voyageai/voyage-4-nano` embedding model pre-download
6. Editor with Jupyter notebook support and Jupyter extension

The MongoDB document lab dataset (`hands-on/session-2/data/mongodb_docs.json`) is included in the repository — no separate download needed. No external API keys are required.

## 1. Session 1 Base Environment Check

Session 2 also uses Ollama Gemma 4, Python, and `uv`.

```bash
python --version
uv --version
ollama list
```

`ollama list` should show the Gemma 4 model tag to be used at the event. The default is `gemma4:e4b`.

```bash
ollama pull gemma4:e4b
```

Gemma 4 models are several GB, so we recommend not downloading them at the venue. 8GB memory devices should prepare `gemma4:e2b` as an alternative.

## 2. Docker Installation

MongoDB Local Atlas runs as a Docker container.

```bash
docker --version
docker ps
```

If not installed, see the Docker official installation documentation:

```text
https://docs.docker.com/get-docker/
```

If Docker Desktop is installed, launch the app to verify the daemon is active. `docker ps` should output a list without errors.

## 3. Atlas CLI Installation and Local Atlas Initial Setup

Install Atlas CLI and create a Local Atlas instance once. The first run includes Docker image download, so completing it before the event means no waiting on-site.

macOS Homebrew:

```bash
brew install mongodb-atlas-cli
atlas --version
```

For Windows and other installation methods, see the MongoDB Atlas CLI official documentation:

```text
https://www.mongodb.com/docs/atlas/cli/current/
```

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

If you already have a created instance, skip `atlas local setup`. On-site, restart with `atlas local start local-rag`.

## 4. Pre-install Python Packages

Since venue network may be unstable, we recommend pre-installing Session 2 packages:

```bash
cd hands-on/session-2/work
uv sync
```

`uv sync` reads `pyproject.toml`, creates `.venv`, and installs all required packages.

## 5. Pre-download Embedding Model

Session 2 needs the local embedding model `voyageai/voyage-4-nano` to convert documents and queries to vectors. The notebook's embedding step will auto-download from HuggingFace via `sentence-transformers`, but since the first-time download is required, please cache it before the event.

First install Session 2 packages:

```bash
cd hands-on/session-2/work
uv sync
```

Then download the embedding model to local HuggingFace cache:

```bash
cd hands-on/session-2/work
uv run python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('voyageai/voyage-4-nano', trust_remote_code=True); print('voyage-4-nano cached')"
```

First run may take 1–2 minutes for model file download. When `voyage-4-nano cached` is printed, pre-download is complete. It will load from local HuggingFace cache afterward.

## 6. Notebook Editor Environment

Session 2 lab uses `hands-on/session-2/work/rag_pipeline.ipynb`. Prepare an editor like Antigravity IDE or VS Code that can open and run Jupyter notebooks.

Required/recommended extensions:

- **Jupyter** (`ms-toolsai.jupyter`) [Required]: Needed for notebook execution and kernel selection.
- **MongoDB for VS Code** (`mongodb.mongodb-vscode`) [Recommended]: View collections and documents loaded in Local Atlas directly in the editor.
- **Markdown Preview Mermaid Support** (`bierner.markdown-mermaid`) [Optional]: For graphically viewing the Mermaid architecture diagrams in the README.

After `uv sync`, select the `hands-on/session-2/work/.venv` environment when choosing a kernel in the notebook. If it doesn't appear automatically, restart the editor or manually specify the `.venv` Python path in `Python: Select Interpreter`.

## Common Issues

### Docker won't start

Launch the Docker Desktop app. `docker ps` should output a container list without errors. If errors persist, restart or reinstall Docker Desktop.

### `atlas local setup` fails

This occurs when Atlas CLI cannot communicate with the Docker daemon. First check that Docker Desktop is running.

### `voyageai/voyage-4-nano` download fails

Check network connection or HuggingFace access policies. Corporate/school networks may block HuggingFace downloads, so run the model cache command on a different network before the event if possible.
