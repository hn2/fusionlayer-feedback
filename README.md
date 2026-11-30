# FusionLayer — Beta Feedback

This repository is for bug reports and product feedback during the FusionLayer
beta. It contains no source code — it is an issue tracker only.

**FusionLayer** (https://fusionlayer.app) is the 7-stage AI orchestration
engine behind [Inkfold](https://inkfold.app): cross-model memory graph,
privacy/redaction, and FinOps metering. It is also a standalone developer
product — an OpenAI-compatible REST API, a CLI (`fl`), and a coding-tool
context bridge (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, Copilot, MCP).

Product bugs in the Inkfold app go to
[hn2/inkfold-feedback](https://github.com/hn2/inkfold-feedback); file issues
here when they concern the **FusionLayer engine, dashboard, API, or CLI**.

## FusionLayer surfaces

| Surface | Where |
|---|---|
| Web dashboard | https://fusionlayer.app |
| REST / OpenAI-compatible API | developer endpoint (key required) |
| CLI | `fl` (install per the dashboard docs) |
| Coding-tool rule sync | `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, Cursor/Copilot/Cline/Codex/Continue |

## Reporting a bug

Open a new issue and choose the appropriate template. Please include:

1. Steps to reproduce (exact request/command and mode used)
2. Expected vs. actual behavior
3. Environment (surface, version, OS, model backend: BYOK / OpenRouter / Ollama)
4. Logs or screenshots, **after** checking they contain no private information

State the version string shown by the client you used (for example `1.2.3-beta`).

Do not post prompts, conversation content, personal data, API keys, access
tokens, or security/privacy reports publicly. See [SECURITY.md](SECURITY.md)
for the private-reporting rule.
