# Ollama and Gemma 4 Overview

[Back to main guide](../README.md)

## Ollama Overview

Ollama is a tool for downloading and running LLMs on your local computer. Once installed, you can use commands like `ollama run` and `ollama pull` in the terminal, and the local API server runs at `http://localhost:11434` by default.

In this event, we use Ollama for the following purposes:

- Pre-download Gemma 4 models to your laptop
- Run models locally without internet
- Simple chat testing from the terminal
- Connect to apps, scripts, and agent tools through the local API server

Ollama stores model files and settings under your home directory. Since model files can be large, please ensure at least 20GB, preferably 40GB or more of free disk space.

## Gemma 4 Overview

Gemma 4 is an open model family released by Google DeepMind. According to the official Google blog, Gemma 4 is designed for advanced reasoning, agentic workflows, code generation, multimodal input, and long context.

For this event, we'll use the following tags that can be run directly in Ollama:

| Model | Ollama Tag | Size | Context | Recommended Environment |
| --- | --- | ---: | ---: | --- |
| Gemma 4 E4B | `gemma4:e4b` | 9.6GB | 128K | Default recommended model |
| Gemma 4 E2B | `gemma4:e2b` | 7.2GB | 128K | For 8GB memory devices |
| Gemma 4 26B A4B | `gemma4:26b` | 18GB | 256K | 32GB+, performance experiments |
| Gemma 4 31B | `gemma4:31b` | 20GB | 256K | 36GB+, quality priority |

## Key Points

- `B` stands for Billion, meaning billions of parameters. `26B` does not mean 26GB file size.
- `26B A4B` is an MoE model — the full model is about 26B scale, but only about 4B parameters are active during generation.
- MoE models still need the full model file loaded in memory, so they are not as lightweight as a 4B model.
- `gemma4:latest` currently maps to the E4B family but may change in the future.
- For preparation, use explicit tags like `gemma4:e4b`, `gemma4:e2b`, `gemma4:26b`, `gemma4:31b`.
- The default model for this event is `gemma4:e4b`. Only use `gemma4:e2b` as an alternative on 8GB memory devices.

## Next Documents

- For model selection, see [Choosing the Right Gemma 4 Model for Your Computer](./02-model-selection.md)
- To start installation, see [Windows Installation Guide](./03-windows.md), [macOS Apple Silicon Installation Guide](./04-macos-apple-silicon.md), [macOS Intel Mac Installation Guide](./05-macos-intel.md)
- After installation, see [Ollama Server and API Testing](./06-server-api-test.md)
