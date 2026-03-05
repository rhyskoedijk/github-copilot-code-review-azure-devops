# Copilot AI Agent Instructions for This Codebase

## Project Overview
- **Purpose:** Azure DevOps extension for automated code review using GitHub Copilot CLI and multi-model AI (Claude, GPT-5, Gemini).
- **Core Flow:** Azure DevOps task bridges to Python (`review_code.py`), which fetches PR diffs, detects languages/frameworks, builds a skill-based prompt, and invokes Copilot CLI or Models API. Review results are posted as PR comments.
- **Skill System:** Review prompts are dynamically composed from `SKILL.md` and language/framework-specific rules in `tasks/GitHubCopilotCodeReviewTask/code-review-skill/references/`.

## Key Files & Structure
- `tasks/GitHubCopilotCodeReviewTask/index.ts` — Azure DevOps task entry, sets env vars, runs Python review engine.
- `tasks/GitHubCopilotCodeReviewTask/review_code.py` — Main review logic: diff fetch, skill prompt build, Copilot CLI invocation, result parsing, PR comment post.
- `tasks/GitHubCopilotCodeReviewTask/code-review-skill/` — Skill-based prompt system:
  - `SKILL.md` — Core review rules, output format, PR scope (diff-only review)
  - `references/` — Language/framework-specific review rules (e.g., `python.md`, `csharp.md`, `frontend.md`, `security.md`)
- `BUILD.md` — Build, test, and publish instructions (see below)
- `README.md` — User and configuration documentation

## Review Workflow (AI Agents)
- **Always review ONLY the diff** (see `SKILL.md`). Do not read or analyze entire files outside the diff.
- **Skill prompt composition:**
  - Always load: `SKILL.md`, `security.md`, `architecture.md`, `performance.md`
  - Add language/framework rules based on diff file extensions/content
- **Custom prompts** (via pipeline or `.copilot/review-prompt.txt`) override skill-based prompts.
- **Output:** Structured, actionable PR comments, categorized by finding type.

## Build, Test, and Debug
- **Install:** `npm install` in root and `tasks/GitHubCopilotCodeReviewTask/`
- **Build:** `npm run build` (compiles TypeScript)
- **Package:** `npm run package` or `npx tfx-cli extension create --manifest-globs vss-extension.json`
- **Test Python review:**
  - Set required env vars (see `BUILD.md`)
  - Run: `python3 tasks/GitHubCopilotCodeReviewTask/review_code.py`
- **Test Copilot CLI:**
  - Install: `npm install -g @github/copilot@latest`
  - Auth: `export COPILOT_GITHUB_TOKEN=...`
  - Run: `copilot --model claude-sonnet-4.5 -p "Review: ..." --allow-all-tools`

## Project-Specific Conventions
- **Diff-only review:** Never analyze code outside the PR diff (see `SKILL.md`).
- **Skill-based prompts:** Prompt is built from modular skill files, not a single static prompt.
- **Model fallback:** If Copilot CLI fails, fallback to GitHub Models API (see `review_code.py`).
- **Secrets:** All tokens must be Fine-Grained GitHub PATs (`github_pat_*`).
- **Pipeline integration:** Task expects certain env vars and pipeline config (see `README.md`).

## Examples
- To add a new review rule for a language, create a new `.md` in `code-review-skill/references/` and update logic in `review_code.py`.
- To test review logic locally, use the mock diff/test pattern in `BUILD.md`.

---
For more, see `README.md`, `BUILD.md`, and `SKILL.md`.
