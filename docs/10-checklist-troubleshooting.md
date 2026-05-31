# Final Checklist and Troubleshooting

[Back to main guide](../README.md)

## Pre-event Final Checklist

### Windows

- `uv --version` succeeds in PowerShell
- `uv run python --version` succeeds
- `ollama --version` succeeds in PowerShell
- `ollama pull gemma4:e4b` completed
- Successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `Invoke-RestMethod http://localhost:11434/api/tags` succeeds
- Bring power adapter if possible

### Apple Silicon Mac

- `uname -m` result is `arm64`
- `uv --version` succeeds
- `uv run python --version` succeeds
- `ollama --version` succeeds
- `ollama pull gemma4:e4b` completed
- Successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `curl http://localhost:11434/api/tags` succeeds
- Bring power adapter if possible

### Intel Mac

- `uname -m` result is `x86_64`
- macOS 14 or later confirmed
- `uv --version` succeeds
- `uv run python --version` succeeds
- `ollama --version` succeeds
- If 16GB+: `ollama pull gemma4:e4b` completed
- If 16GB+: successfully generated one response with `ollama run gemma4:e4b`
- 8GB memory devices: prepared with `gemma4:e2b`
- `curl http://localhost:11434/api/tags` succeeds
- Don't force large model downloads

### If using Google Antigravity

- If using Antigravity 2.0 or IDE: app launch succeeds
- Successfully logged in with a usable Google account
- First-run setup completed
- If using Antigravity 2.0: added event materials folder to Project
- If using Antigravity IDE or existing editor: successfully opened event materials folder
- If using Antigravity CLI: `agy --version` succeeds
- In Antigravity CLI: `?`, `/usage`, `/permissions`, `/skills`, `/mcp`, `/tasks` input succeeds
- `.agents/rules`, `.agents/workflows`, `.agents/skills` confirmed
- If doing Python hands-on: `uv sync` succeeds in `hands-on/session-1/work`
- If doing Python hands-on in Antigravity 2.0 or IDE: `/session-1-01-ollama-server-api`, `/session-1-02-adk-ollama` workflow confirmed
- If doing Python hands-on in Antigravity CLI: `.agents/workflows/*.md` file reference prompt confirmed

### If doing Session 2 Local RAG

- `docker ps` succeeds after Docker Desktop launch
- `atlas --version` succeeds
- `atlas local setup local-rag` or existing Local Atlas instance creation completed
- Connection string confirmed with `atlas local connect local-rag --connectWith connectionString`
- `uv sync` succeeds in `hands-on/session-2/work`
- `voyageai/voyage-4-nano` embedding model pre-download succeeded
- Jupyter notebook environment ready to open `rag_pipeline.ipynb`
- Editor can select `hands-on/session-2/work/.venv` kernel

## Quick Setup Commands

Windows PowerShell:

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

macOS:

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

8GB memory devices:

```bash
ollama pull gemma4:e2b
ollama run gemma4:e2b
```

The same two lines work in Windows PowerShell.

If doing Session 2 Local RAG:

```bash
docker --version
docker ps
atlas --version
atlas local setup local-rag
atlas local connect local-rag --connectWith connectionString
cd hands-on/session-2/work
uv sync
uv run python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('voyageai/voyage-4-nano', trust_remote_code=True); print('voyage-4-nano cached')"
```

If using Antigravity CLI:

```bash
agy --version
agy
```

After running `agy`, check in the CLI prompt:

```text
?
/usage
/permissions
/skills
/mcp
/tasks
```

## Common Issues

### `ollama` command not found

- Open a new terminal or PowerShell window and try again.
- On macOS, check that you ran the Ollama app once and allowed the CLI path linking.
- If it still doesn't work, run the official installer again.

### `uv` command not found

- Open a new PowerShell or terminal window and try again.
- On macOS, run `exec $SHELL -l` then check again.
- If not installed, follow the [Python + uv Installation Guide](./09-python-uv-setup.md).

### `uv run python --version` fails

Python version may not be prepared. Follow the Python installation verification procedure in the [Python + uv Installation Guide](./09-python-uv-setup.md).

### Model download takes too long

- This may be normal. Model files are several GB or more.
- Do not download for the first time at the event venue.
- Download the default model `gemma4:e4b` first. Only use `gemma4:e2b` on 8GB memory devices.

### Computer becomes very slow during execution

- On 8GB memory devices, use `gemma4:e2b` instead of `gemma4:e4b`.
- Close browser tabs, video conferencing apps, and heavy development tools.
- 8GB devices and Intel Macs may be slow.

### API won't connect

First check if the server is running:

macOS:

```bash
curl http://localhost:11434/api/tags
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

If it fails, launch the Ollama app or run `ollama serve` in a separate terminal.

### Docker won't start

- Check that Docker Desktop app is running.
- If `docker ps` fails, restart Docker Desktop.
- On corporate/school devices, virtualization, admin rights, or security policies may restrict Docker Desktop.

### Local Atlas initial setup fails

- First check if `docker ps` succeeds.
- Check Atlas CLI is installed with `atlas --version`.
- If an existing instance exists, use `atlas local start local-rag` instead of `atlas local setup local-rag`.

### `voyageai/voyage-4-nano` download fails

- Check network connection and HuggingFace access policies.
- Corporate/school networks may block HuggingFace, so run the model cache command on a different network before the event.
- For detailed preparation, see [Session 2 Local RAG Prerequisites Guide](./12-session-2-rag-setup.md).

### Can I use `gemma4:latest`?

It's possible but not recommended for event preparation. `latest` may map to a different model in the future, so use explicit tags like `gemma4:e4b` or `gemma4:e2b`.

However, if only `gemma4:latest` appears in `ollama list` and `gemma4:e4b` is missing, generated code's model verification may fail. The recommended fix is to run `ollama pull gemma4:e4b` once more. If you need to proceed immediately, change `.env` to `OLLAMA_MODEL=gemma4:latest` and `ADK_OLLAMA_MODEL=gemma4:latest` to use the tag currently available locally.

### Google Antigravity login doesn't work

- Antigravity 2.0, Antigravity IDE, and Antigravity CLI all use Google login flow.
- Corporate/school accounts or managed devices may be blocked by account policies, installation policies, or script execution policies.
- Before the event, verify app launch, first setup, or first `agy` run with the account you'll use.
- If installation is blocked, prepare an existing code editor like VS Code.

### Antigravity CLI installation or execution fails

- If `agy --version` fails, open a new terminal and try again.
- Right after installation, the shell path may not be reflected yet. On macOS/Linux, open a new terminal or run `exec $SHELL -l` then try again.
- On corporate/school devices, the official install script may be blocked.
- If browser login doesn't open on first run, manually paste the auth URL output by CLI into a browser.
- Personal accounts using Gemini CLI should confirm the June 18, 2026 transition timeline and complete Antigravity CLI installation and login beforehand.
- CLI is not required for any lab — if blocked, proceed with Antigravity IDE, VS Code, or AI Studio prompt flow.

### Antigravity workflow not visible

- Check if you opened a subfolder rather than the repository root.
- In Antigravity 2.0, verify the repository root folder is added to the Project.
- Open the Customizations panel in the Agent panel and check Rules, Workflows, Skills.
- If not auto-recognized, manually add the Markdown content from `.agents/workflows/` as project or Workspace workflows.
- In Antigravity CLI (`agy`), project workflows may not auto-register as slash commands. Reference the file directly like `@.agents/workflows/session-1-01-ollama-server-api.md`.
- For detailed settings, see [Google Antigravity 2.0 and CLI Preparation Guide](./07-google-antigravity.md).
