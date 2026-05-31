# macOS Intel Mac Installation Guide

[Back to main guide](../README.md)

## Target

- macOS 14 Sonoma or later
- Intel Mac
- CPU-only per Ollama

Ollama's official macOS documentation indicates CPU/GPU support for Apple M series, and CPU-only for x86 Macs. This doesn't mean Intel Macs have no GPU, but you should not expect GPU acceleration from Ollama.

Intel Macs may be significantly slower for local LLM execution compared to Apple Silicon Macs. Devices with 16GB+ should prepare the default event model `gemma4:e4b`, while only 8GB devices should prepare `gemma4:e2b`.

## 1. Check Your Mac

Run in Terminal:

```bash
uname -m
sw_vers -productVersion
```

If the result is `x86_64`, you have an Intel Mac.

If your macOS version is below 14 and cannot be updated, it may not meet Ollama's latest installation requirements. If possible, prepare a different laptop.

## 2. Python + uv Setup

If you're doing the Python hands-on, first complete the [Python + uv Installation Guide](./09-python-uv-setup.md).

Completion criteria:

- `uv --version` succeeds in Terminal
- `uv run python --version` succeeds in Terminal

## 3. Ollama Installation

1. Go to https://ollama.com/download/mac.
2. Download `ollama.dmg` for macOS.
3. Open the DMG and move the Ollama app to the `Applications` folder.
4. Run the Ollama app once.
5. Allow the CLI path linking when prompted.

## 4. Verify Installation

```bash
ollama --version
```

## 5. Download Gemma 4 Model

```bash
ollama pull gemma4:e4b
```

8GB memory devices:

```bash
ollama pull gemma4:e2b
```

## 6. Run Test

```bash
ollama run gemma4:e4b
```

When the prompt opens, enter the following:

```text
This is a setup test. Please respond in one sentence.
```

Slow responses on Intel Mac are normal. When testing, close browser tabs, video conferencing apps, and heavy development tools as much as possible, and connect the power adapter.

## 7. Next Steps

Once installation and run testing are complete, proceed to [Ollama Server and API Testing](./06-server-api-test.md).
