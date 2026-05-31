# Session 1 Prerequisites Guide

Prepare Ollama, Gemma 4 model, Python, and `uv` before the event.

Avoid downloading Ollama, `uv`, Python packages, or Gemma 4 models for the first time on event day. Even the smaller Gemma 4 models are several GB, so download times can vary based on venue network conditions. Please complete the following before the event:

1. Ollama installation complete
2. Gemma 4 model download complete
3. Terminal run test and API test successful once
4. Python + `uv` installation and Session 1 `work/` project sync test successful
5. If using a code editor: Antigravity IDE or existing editor launch confirmed
6. If using Antigravity 2.0: Project creation and event materials folder connection confirmed
7. If using Antigravity CLI: `agy --version` and initial login confirmed
8. If using Antigravity settings: rules, workflows, skills location confirmed

## Target

This document covers the following environments for preparing a local LLM server and API with Ollama:

- Windows laptops
- macOS Apple Silicon Mac
- macOS Intel Mac

Linux, ChromeOS, LM Studio, llama.cpp, and other local LLM execution paths are outside the scope of this document.
Code editor and agent tools cover Google Antigravity as an optional preparation item.

## Preparation Summary

- Use the table below for pre-installation software.
- The default model for this event is `gemma4:e4b`.
- 8GB memory devices should only prepare `gemma4:e2b` regardless of OS.
- Intel Mac is CPU-only per Ollama's official macOS support. Doesn't mean no GPU, but 16GB+ should prepare `gemma4:e4b` while only 8GB devices should prepare `gemma4:e2b`.
- `gemma4:latest` may change later, so use explicit tags for event preparation.
- If only `gemma4:latest` appears without `gemma4:e4b`, run `ollama pull gemma4:e4b` once more to match the explicit tag. If you need to proceed immediately, change the model name in `.env` to `gemma4:latest`.
- Ollama server default address is `http://localhost:11434`.
- For Python hands-on, first check the [Python + uv Installation Guide](../../docs/09-python-uv-setup.md).
- Session 1's `hands-on/session-1/work/pyproject.toml` is pre-provided, so start with `uv sync` or `uv run` instead of `uv init`.
- If you need a code editor or agent tool, check the [Google Antigravity 2.0 and CLI Preparation Guide](../../docs/07-google-antigravity.md).
- For the 60-minute Python generation prompts, see [Gemma 4 Python Hands-on Generation Prompts](../../docs/08-python-hands-on.md).

## Pre-installation Software

| Category | Software | Verification |
| --- | --- | --- |
| Required | Ollama | `ollama --version` |
| Required | Gemma 4 model | `gemma4:e4b` in `ollama list`. 8GB devices: `gemma4:e2b` |
| Required | `uv` | `uv --version` |
| Required | Python 3.10+ | `uv run python --version` |
| Optional | Antigravity IDE or existing code editor | Open event materials folder |
| Optional | Antigravity CLI | `agy --version` and initial login confirmed |

Antigravity is not required for Ollama and Python code execution itself. However, to follow the agent-based code generation flow as-is, we recommend running either Antigravity IDE or Antigravity CLI once before the event.

## Ollama Overview

Ollama is a tool for downloading and running LLMs on your local computer. Once installed, you can use commands like `ollama run` and `ollama pull` in the terminal, and the local API server runs at `http://localhost:11434` by default.

In this event, we use Ollama for:

- Pre-download Gemma 4 models to your laptop
- Run models locally without internet
- Simple chat testing from the terminal
- Connect to apps, scripts, and agent tools through the local API server

Detailed information is in [Ollama and Gemma 4 Overview](../../docs/01-ollama-gemma4-overview.md).

## Gemma 4 Overview

Gemma 4 is an open model family released by Google DeepMind. The official Google blog explains that Gemma 4 is designed for advanced reasoning, agentic workflows, code generation, multimodal input, and long context.

For this event, we prepare the following tags runnable directly in Ollama:

| Model | Ollama Tag | Size | Context | Recommended Environment |
| --- | --- | ---: | ---: | --- |
| Gemma 4 E4B | `gemma4:e4b` | 9.6GB | 128K | Default recommended model |
| Gemma 4 E2B | `gemma4:e2b` | 7.2GB | 128K | For 8GB memory devices |
| Gemma 4 26B A4B | `gemma4:26b` | 18GB | 256K | 32GB+, performance experiments |
| Gemma 4 31B | `gemma4:31b` | 20GB | 256K | 36GB+, quality priority |

`B` stands for Billion parameters. `26B` does not mean 26GB file size.

## Model Selection

| Device | Default | Additional | Notes |
| --- | --- | --- | --- |
| Windows 8GB | `gemma4:e2b` | None | May be very slow. 16GB+ recommended |
| Windows 16GB | `gemma4:e4b` | None | Default recommendation |
| Windows 32GB+ | `gemma4:e4b` | `gemma4:26b` | Also check GPU/VRAM |
| Apple Silicon Mac 8GB | `gemma4:e2b` | None | Reduce browser tabs and heavy apps |
| Apple Silicon Mac 16GB | `gemma4:e4b` | None | Default recommendation |
| Apple Silicon Mac 32GB+ | `gemma4:e4b` | `gemma4:26b` or `gemma4:31b` | Must test larger models before event |
| Intel Mac 8GB | `gemma4:e2b` | None | CPU-only per Ollama — may be very slow |
| Intel Mac 16GB+ | `gemma4:e4b` | None | CPU-only — responses may be slow |

Detailed criteria in [Choosing the Right Gemma 4 Model for Your Computer](../../docs/02-model-selection.md).

## OS-Specific Preparation Documents

| Environment | Installation Guide | Default Model |
| --- | --- | --- |
| Windows | [Windows Installation Guide](../../docs/03-windows.md) | `gemma4:e4b` |
| macOS Apple Silicon | [macOS Apple Silicon Installation Guide](../../docs/04-macos-apple-silicon.md) | `gemma4:e4b` |
| macOS Intel Mac | [macOS Intel Mac Installation Guide](../../docs/05-macos-intel.md) | `gemma4:e4b` or `gemma4:e2b` for 8GB devices |

## Quick Setup Commands

### Windows PowerShell

```powershell
uv --version
uv run python --version
Set-Location hands-on/session-1/work
uv sync
Set-Location ../../..
ollama --version
ollama pull gemma4:e4b
ollama run gemma4:e4b
Invoke-RestMethod http://localhost:11434/api/tags
```

8GB memory devices:

```powershell
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

### macOS

```bash
uv --version
uv run python --version
cd hands-on/session-1/work
uv sync
cd ../../..
ollama --version
ollama pull gemma4:e4b
ollama run gemma4:e4b
curl http://localhost:11434/api/tags
```

If `curl http://localhost:11434/api/tags` or `ollama list` only shows `gemma4:latest`, run `ollama pull gemma4:e4b` once more to match the explicit tag. If you need to proceed immediately, change the `OLLAMA_MODEL` and `ADK_OLLAMA_MODEL` values in `.env` to `gemma4:latest`.

8GB memory devices:

```bash
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

## Ollama Server and API Test

When you launch the Ollama app, the local server usually starts automatically:

```text
http://localhost:11434
```

If connection fails, launch the Ollama app or run the following in a separate terminal:

```bash
ollama serve
```

Before the event, verify at least one of the following:

- Model list check: `GET /api/tags`
- Ollama Chat API test: `POST /api/chat`
- OpenAI-compatible API test: `POST /v1/chat/completions`

Detailed examples in [Ollama Server and API Testing](../../docs/06-server-api-test.md).

## Optional: Google Antigravity 2.0, IDE, CLI

As of Google I/O 2026, understand Antigravity as three distinct names:

- Antigravity 2.0: A standalone desktop app separate from the IDE. Links multiple folders per Project, runs agents, and manages outputs.
- Antigravity IDE: A code editor app. Use IDE or existing VS Code if you need to open/edit files or use extensions during the lab.
- Antigravity CLI, AGY CLI: Terminal UI run with the `agy` command. Shares the same agent harness and settings as Antigravity 2.0.

Antigravity is not required for Ollama and Python lab execution itself. However, to follow the agent-based code generation flow during the event, we recommend completing one launch and login before the event. Corporate/school accounts or managed devices may block login, installation, or execution scripts due to security policies.

Preparation criteria:

- Antigravity 2.0 or IDE: Download installer for your OS from https://antigravity.google/download
- Windows: Run installer then launch app
- macOS Apple Silicon: Install DMG then launch from Applications
- macOS Intel Mac: Official Antigravity 2.0 desktop app shows x86 unsupported — prepare Antigravity IDE or existing editor like VS Code
- Complete first-run setup
- Verify login with a usable Google account
- Verify you can open the event materials folder
- If using Antigravity 2.0: add this repository root folder to Project
- Verify `.agents/rules`, `.agents/workflows`, `.agents/skills` settings in this repository

If using Antigravity CLI:

If possible, log in to Antigravity 2.0 or IDE first. If no saved session exists, browser-based Google login may open during first `agy` run.

If already installed, start with version check:

```bash
agy --version
agy
```

If installation is needed, on Mac/Linux:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy --version
```

Windows PowerShell:

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
agy --version
agy
```

After running `agy` from the event materials repository root, check these basic commands in the CLI prompt:

```text
?
/usage
/permissions
/skills
/mcp
/tasks
```

Simple read-only test prompt:

```text
Read the file structure of the current folder and summarize only the items to check for Session 1 prerequisites. Do not modify any files.
```

This repository includes Antigravity settings for the event lab:

- Rules: Common coding rules in `.agents/rules/`
- Workflows: Repeatable lab procedures in `.agents/workflows/`. In Antigravity 2.0 or IDE, these may appear as `/workflow-name`; in Antigravity CLI, reference workflow files directly.
- Skills: Task-specific knowledge and procedures in `.agents/skills/<skill-name>/SKILL.md`

Detailed installation and setup flow in [Google Antigravity 2.0 and CLI Preparation Guide](../../docs/07-google-antigravity.md).

## Pre-event Final Checklist

Windows:

- `uv --version` succeeds
- `uv run python --version` succeeds
- `ollama --version` succeeds in PowerShell
- `ollama pull gemma4:e4b` completed
- Successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `Invoke-RestMethod http://localhost:11434/api/tags` succeeds

Apple Silicon Mac:

- `uname -m` result is `arm64`
- `uv --version` succeeds
- `uv run python --version` succeeds
- `ollama --version` succeeds
- `ollama pull gemma4:e4b` completed
- Successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `curl http://localhost:11434/api/tags` succeeds

Intel Mac:

- `uname -m` result is `x86_64`
- macOS 14 or later confirmed
- `uv --version` succeeds
- `uv run python --version` succeeds
- `ollama --version` succeeds
- If 16GB+: `ollama pull gemma4:e4b` completed
- If 16GB+: successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `curl http://localhost:11434/api/tags` succeeds

If using Google Antigravity:

- If using Antigravity 2.0 or IDE: app launch succeeds
- Successfully logged in with a usable Google account
- If using Antigravity 2.0: added event materials folder to Project
- If using Antigravity IDE or existing editor: successfully opened event materials folder
- If using Antigravity CLI: `agy --version` succeeds
- In Antigravity CLI: `?`, `/usage`, `/permissions`, `/skills`, `/mcp`, `/tasks` input succeeds
- `.agents/rules`, `.agents/workflows`, `.agents/skills` confirmed
- If doing Python hands-on: `uv sync` succeeds in `hands-on/session-1/work`
- In Antigravity 2.0 or IDE: `/session-1-01-ollama-server-api`, `/session-1-02-adk-ollama` workflow confirmed
- In Antigravity CLI: `.agents/workflows/*.md` file reference prompt confirmed

If issues arise, see [Final Checklist and Troubleshooting](../../docs/10-checklist-troubleshooting.md).

## Document List

1. [Ollama and Gemma 4 Overview](../../docs/01-ollama-gemma4-overview.md)
2. [Choosing the Right Gemma 4 Model for Your Computer](../../docs/02-model-selection.md)
3. [Windows Installation Guide](../../docs/03-windows.md)
4. [macOS Apple Silicon Installation Guide](../../docs/04-macos-apple-silicon.md)
5. [macOS Intel Mac Installation Guide](../../docs/05-macos-intel.md)
6. [Ollama Server and API Testing](../../docs/06-server-api-test.md)
7. [Google Antigravity 2.0 and CLI Preparation Guide](../../docs/07-google-antigravity.md)
8. [Gemma 4 Python Hands-on Generation Prompts](../../docs/08-python-hands-on.md)
9. [Python + uv Installation Guide](../../docs/09-python-uv-setup.md)
10. [Final Checklist and Troubleshooting](../../docs/10-checklist-troubleshooting.md)
11. [Official Reference Links](../../docs/11-references.md)

## Official Reference Links

- Ollama Download: https://ollama.com/download
- Ollama macOS Documentation: https://docs.ollama.com/macos
- Ollama Gemma 4 Model Page: https://ollama.com/library/gemma4
- Ollama API Documentation: https://docs.ollama.com/api/introduction
- Ollama OpenAI-Compatible API Documentation: https://docs.ollama.com/api/openai-compatibility
- uv Installation Documentation: https://docs.astral.sh/uv/getting-started/installation/
- uv Python Installation Documentation: https://docs.astral.sh/uv/guides/install-python/
- Google Gemma 4 Launch Blog: https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/
- Google Antigravity Download: https://antigravity.google/download
- Introducing Google Antigravity 2.0: https://antigravity.google/blog/introducing-google-antigravity-2-0
- Google Antigravity CLI: https://antigravity.google/blog/introducing-google-antigravity-cli
- Transitioning from Gemini CLI to Antigravity CLI: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- Google Antigravity Rules / Workflows: https://antigravity.google/docs/rules-workflows
- Google Antigravity Skills: https://antigravity.google/docs/skills
