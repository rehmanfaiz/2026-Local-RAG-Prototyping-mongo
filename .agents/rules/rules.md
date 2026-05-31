---
trigger: always_on
---

# Session 1 Common Rules

This workspace is for the Gemma 4 Python hands-on lab.

Always follow these rules:

- All generated files go under `hands-on/session-1/work/`.
- Write for Python 3.10+.
- Use the `uv` project approach.
- Do not put PEP 723 inline script metadata in Python files.
- Use `uv run python <file>` format for regular Python script execution.
- Use `uv run adk run <agent_package>` format for ADK agent execution.
- Load local server settings from `.env` file using `python-dotenv`.
- Do not create or print `.env` files containing actual secret values.
- Write shareable examples only in `.env.example`.
- Use `httpx` for Ollama server API calls.
- ADK agents use `google-adk` and define `root_agent` at module top level.
- When calling Ollama via ADK, create a small `BaseLlm`-based custom adapter that calls Ollama `/api/chat` directly with `httpx`.
- In ADK Ollama agents, prefer `OLLAMA_API_BASE`, fall back to `OLLAMA_HOST` or `http://localhost:11434`.
- Do not add external model routing libraries or separate model wrappers to ADK Ollama agents.
- Write code that is short, clear, and readable by beginners.
- Write error messages in English.
- After generation, verify with `py_compile` and `--help` execution for regular Python scripts when possible.
- Do not run long Ollama generation calls without explicit request.
