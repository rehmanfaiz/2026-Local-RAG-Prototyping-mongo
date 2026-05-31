# Windows Installation Guide

[Back to main guide](../README.md)

## Target

- Windows 10 22H2 or later
- PowerShell recommended
- If you have an NVIDIA or AMD GPU, install the latest drivers

## 1. Python + uv Setup

If you're doing the Python hands-on, first complete the [Python + uv Installation Guide](./09-python-uv-setup.md).

Completion criteria:

- `uv --version` succeeds in PowerShell
- `uv run python --version` succeeds in PowerShell

## 2. Ollama Installation

Method A: Official Installer

1. Go to https://ollama.com/download/windows.
2. Download `OllamaSetup.exe`.
3. Run the installer.
4. Open a new PowerShell window after installation.

Method B: PowerShell install command

```powershell
irm https://ollama.com/install.ps1 | iex
```

On corporate/school devices, script execution may be blocked by security policies. In that case, use Method A's installer.

## 3. Verify Installation

Run in PowerShell:

```powershell
ollama --version
```

If a version number is displayed, installation is complete. If you get a "command not found" message, close PowerShell and open a new window, then try again.

## 4. Download Gemma 4 Model

Default preparation:

```powershell
ollama pull gemma4:e4b
```

8GB memory devices:

```powershell
ollama pull gemma4:e2b
```

For experimenting with larger models on 32GB+:

```powershell
ollama pull gemma4:26b
```

## 5. Run Test

```powershell
ollama run gemma4:e4b
```

When the prompt opens, enter the following:

```text
This is a setup test. Please explain what Ollama is in one sentence.
```

To exit, type `/bye` or press `Ctrl + D`.

## 6. Next Steps

Once installation and run testing are complete, proceed to [Ollama Server and API Testing](./06-server-api-test.md).
