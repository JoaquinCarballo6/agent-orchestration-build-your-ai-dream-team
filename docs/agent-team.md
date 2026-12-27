# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents that will build Mona's Project Pulse dashboard. All agent definitions live in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks down the request, delegates to specialists with explicit file scopes, runs work in parallel only when scopes don't overlap, verifies the integrated result, and reports the outcome. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns an ordered plan with file assignments, dependencies, parallel/sequential work, edge cases, validation expectations, and open questions. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements code and logic within its assigned files, plus runnable-app support such as `.vscode/launch.json` (cwd `${workspaceFolder}/app`, opens `index.html`). Validates changes and reports risks. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, and visual design: polished dashboard styling with project cards, status badges, priority treatment, responsive layout, and `.dashboard` / `.project-card` CSS hooks. | `.github/agents/designer.agent.md` |

## Workflow

1. The Orchestrator asks the Planner for a plan.
1. The Orchestrator splits the plan into phases with non-overlapping file scopes.
1. Coder and Designer implement their assigned files.
1. The Orchestrator verifies the result and reports back.

No agent stages, commits, or pushes; I control all git operations through Copilot CLI prompts.
