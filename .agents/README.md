# Antigravity Rules, Workflows, and Skills

This folder contains lab settings for use as workspace rules, workflows, and skills in Google Antigravity.

## Rules

- `rules/rules.md`: Workspace rule that Antigravity always applies
- `rules/session-1-common-rules.md`: Copy of Session 1 common rules for manual configuration

## Workflows

- `workflows/session-1-01-ollama-server-api.md`: Generate Ollama local server API call code
- `workflows/session-1-02-adk-ollama.md`: Generate ADK agent code for calling Ollama local Gemma 4

## Skills

- `skills/gemma4-python-hands-on/SKILL.md`: Working knowledge for Session 1 Python hands-on generation and review

Workflows are executed as slash commands, and skills help the Agent reference task context and review criteria. If skills don't seem to apply automatically, include `referencing the gemma4-python-hands-on skill` directly in your Agent request.

When you open this repository root in Antigravity, it can be used as workspace settings. If creating manually in the UI, paste the file contents into Rules, Workflows, and Skills respectively.
