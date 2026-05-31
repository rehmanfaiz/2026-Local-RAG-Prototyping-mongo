# Python + uv Installation Guide

[Back to main guide](../README.md)

For the Python hands-on lab, we use `uv` to prepare the Python execution environment and packages. Installing for the first time on the venue network may take time, so please complete `uv` installation and Python execution verification before the event.

`uv` can install and manage Python directly. It's fine if Python is already installed, and you can also prepare from scratch using the procedure below.

## Target

- Windows 10 22H2 or later, PowerShell
- macOS Apple Silicon Mac
- macOS Intel Mac

## 1. Check If Already Installed

Run in Windows PowerShell or macOS Terminal:

```bash
uv --version
uv run python --version
```

If both commands show a version number, `uv` and Python execution are ready.

## 2. Windows PowerShell Installation

Run in PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

After installation, close PowerShell and open a new window, then verify:

```powershell
uv --version
uv python install 3.12
uv run --python 3.12 python --version
```

On corporate/school devices where script execution is blocked, you can install with the Windows package manager `winget`:

```powershell
winget install --id=astral-sh.uv -e
```

If `winget` is also blocked, installation may be restricted by admin policies. Check admin rights or prepare a personal device before the event.

## 3. macOS Installation

Run in Terminal:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

After installation, close the terminal and open a new one, or restart the shell with:

```bash
exec $SHELL -l
```

Then verify:

```bash
uv --version
uv python install 3.12
uv run --python 3.12 python --version
```

If you already use Homebrew, you can also install with:

```bash
brew install uv
```

## 4. Verify Lab Package Installation

The command below installs the `httpx` package in a temporary execution environment and verifies Python import. This is for confirming network and Python package installation work before the event.

```bash
uv run --python 3.12 --with httpx python -c "import httpx; print('uv ok')"
```

If `uv ok` is printed, you're ready to install lab Python packages.

## 5. Common Issues

### `uv` command not found

- Close PowerShell or Terminal completely and open a new window, then try again.
- On macOS, run `exec $SHELL -l` then check again.
- If it still doesn't work, run the installation command once more.

### Python version check fails

First explicitly install Python 3.12:

```bash
uv python install 3.12
uv run --python 3.12 python --version
```

### Installation blocked on corporate/school devices

Security policies may restrict internet script execution, `winget`, or Homebrew installation. Check admin rights or prepare a personal device before the event.
