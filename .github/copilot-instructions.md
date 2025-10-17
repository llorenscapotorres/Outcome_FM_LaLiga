<!--
Automatic guidance file for AI coding agents working on this repository.
This repo currently contains no source files at the time this note was generated.
The instructions below are strictly based on the repository snapshot and
contain explicit, discoverable steps an agent can take to become productive.
-->
# .github/copilot-instructions.md

Repository snapshot
- Path: `c:/Users/Usuario/Documents/Quiniela_Predict`
- Detected state: no source files, manifests, or docs were found in the workspace when this file was generated.

What an AI agent must do first (concrete, verifiable steps)
1. Inventory the repository for common entry points and data. Run a file search and list top-level files. If you cannot run shell commands, return the result of a recursive file listing API.

   Example PowerShell commands (optional):

   ```powershell
   # List all files
   Get-ChildItem -Path . -Recurse -File | Select-Object -ExpandProperty FullName

   # Search for common manifests (Python/Node/.NET/etc.)
   Get-ChildItem -Path . -Recurse -File -Include package.json,requirements.txt,pyproject.toml,setup.py,*.csproj
   ```

2. If files appear, prioritize reading these in order: `README.md`, manifest files (`package.json`, `requirements.txt`, `pyproject.toml`, `*.csproj`), `src/` or `app/`, `notebooks/`, `data/`, `models/`, and `tests/`. Report back the first non-empty file you find.

Conventions & expectations (only what's discoverable or safe to assume)
- Project name: "Quiniela_Predict" — likely a prediction/ML project. Expect directories like `src/`, `notebooks/`, `data/`, `models/`, `tests/` but only create them after confirming with the user.
- Use PowerShell on Windows for example commands and scripts unless a different shell is found in the repo (e.g., bash scripts).

Build / test / debug checklist (how to discover the right commands)
- Look for language manifests first: `package.json` -> use `npm install` / `npm test`; `requirements.txt` or `pyproject.toml` -> use `python -m pip install -r requirements.txt` / `pytest`; `.csproj` -> use `dotnet restore` / `dotnet test`.
- If no manifests exist, do not assume a build system — ask the maintainer which language/runtime to scaffold for.

Integration points & data sources
- Search for `data/`, `datasets/`, `models/`, `.env`, or `config.*` files to find external integration points (datastores, APIs, trained models). If present, extract connection strings or API hostnames only if non-secret and documented.

When creating code or scaffolding
- Ask before adding large scaffolding. If the user requests a minimal starter, create a slim layout with: `README.md`, `src/` (empty), `requirements.txt` or `package.json` (minimal), and `tests/` (one smoke test).
- Name the main package `quiniela_predict` (Python) or `quiniela-predict` (Node) to match repository name.

Merging / editing guidance for future agents
- If you detect an existing `.github/copilot-instructions.md`, preserve factual repository-specific lines and only update movement items (commands, file lists) after re-checking the workspace. Avoid removing any maintainer-provided notes.

What I could not discover
- No source files, manifests, or READMEs were present at generation time. Therefore, any language, framework, or CI details are unknown. Ask the repository owner these questions before implementing language-specific changes:
  - What is the primary language/runtime? (Python/Node/.NET/other)
  - Where is the primary data source located? (local `data/` folder, remote DB, API)
  - Do you want a minimal scaffold or will you provide starter files?

Next steps (actionable for the human or subsequent agent)
1. If you are the maintainer: drop a README.md or a manifest file to indicate the primary language. The agent will re-run the inventory and produce language-specific guidance.
2. If you want me to scaffold a minimal starting project (Python or Node), tell me which language and I will create a small, runnable starter and tests.

Feedback
Please review this file and tell me what is missing or incorrect. I will iterate the instructions after you provide at least the primary language and whether you prefer a minimal scaffold.
