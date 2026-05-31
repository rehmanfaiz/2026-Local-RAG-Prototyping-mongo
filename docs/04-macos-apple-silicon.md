# macOS Apple Silicon Installation Guide

[Back to main guide](../README.md)

## Target

- macOS 14 Sonoma or later
- Apple Silicon Mac
- Terminal usage

## 1. Check Your Mac

Run in Terminal:

```bash
uname -m
sw_vers -productVersion
```

If the result is `arm64`, you have an Apple Silicon Mac.

## 2. Python + uv Setup

If you're doing the Python hands-on, first complete the [Python + uv Installation Guide](./09-python-uv-setup.md).

Completion criteria:

- `uv --version` succeeds in Terminal
- `uv run python --version` succeeds in Terminal

## 3. Ollama Installation

Method A: Official App Installation

1. Go to https://ollama.com/download/mac.
2. Download `ollama.dmg` for macOS.
3. Open the DMG and move the Ollama app to the `Applications` folder.
4. Run the Ollama app once.
5. Allow the CLI path linking when prompted.

Method B: Terminal install command

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

For general preparation, Method A is more convenient.

## 4. Verify Installation

Open a new terminal and run:

```bash
ollama --version
```

## 5. Download Gemma 4 Model

Default preparation:

```bash
ollama pull gemma4:e4b
```

8GB memory devices:

```bash
ollama pull gemma4:e2b
```

For experimenting with larger models on 32GB+:

```bash
ollama pull gemma4:26b
```

## 6. Run Test

```bash
ollama run gemma4:e4b
```

When the prompt opens, enter the following:

```text
This is a setup test. Please summarize three advantages of Gemma 4.
```

To exit, type `/bye` or press `Ctrl + D`.

## 7. Next Steps

Once installation and run testing are complete, proceed to [Ollama Server and API Testing](./06-server-api-test.md).
