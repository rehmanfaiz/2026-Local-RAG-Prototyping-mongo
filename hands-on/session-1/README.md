# Gemma 4 Python Hands-on Session 1

This session is not a lab where you type pre-written code — it's a lab where you generate hands-on code step by step using system prompts.

## Structure

| Path | Purpose |
| --- | --- |
| `.agents/rules/rules.md` | Antigravity common rule |
| `.agents/rules/session-1-common-rules.md` | Rule copy for manual Antigravity configuration |
| `.agents/workflows/session-1-01-ollama-server-api.md` | Antigravity workflow 1 |
| `.agents/workflows/session-1-02-adk-ollama.md` | Antigravity workflow 2 |
| `.agents/skills/gemma4-python-hands-on/SKILL.md` | Antigravity skill |
| `prompts/01-ollama-server-api-system-prompt.md` | System prompt for Ollama server API example generation |
| `prompts/02-adk-ollama-system-prompt.md` | System prompt for ADK Ollama example generation |
| `work/` | Generated code location and lab `pyproject.toml` |
| `reference/` | Reference implementation |

## Using Antigravity Skills

In this hands-on, the three Antigravity settings divide roles as follows:

- Rules: Common rules for creating files under `hands-on/session-1/work/` and using `uv run` execution
- Workflows: Step-by-step generation procedures stored in `.agents/workflows/`
- Skills: Working knowledge that the Agent references for Session 1 Python lab context and review criteria, like `gemma4-python-hands-on`

If the workflow appears as a slash command in Antigravity 2.0 or IDE, execute it directly:

```text
/session-1-01-ollama-server-api
Start
```

In Antigravity CLI (`agy`), if the slash command shows `No matches`, reference the workflow file directly:

```text
@.agents/workflows/session-1-01-ollama-server-api.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

If skills don't seem to be referenced automatically, include the skill name directly in your Agent request:

```text
Generate code following Session 1 rules, referencing the gemma4-python-hands-on skill.
```

If generated code differs significantly from the reference or fails to execute, have the skill review it:

```text
Review hands-on/session-1/work/01_ollama_server_api.py against the gemma4-python-hands-on skill criteria and fix only what's needed.
```

## Timeline

| Time | Activity |
| ---: | --- |
| 0-5 min | Verify `uv`, Python, Ollama setup |
| 5-10 min | Check `work/pyproject.toml` and run `uv sync` |
| 10-30 min | Generate and run Ollama server API code with prompt 01 |
| 30-55 min | Generate and run ADK Ollama agent with prompt 02 |
| 55-60 min | Review differences between direct API calls and ADK agent calls |

## 0. Prerequisites

Verify Python, `uv`, and Ollama. If `uv` is not installed, first check the [Python + uv Installation Guide](../../docs/09-python-uv-setup.md).

```bash
uv --version
uv run python --version
ollama --version
```

Before the Ollama lab, models must be pre-downloaded:

```bash
ollama pull gemma4:e4b
ollama list
```

If `ollama list` shows only `gemma4:latest` and not `gemma4:e4b`, the Ollama API may fail to find the model due to exact tag matching. For event preparation, run the following once to match the explicit tag:

```bash
ollama pull gemma4:e4b
```

If you need to proceed immediately, you can change `OLLAMA_MODEL` and `ADK_OLLAMA_MODEL` in `.env` to the currently visible tag `gemma4:latest`.

Only use `gemma4:e2b` on 8GB memory devices.

macOS/Linux 8GB devices:

```bash
ollama pull gemma4:e2b
export OLLAMA_MODEL=gemma4:e2b
```

Windows PowerShell 8GB devices:

```powershell
ollama pull gemma4:e2b
$env:OLLAMA_MODEL = "gemma4:e2b"
```

## 1. uv Project Setup

The `work/` folder already contains a lab `pyproject.toml`. You don't need to run `uv init` or `uv add` again.

```bash
cd hands-on/session-1/work
uv sync
```

`uv sync` creates a local `.venv/` and installs required packages. Running `uv run ...` for the first time during the lab will also prepare the environment based on the same project settings.

Dependency roles:

- `google-adk`: ADK agent definition and execution
- `python-dotenv`: Load local server settings from `.env` file
- `httpx`: Ollama server API calls and ADK Ollama custom adapter implementation

## 2. Generate 01 Ollama Server API Code

In Antigravity 2.0 or IDE, if the workflow is visible, call it from the Agent chat:

```text
/session-1-01-ollama-server-api
Start
```

In Antigravity CLI (`agy`), slash workflows may not appear automatically. In that case, reference the workflow file:

```text
@.agents/workflows/session-1-01-ollama-server-api.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

If using AI Studio or other tools, put the entire contents of the following file in System Instructions:

```text
hands-on/session-1/prompts/01-ollama-server-api-system-prompt.md
```

In the regular prompt, enter:

```text
Start
```

AI Studio cannot create local files directly, so save the code blocks from the response to these paths:

```text
hands-on/session-1/work/01_ollama_server_api.py
hands-on/session-1/work/.env.example
```

## 3. Prepare .env File

Copy the generated `.env.example` to `.env` and verify local Ollama settings.

macOS/Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

`.env` example:

```dotenv
OLLAMA_HOST=http://localhost:11434
OLLAMA_API_BASE=http://localhost:11434
OLLAMA_MODEL=gemma4:e4b
ADK_OLLAMA_MODEL=gemma4:e4b
```

If `ollama list` only shows `gemma4:latest`, enter the currently visible tag:

```dotenv
OLLAMA_MODEL=gemma4:latest
ADK_OLLAMA_MODEL=gemma4:latest
```

## 4. Run 01 Ollama Server API Code

Launch the Ollama app or run the server in a separate terminal:

```bash
ollama serve
```

Verify the server:

```bash
curl http://localhost:11434/api/tags
```

Ollama native API:

```bash
uv run python -m py_compile 01_ollama_server_api.py
uv run python 01_ollama_server_api.py --help
uv run python 01_ollama_server_api.py
```

The 01 example uses streaming output by default. To receive the full response at once, use `--no-stream`:

```bash
uv run python 01_ollama_server_api.py --no-stream
```

OpenAI-compatible API:

```bash
uv run python 01_ollama_server_api.py --endpoint openai
```

## 5. Generate 02 ADK Ollama Agent

After calling the Ollama server API directly in 01, we'll now have an ADK agent use local Ollama Gemma 4 through a small custom model adapter. This lab calls Ollama `/api/chat` directly.

In Antigravity 2.0 or IDE, if the workflow is visible:

```text
/session-1-02-adk-ollama
Start
```

In Antigravity CLI (`agy`), reference the workflow file:

```text
@.agents/workflows/session-1-02-adk-ollama.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

If using AI Studio or other tools, put the entire contents of the following file in System Instructions:

```text
hands-on/session-1/prompts/02-adk-ollama-system-prompt.md
```

Regular prompt:

```text
Start
```

Save the code blocks from the AI Studio response to these paths:

```text
hands-on/session-1/work/adk_02_ollama_agent/__init__.py
hands-on/session-1/work/adk_02_ollama_agent/agent.py
hands-on/session-1/work/02_adk_streaming_run.py
```

## 6. Run 02 ADK Ollama Agent

After starting the Ollama server, verify `OLLAMA_API_BASE`:

macOS/Linux:

```bash
export OLLAMA_API_BASE="${OLLAMA_HOST:-http://localhost:11434}"
```

Windows PowerShell:

```powershell
$env:OLLAMA_API_BASE = "http://localhost:11434"
```

Execute:

```bash
uv run python -m py_compile adk_02_ollama_agent/agent.py
uv run python -m py_compile 02_adk_streaming_run.py
uv run adk run adk_02_ollama_agent
```

`adk run` default CLI execution is ADK's normal run mode, which mainly shows final responses. To see streaming chunks directly in the terminal, use the generated streaming run script:

```bash
uv run python 02_adk_streaming_run.py "Explain the flow of using MongoDB vector search with local Gemma 4 in 3 steps."
```

Example input:

```text
Explain the flow of using MongoDB vector search with local Gemma 4 in 3 steps.
```

To exit, press `Ctrl+C` in the terminal.

## Reference Implementation

`reference/` contains the minimal implementation that each prompt is intended to generate. Use it for comparison when generated results deviate significantly.

## Manual Antigravity Configuration

If Antigravity doesn't automatically recognize the `.agents/` settings, add them manually in the UI.

Rules:

```text
.agents/rules/rules.md
.agents/rules/session-1-common-rules.md
```

Workflows:

```text
.agents/workflows/session-1-01-ollama-server-api.md
.agents/workflows/session-1-02-adk-ollama.md
```

Skills:

```text
.agents/skills/gemma4-python-hands-on/SKILL.md
```

After manual addition, open a new Agent conversation or reopen the workspace to verify that rules, workflows, and skills are reflected.
