# Choosing the Right Gemma 4 Model for Your Computer

[Back to main guide](../README.md)

## Summary

The default model for this event is `gemma4:e4b`. Only prepare `gemma4:e2b` as an alternative on 8GB memory devices. It's important to download the appropriate model for your device before the event — do not download it for the first time at the venue.

| Device | Default Recommendation | Additional Option | Notes |
| --- | --- | --- | --- |
| Windows 8GB | `gemma4:e2b` | None | May be very slow. 16GB+ recommended if possible |
| Windows 16GB | `gemma4:e4b` | None | Default recommendation |
| Windows 32GB+ | `gemma4:e4b` | `gemma4:26b` | Also check GPU/VRAM |
| Apple Silicon Mac 8GB | `gemma4:e2b` | None | Reduce browser tabs and heavy apps |
| Apple Silicon Mac 16GB | `gemma4:e4b` | None | Default recommendation |
| Apple Silicon Mac 32GB+ | `gemma4:e4b` | `gemma4:26b` or `gemma4:31b` | Must test larger models before the event |
| Intel Mac 8GB | `gemma4:e2b` | None | CPU-only per Ollama — may be very slow |
| Intel Mac 16GB+ | `gemma4:e4b` | None | CPU-only — responses may be slow |

## Per-Model Preparation Guide

### `gemma4:e2b`

Alternative model for 8GB memory devices.

- 8GB devices
- When downloading large models is a concern

### `gemma4:e4b`

Default recommended model for this event.

- Windows 16GB+
- Apple Silicon Mac 16GB+
- Intel Mac 16GB+
- When you want slightly better answer quality than E2B

### `gemma4:26b`

Larger model for experimentation on 32GB+ devices.

- When you have sufficient memory and disk space
- When you can test the larger model before the event
- When you want to explore better performance and quality

### `gemma4:31b`

Quality-priority model for 36GB+ devices.

- Not recommended for general preparation.
- Must complete download and testing before the event.

## Model Selection Notes

- Do not download large models for the first time at the event venue.
- 8GB devices may be very slow even with smaller models.
- Intel Mac is CPU-only per Ollama's official macOS support. This doesn't mean the Mac has no GPU, but you should not expect GPU acceleration from Ollama.
- On Windows, even with a dedicated GPU, large model execution may be slow or fail if VRAM is insufficient.
- Use explicit tags instead of `gemma4:latest`.

## Next Documents

- [Windows Installation Guide](./03-windows.md)
- [macOS Apple Silicon Installation Guide](./04-macos-apple-silicon.md)
- [macOS Intel Mac Installation Guide](./05-macos-intel.md)
