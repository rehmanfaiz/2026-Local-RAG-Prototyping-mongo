# Local RAG Hands-on Session 2

Build a RAG (Retrieval-Augmented Generation) pipeline from start to finish in a local environment.
Combines MongoDB Local Atlas, `voyageai/voyage-4-nano` (running locally), and Ollama Gemma 4.
**No external API keys required.**

> [!IMPORTANT]
> This document is the **on-site lab** guide. Complete the [Prerequisites Guide](../../docs/12-session-2-rag-setup.md) for Docker installation and Atlas CLI initial setup first.

## File Structure

| Path | Description |
|---|---|
| `work/rag_pipeline.ipynb` | Main lab notebook |
| `work/pyproject.toml` | uv dependency definition |
| `work/.env.example` | Environment variable template |
| `data/mongodb_docs.json` | MongoDB document snippet dataset (20 documents) |

---

## RAG Pipeline Architecture

Data ingestion and query processing flow for the entire pipeline:

```mermaid
graph TD
    %% Style definitions
    classDef ingest fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1;
    classDef search fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20;
    classDef db fill:#efebe9,stroke:#4e342e,stroke-width:2px,color:#3e2723;
    classDef llm fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c;

    %% 1. External input
    Docs["mongodb_docs.json<br>(Pre-chunked document data)"]:::ingest
    User["User Query"]:::search

    %% 2. Local embedding model (shared)
    Emb["voyage-4-nano<br>(Local embedding model)"]:::ingest

    %% 3. MongoDB database
    subgraph MongoDB ["MongoDB Local Atlas (Local DB)"]
        KB_Coll[("knowledge_base collection")]:::db
        VI_Search[["vector_index (Vector search index)"]]:::db
        Hist_Coll[("chat_history collection<br>(Conversation history)")]:::db

        KB_Coll -.->|Indexing| VI_Search
    end

    %% 4. RAG answer generation flow
    Prompt["Prompt assembly<br>(Context + History + Query)"]:::search
    LLM["Ollama Gemma 4<br>(Local LLM engine)"]:::llm
    Answer["Final answer output"]:::search

    %% Connections (ingestion flow)
    Docs --> Emb
    Emb -->|Embedding ingestion| KB_Coll

    %% Connections (query and generation flow)
    User --> Emb
    Emb -->|Vector search execution| VI_Search
    VI_Search -->|Return similar documents| Prompt

    User -->|Pass query| Prompt
    Hist_Coll -->|Load previous conversation| Prompt

    Prompt --> LLM
    LLM --> Answer
    Answer -->|Save new conversation| Hist_Coll
```

---

## On-site Lab

### Step 1: Verify and Start Local Atlas Instance

```bash
atlas local list
```

If `STATE` is `IDLE` or not listed, start it:

```bash
atlas local start local-rag
```

Check the connection string:

```bash
atlas local connect local-rag --connectWith connectionString
```

> [!IMPORTANT]
> Local Atlas uses a random available port if the default port `27017` is already in use. You must verify the actual URI and port with the command above before proceeding to the next step.

---

### Step 2: Verify Ollama Model Tag

```bash
ollama list
```

`gemma4:e4b` is the default. Only use `gemma4:e2b` on 8GB memory devices. If the default model is missing:

```bash
ollama pull gemma4:e4b
```

> [!IMPORTANT]
> Enter the exact model tag name you confirmed into the `OLLAMA_MODEL` field in the `.env` file in the next step.

---

### Step 3: Prepare .env File

```bash
cp hands-on/session-2/work/.env.example hands-on/session-2/work/.env
```

Open `.env` and fill in the values confirmed in Steps 1 and 2:

```dotenv
# Actual URI from Step 1 (including port)
MONGODB_URI=mongodb://127.0.0.1:<your-port>/?directConnection=true
OLLAMA_BASE_URL=http://localhost:11434
# Exact model tag from Step 2
OLLAMA_MODEL=<your-local-model-tag>
```

> [!WARNING]
> If `?directConnection=true` is omitted, Local Atlas cannot resolve the internal container's primary address, causing timeouts. Always keep it.

---

### Step 4: Notebook Environment Setup

The lab is conducted in **Antigravity IDE** or any existing editor that can run Jupyter notebooks. Antigravity 2.0 is a separate agent management app from the IDE, so if you need notebook editing and extension installation, prepare Antigravity IDE or VS Code.

#### Extension Installation

- **Jupyter** (`ms-toolsai.jupyter`) [Required]: Open `rag_pipeline.ipynb` and click **Select Kernel** (top right) → **Install/Enable suggested extensions Python + Jupyter**.
- **MongoDB for VS Code** (`mongodb.mongodb-vscode`) [Recommended]: Query and monitor data and collections loaded in Local Atlas directly in the IDE.
- **Markdown Preview Mermaid Support** (`bierner.markdown-mermaid`) [Optional]: Install to view the architecture diagram above graphically.

#### Kernel Connection

> [!TIP]
> Quickest method: After `uv sync`, Command Palette (`Cmd + Shift + P`) → **Developer: Reload Window** → open `rag_pipeline.ipynb` → select `.venv` kernel in **Select Kernel**.

If auto-detection fails, go to **Python: Select Interpreter** → **Enter interpreter path** → enter `hands-on/session-2/work/.venv/bin/python` (Windows: `Scripts/python.exe`), then **Select Kernel** → **Select Another Kernel** → **Python Environments** and reselect.

> [!TIP]
> If IDE environment setup isn't smooth, you can run the notebook in a browser environment with `uv run jupyter lab` from the terminal.

---

### Step 5: Run the Notebook

Open `rag_pipeline.ipynb` and execute cells in order:

| Step | Content |
|---:|---|
| 1 | Setup and MongoDB connection check |
| 2 | Data loading (20 MongoDB documents) |
| 3 | Chunking (RecursiveCharacterTextSplitter) |
| 4 | Embedding generation (voyage-4-nano, local) |
| 5 | Data ingestion into MongoDB |
| 6 | MongoDB Vector Search index creation |
| 7 | MongoDB Vector Search test ($vectorSearch) |
| 8 | RAG answer generation with Gemma 4 (`generate_answer`) |
| 9 (Bonus) | Conversation history save/load + answer generation with memory (`generate_answer_with_memory`) |

> On first `sentence-transformers` run, `voyageai/voyage-4-nano` model is automatically downloaded (only once). To avoid waiting on-site, pre-download per the [Prerequisites Guide](../../docs/12-session-2-rag-setup.md#5-pre-download-embedding-model).

---

## Troubleshooting

**MongoDB connection failure**

Verify the Local Atlas instance is active:

```bash
atlas local list
atlas local start local-rag
```

After starting, recheck the URI with `atlas local connect local-rag --connectWith connectionString` and update `.env`.

---

## Learn More

- [MongoDB Vector Search Overview](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-overview/) — How embedding-based semantic search works and usage in Atlas
- [$vectorSearch Query](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-stage/) — Aggregation pipeline stage reference for ANN/ENN search
- [Vector Search Index Configuration](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-type/) — How to define indexes on vector fields
- [The Voyage 4 model family](https://blog.voyageai.com/2026/01/15/voyage-4/) — Introduction to the Voyage AI open-weight model family that includes voyage-4-nano
- [voyageai/voyage-4-nano](https://huggingface.co/voyageai/voyage-4-nano) — HuggingFace model card (architecture, usage, benchmarks)
- [Voyage AI Text Embeddings](https://docs.voyageai.com/docs/embeddings) — Voyage AI embedding model official documentation
