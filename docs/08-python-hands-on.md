# Gemma 4 Python Hands-on Generation Prompts

[Back to main guide](../README.md)

The 60-minute Python hands-on generation prompts are in [`hands-on/session-1`](../hands-on/session-1).

## Lab Flow

| Order | File | Content |
| --- | --- | --- |
| 1 | [`.agents/rules/rules.md`](../.agents/rules/rules.md) | Antigravity common rule |
| 2 | [`.agents/rules/session-1-common-rules.md`](../.agents/rules/session-1-common-rules.md) | Common rule copy for manual configuration |
| 3 | [`.agents/workflows/session-1-01-ollama-server-api.md`](../.agents/workflows/session-1-01-ollama-server-api.md) | Ollama server API example generation workflow |
| 4 | [`.agents/workflows/session-1-02-adk-ollama.md`](../.agents/workflows/session-1-02-adk-ollama.md) | ADK Ollama agent generation workflow |
| 5 | [`.agents/skills/gemma4-python-hands-on/SKILL.md`](../.agents/skills/gemma4-python-hands-on/SKILL.md) | Session 1 Python hands-on skill |
| 6 | [`prompts/01-ollama-server-api-system-prompt.md`](../hands-on/session-1/prompts/01-ollama-server-api-system-prompt.md) | Ollama server API system prompt for AI Studio |
| 7 | [`prompts/02-adk-ollama-system-prompt.md`](../hands-on/session-1/prompts/02-adk-ollama-system-prompt.md) | ADK Ollama system prompt for AI Studio |
| 8 | [`work/pyproject.toml`](../hands-on/session-1/work/pyproject.toml) | Lab uv project configuration |
| 9 | [`reference/`](../hands-on/session-1/reference) | Reference implementation |

## Running in Antigravity

If using Antigravity, open this repository root or add it to an Antigravity 2.0 Project, and verify that rules, workflows, and skills appear in the Agent panel's Customizations. See [Google Antigravity 2.0 and CLI Preparation Guide](./07-google-antigravity.md) for settings location and manual addition methods.

### Skills Usage

In this hands-on, workflows handle code generation procedures, while skills allow the Agent to reference background knowledge and review criteria for Session 1 Python labs. In Antigravity 2.0 or IDE, workflows may appear as `/session-1-01-ollama-server-api`, and in Antigravity CLI, you reference workflow files directly.

Repository skill location:

```text
.agents/skills/gemma4-python-hands-on/SKILL.md
```

If the Agent doesn't seem to reference the skill automatically, include the skill name directly in your request:

```text
Generate code following Session 1 rules, referencing the gemma4-python-hands-on skill.
```

The same skill can be used for review or troubleshooting after generation:

```text
Review hands-on/session-1/work/01_ollama_server_api.py against the gemma4-python-hands-on skill criteria and fix only what's needed.
```

In Antigravity 2.0 or IDE, if workflow slash commands are visible:

```text
/session-1-01-ollama-server-api
/session-1-02-adk-ollama
```

In Antigravity CLI (`agy`), if you get `No matches`:

```text
@.agents/workflows/session-1-01-ollama-server-api.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

```text
@.agents/workflows/session-1-02-adk-ollama.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

If Workflows are not visible automatically, add the Markdown content from `.agents/workflows/` as project or Workspace workflows. If not using Antigravity, you can paste the system prompts from `hands-on/session-1/prompts/` into AI Studio to generate the same lab code.

## Quickest Setup and Run Commands

If `uv` is not installed, first check the [Python + uv Installation Guide](./09-python-uv-setup.md).

`work/` already contains the lab `pyproject.toml`. To pre-install packages, just run:

```bash
cd hands-on/session-1/work
uv sync
```

After generating code via Antigravity workflow or AI Studio system prompt, run it.

For Ollama server settings, we recommend copying the generated `.env.example` to `.env` and verifying.

The 01 Ollama server API example generates streaming output by default. Use `--no-stream` to receive the response all at once.

01 Ollama Server API:

```bash
ollama pull gemma4:e4b
ollama serve
uv run python 01_ollama_server_api.py
```

02 ADK Ollama:

```bash
export OLLAMA_API_BASE=http://localhost:11434
uv run adk run adk_02_ollama_agent
```

The 02 ADK Ollama example uses a small ADK custom model adapter that calls Ollama `/api/chat` directly with `httpx`. To see ADK SSE streaming in the terminal, use the generated run script:

```bash
uv run python 02_adk_streaming_run.py "Explain MongoDB vector search in 3 steps."
```

For detailed procedures and options, see [`hands-on/session-1/README.md`](../hands-on/session-1/README.md).
