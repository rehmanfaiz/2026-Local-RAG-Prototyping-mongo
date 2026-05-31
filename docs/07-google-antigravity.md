# Google Antigravity 2.0 and CLI Preparation Guide

[Back to main guide](../README.md)

## When should I read this document?

- When you might open and edit code during the event
- When you want to try Antigravity IDE instead of VS Code
- When you want to pre-install Antigravity 2.0's agent-first workspace
- When you want to try the Antigravity CLI in the terminal
- When you're using Gemini CLI and need to check the Antigravity CLI transition timeline

Antigravity is not required for running Ollama and Gemma 4. If you already have a code editor ready, you can use your existing editor.

## What is Google Antigravity?

Google Antigravity is Google's agent-first development platform. As of Google I/O 2026, Antigravity is best understood not as a single IDE, but as a product family consisting of a desktop app, an IDE, and a CLI.

### Terminology

- Antigravity 2.0: A standalone desktop app separate from the IDE. Manages multiple folders per Project, runs agents synchronously/asynchronously, and manages outputs and permissions.
- Antigravity IDE: A code editor app. Use Antigravity IDE or VS Code if you need to open and edit files directly or install editor extensions during the lab.
- Antigravity CLI, AGY CLI: Terminal UI launched with the `agy` command. Shares the same agent harness and key settings as Antigravity 2.0.
- Project: The boundary unit for agent conversations and permissions in Antigravity 2.0. Multiple folders or repositories can be linked to a single Project.
- Rules, Workflows, Skills: Agent customization files placed under `.agents/` in this repository. Rules are persistent rules, Workflows are repeatable execution procedures, Skills are task-specific knowledge and procedures.
- Plugins: Units for bundling and distributing skills, agents, rules, MCP servers, hooks, etc. in Antigravity CLI.

### When Antigravity CLI is a good fit

The official documentation describes Antigravity CLI as a lightweight terminal UI for Antigravity. It's the terminal surface for the same agent capabilities, well-suited for:

- When you prefer keyboard-centric work
- When you need to run agents in remote SSH environments
- When you need a lighter execution environment than an IDE
- When you want to handle terminal commands like `uv`, `ollama`, `git` and agent tasks in a single flow

Antigravity CLI and Antigravity 2.0 use the same agent harness and share core settings and permission configurations. However, conversation history is managed separately by default, so for event preparation, we recommend first getting one environment (CLI or desktop app) set up reliably.

## Antigravity 2.0 or IDE Common Preparation

1. Go to the official download page:

```text
https://antigravity.google/download
```

2. Download the installer for your operating system.
3. Run the app after installation.
4. Complete the first-run setup.
5. Verify you can log in with a usable Google account.
6. If using Antigravity 2.0, create a Project and add the event materials folder.
7. If using Antigravity IDE or an existing editor, verify you can open the event materials folder.

## Windows Installation

1. Go to https://antigravity.google/download.
2. Download the Windows installer.
3. Run the downloaded installer.
4. Launch Antigravity after installation completes.
5. Complete the first-run setup screen.
6. Log in with a usable Google account.
7. In Antigravity 2.0, add the event materials folder to a Project; in IDE, open the event materials folder.

On corporate/school devices, the installer or login step may be blocked by security policies. In that case, check admin rights or prepare a different personal device before the event.

## macOS Apple Silicon Installation

1. Go to https://antigravity.google/download.
2. Download the macOS installer for Apple Silicon Mac.
3. Open the downloaded DMG file.
4. Move the Antigravity app to the `Applications` folder.
5. Launch Antigravity from the `Applications` folder.
6. If macOS security prompt appears, verify it's from the official download and proceed to open.
7. Log in with a usable Google account.
8. In Antigravity 2.0, add the event materials folder to a Project; in IDE, open the event materials folder.

## macOS Intel Mac Installation

The Antigravity 2.0 desktop app lists macOS x86 as unsupported in the minimum requirements on the official download page. On Intel Mac, prepare Antigravity IDE or an existing code editor like VS Code.

On Intel Mac, Ollama/Gemma 4 execution is also CPU-only and may be slow. If memory is 8GB, running both Ollama and an editor may slow down the entire system, so we recommend the `gemma4:e2b` and lightweight editor combination.

## Linux Installation

Antigravity 2.0 supports Linux per the official download. However, this event's preparation documentation only covers Ollama/Gemma 4 local execution on Windows and macOS. For Linux, follow the official download page for Antigravity installation, and complete local model execution testing in your own environment beforehand.

## Antigravity CLI Installation

Antigravity CLI is a terminal UI launched with the `agy` command. The install script is downloaded from the official Antigravity domain, so it may be blocked by security policies on corporate/school devices.

If possible, log in to Antigravity 2.0 or Antigravity IDE first before running CLI. If a saved login session exists, CLI will quietly attempt authentication via the OS security keyring; otherwise it will open browser-based Google login.

If already installed, don't reinstall — just check the version:

```bash
agy --version
```

Mac/Linux:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy --version
agy
```

Windows PowerShell:

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
agy --version
agy
```

Windows CMD:

```cmd
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
agy --version
agy
```

In remote SSH environments, CLI will display an authentication URL. Paste this URL in your local browser to log in, then paste the issued auth code back into the terminal. To log out, run `/logout` in the CLI prompt.

## Antigravity CLI Basic Usage

Start Antigravity CLI by running `agy` from the folder you want to work in. Start from the event materials repository root so that `.agents/` settings and lab files are easy to find.

```bash
cd <event-materials-repo-root>
agy
```

On first run, you may see a Google login or onboarding screen. After login, type the following commands directly in the CLI prompt to check basic functionality:

```text
?
/usage
/permissions
/skills
/mcp
/tasks
```

Before the event, try this test prompt once. It's a read-only verification request that doesn't modify files:

```text
Read the file structure of the current folder and summarize only the items to check for Session 1 prerequisites. Do not modify any files.
```

### Common CLI Inputs

| Input | Purpose |
| --- | --- |
| `?` or `/usage` | Help and slash command list |
| `/permissions` | Choose agent autonomy level: `request-review`, `always-proceed`, `strict` |
| `/config` or `/settings` | Open CLI settings |
| `/model` | Choose default reasoning model |
| `/keybindings` | Edit keyboard shortcuts |
| `/skills` | View local/global skill list |
| `/mcp` | Check MCP server settings |
| `/tasks` | Check background task status |
| `/agents` | Check running subagent status |
| `/resume` | Reopen a previous conversation |
| `/rewind` or `/undo` | Roll back conversation to a previous point |
| `/open <path>` | Open file in external editor |
| `/logout` | Remove saved Google login session |
| `@` | File path autocomplete |
| `!<command>` | Request terminal command execution |

When permission requests appear, read the content and approve. Before the lab, keep default permission settings and follow the flow of checking what action the agent is trying to perform when it wants to modify files or execute commands. Do not use dangerous permission bypass options during the lab.

### Settings File Location

Antigravity CLI settings are stored in the home directory. Personal settings files are not committed to the event materials repository.

```text
~/.gemini/antigravity-cli/settings.json
~/.gemini/antigravity-cli/keybindings.json
~/.gemini/antigravity-cli/plugins/<plugin_name>/
```

Terminal sandbox and other execution safety settings can be adjusted in `settings.json` or `/config`. During event preparation, keep defaults and verify command content each time an execution request appears.

## First-Run Setup

First-run setup may include:

- Import existing VS Code or Cursor settings
- Start with fresh settings
- Choose editor theme
- Configure Agent usage mode
- Choose whether to install extensions
- Create Antigravity 2.0 Project or add folders
- Choose whether to keep Antigravity IDE

If this is your first time, starting with fresh settings is fine. If you have extensive VS Code settings, you can import them. Antigravity 2.0 is not an IDE, so if you need editor features, prepare Antigravity IDE or your existing editor alongside it.

## Rules, Workflows, Skills Configuration

When you open this repository in Antigravity, you can use the event lab settings. If you only open a subfolder instead of the repository root, it may not find `.agents/` settings — so open this repository root whenever possible. In Antigravity 2.0, add this repository root as a folder in your Project.

```text
.agents/
├── rules/
├── workflows/
└── skills/
```

Rules and Workflows can be viewed or added in the Customizations panel of the Agent panel. If this repository's files don't appear automatically, add them as project or Workspace items from the same panel.

### Rules

Rules are files containing constraints and coding styles the Agent should always follow.

For this lab, we use the following files:

```text
.agents/rules/rules.md
.agents/rules/session-1-common-rules.md
```

`rules.md` is the always-applied common rule, and `session-1-common-rules.md` is a copy for easy pasting when manually configuring in the UI.

This repository uses `.agents/rules` as the default Antigravity settings location. To avoid confusion with materials using the older `.agent/rules`, event materials use only `.agents/` as the standard.

Personal rules that apply to all workspaces can be placed as a global rule:

```text
~/.gemini/GEMINI.md
```

Rule activation modes:

- Manual: Used only when explicitly mentioned in Agent input
- Always On: Always applied
- Model Decision: Model decides whether to apply based on description
- Glob: Applied when file patterns like `*.py`, `src/**/*.ts` match

Keep each Rules file under 12,000 characters. If you need to reference other files, you can link them within the rule file using `@filename` format.

### Workflows

Workflows are repeatable task procedures saved as Markdown that the Agent executes as-is. In Antigravity 2.0 or IDE, workflows may appear as slash commands, but in Antigravity CLI (`agy`), `.agents/workflows/*.md` files may not auto-register as slash commands.

For this lab, we use Session 1 workflows under `.agents/workflows/`:

```text
.agents/workflows/session-1-01-ollama-server-api.md
.agents/workflows/session-1-02-adk-ollama.md
```

In Antigravity 2.0 or IDE, if workflow slash commands are visible, execute them by the filename without `.md`:

```text
/session-1-01-ollama-server-api
/session-1-02-adk-ollama
```

In Antigravity CLI (`agy`), if you get `No matches`, reference the workflow file directly instead of using slash commands:

```text
@.agents/workflows/session-1-01-ollama-server-api.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

```text
@.agents/workflows/session-1-02-adk-ollama.md
Execute the instructions in this workflow file exactly as written. Start without asking additional questions.
```

In Antigravity 2.0 or IDE, if Workflows are not visible, add them in the Customizations panel as project or Workspace workflows by pasting the file contents.

Keep Workflow files under 12,000 characters. If you need multiple repeatable procedures, split them into purpose-specific workflows rather than one long workflow.

### Skills

Skills are folders containing knowledge and procedures for handling specific tasks well. This repository's skills are located at:

```text
.agents/skills/<skill-name>/SKILL.md
```

This repository includes a skill for the Session 1 Python hands-on:

```text
.agents/skills/gemma4-python-hands-on/SKILL.md
```

`SKILL.md` requires YAML frontmatter. `description` is required and serves as a hint for the Agent to decide when to read the skill.

```markdown
---
name: my-skill
description: Helps with a specific task.
---

# My Skill

Instructions for the agent go here.
```

Global skills can be used across workspaces, but for event labs we recommend using skills within the repository for per-project behavior:

```text
~/.gemini/antigravity/skills/<skill-name>/
```

Antigravity CLI's personal settings, shortcuts, and plugin files are stored under `~/.gemini/antigravity-cli/` in the home directory. They are not placed in the event materials repository.

### Configuration Notes

- Do not put actual API keys, tokens, or passwords in rules, workflows, or skills.
- Do not hardcode paths or account information that varies by local environment.
- Put repeatable procedures in workflows, long-term rules in rules, and task-specific knowledge in skills.
- After modifying settings, open a new Agent conversation or reopen the Project/workspace to verify the changes are reflected.

## Transitioning from Gemini CLI to Antigravity CLI

As of the May 19, 2026 announcement, Antigravity CLI is available to everyone. For personal accounts using Google AI Pro/Ultra or free Gemini Code Assist for individuals, starting June 18, 2026, Gemini CLI and Gemini Code Assist IDE extensions will stop processing requests. Gemini Code Assist Standard/Enterprise and Google Cloud-based enterprise environments follow separate policies — follow your organization's guidance.

If you're already using Gemini CLI, verify the following before the event:

- Antigravity CLI installation and `agy --version` confirmation
- First `agy` run and Google login confirmation
- Whether to import existing Gemini CLI skills, MCP servers, and settings
- Verify basic slash commands like `?`, `/usage`, `/permissions`, `/skills`, `/mcp`, `/tasks` work in CLI

## Pre-event Verification

- If using Antigravity 2.0 or IDE, app launch succeeds
- Successfully logged in with a usable Google account
- First-run setup completed
- If using Antigravity 2.0, added event materials folder to Project
- If using Antigravity IDE or existing editor, successfully opened event materials folder
- If using Antigravity CLI, `agy --version` succeeds
- If using Antigravity CLI, `?`, `/usage`, `/permissions`, `/skills`, `/mcp`, `/tasks` input succeeds
- `.agents/rules`, `.agents/workflows`, `.agents/skills` recognized
- If using Antigravity 2.0 or IDE, Python hands-on workflow slash commands verified
- If using Antigravity CLI, `.agents/workflows/*.md` file reference prompt execution verified

If Antigravity installation or login is difficult, you can prepare an existing code editor like VS Code. The core preparation in this document is Ollama installation, Gemma 4 model download, and API testing.

## Official Reference Links

- Google Antigravity Download: https://antigravity.google/download
- Introducing Google Antigravity 2.0: https://antigravity.google/blog/introducing-google-antigravity-2-0
- Google Antigravity CLI: https://antigravity.google/blog/introducing-google-antigravity-cli
- Transitioning from Gemini CLI to Antigravity CLI: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- Antigravity 2.0 Overview: https://antigravity.google/docs/overview
- Antigravity CLI Overview: https://antigravity.google/docs/cli-overview
- Antigravity CLI Getting Started: https://antigravity.google/docs/cli-getting-started
- Antigravity CLI Using AGY CLI: https://antigravity.google/docs/cli-using
- Antigravity CLI Features: https://antigravity.google/docs/cli-features
- Google Antigravity Rules / Workflows: https://antigravity.google/docs/rules-workflows
- Google Antigravity Skills: https://antigravity.google/docs/skills
