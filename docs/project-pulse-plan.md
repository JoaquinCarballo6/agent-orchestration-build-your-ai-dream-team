# Project Pulse — Implementation Plan

## 1. Overview / goal

Mona's team needs a lightweight **Project Pulse** dashboard (see `.github/project-pulse-brief.md`) so contributors can quickly see:
which projects are active, who owns each one, current status, recent activity, priority/risk, and a short contributor-friendly summary.

Deliverable: a small static app with no build step and no frameworks.

- `app/index.html` — page + inline script that fetches and renders data
- `app/styles.css` — polished card-based dashboard styling
- `app/project-data.json` — data with a top-level `projects` array
- `.vscode/launch.json` — **Run Project Pulse Dashboard** launch config; serves `app/` and opens `index.html` (not a directory listing)

Agents (`.github/agents/`): **Orchestrator** coordinates; **Planner** (this doc); **Designer** owns visual/UX/accessibility; **Coder** owns data, logic, and launch config. No agent stages, commits, or pushes.

## 2. Shared contract (decided up front so Designer and Coder can work in parallel)

**Data schema** (`app/project-data.json`):

    { "projects": [ {
        "name": "string",
        "owner": "string",
        "status": "on-track | at-risk | blocked | done",
        "recentActivity": "string (short sentence)",
        "priority": "high | medium | low",
        "summary": "string (optional, contributor-friendly)"
    } ] }

**Markup/class contract** (Coder emits; Designer styles):

    body
      header.site-header > h1 "Project Pulse" + p.subtitle
      main.dashboard#main
        section.summary-bar (aria-label="Status overview")   — counts per status
        section.project-grid (aria-label="Projects") > ul role="list"
          li > article.project-card[data-status][data-priority]
            h2.project-card__name
            p.project-card__owner
            span.status-badge.status--{on-track|at-risk|blocked|done}
            span.priority-badge.priority--{high|medium|low}
            p.project-card__activity   (recentActivity)
            p.project-card__summary    (optional)
        div.dashboard-message (role="status", aria-live="polite")  — loading / error / empty
      footer.site-footer

Any change to this contract must go through the Orchestrator and be communicated to both agents.

## 3. File assignments

| File | Owner | Purpose | Key contents |
| --- | --- | --- | --- |
| `app/project-data.json` | Coder | Source data | Strict JSON; top-level `projects`; 5–6 projects covering every `status` and `priority` value; all required fields `name`, `owner`, `status`, `recentActivity`, `priority`; optional `summary`. |
| `app/index.html` | Coder (markup direction from Designer) | Page structure + render logic | `<!doctype html>`, `lang="en"`, viewport meta, `<title>Project Pulse</title>`, `<h1>Project Pulse</h1>`, `<link rel="stylesheet" href="styles.css">`, inline `<script>` that runs `fetch("project-data.json")`, validates the shape, and renders one `.project-card` per project showing `status`, `recentActivity`, `priority`; loading/error/empty states; skip link. |
| `app/styles.css` | Designer | Visual design | CSS custom properties (colors, spacing, radius, shadow); `.dashboard` layout; `.project-card` with `border-radius` and `box-shadow`; status/priority badge variants; responsive grid (`repeat(auto-fill, minmax(280px, 1fr))`); `:focus-visible` styles; `prefers-reduced-motion`; WCAG AA contrast. |
| `.vscode/launch.json` | Coder | Run/preview | Strict JSON (no comments). One config `"name": "Run Project Pulse Dashboard"`, `"type": "node-terminal"`, `"request": "launch"`, `"command": "python3 -m http.server 5500"`, `"cwd": "${workspaceFolder}/app"`, `serverReadyAction` with `"pattern": "port ([0-9]+)"`, `"uriFormat": "http://localhost:%s/index.html"`, `"action": "openExternally"`. |

Do not modify `.vscode/tasks.json` or any `.github/` files.

## 4. Designer responsibilities

- Own `app/styles.css` entirely; style only the classes in §2.
- Give the Coder markup direction: semantic landmarks (`header`/`main`/`footer`), heading order (h1 → h2 per card), list semantics for cards, a skip link, and badge text that never relies on color alone (e.g. "At risk" text plus color).
- Visual direction: a polished dashboard rather than a bare page. Distinct header, summary bar, card grid, clear status badges, strong priority treatment (e.g. a left accent border on `.project-card[data-priority="high"]`), readable spacing, and a system font stack.
- Accessibility: text/badge contrast ≥ 4.5:1 (≥ 3:1 for large text and UI boundaries), visible `:focus-visible` outline, no motion without `prefers-reduced-motion` guard, readable at 200% zoom.
- Responsive: single column at ≤ 600px, multi-column grid above; no horizontal scroll at 320px.
- Phase 2: review the rendered `app/index.html` read-only and send any fixes to the Coder through the Orchestrator.

## 5. Coder responsibilities

- `app/project-data.json`: write data that matches the §2 schema, with realistic team projects.
- `app/index.html`: build the markup per §2 with an inline script (no extra JS file):
  - `fetch("project-data.json")` → check `response.ok` → parse → verify `Array.isArray(data.projects)`.
  - Render with `document.createElement` + `textContent` (no `innerHTML` with data, to prevent injection).
  - Map `status`/`priority` to readable labels and badge classes. Unknown values fall back to a neutral badge (`status--unknown` / `priority--unknown`) and show the raw text.
  - Fill in "—" for a missing field instead of throwing.
  - States: "Loading projects…", empty ("No projects yet"), and an error message that mentions serving via the launch config (covers opening via `file://`, where fetch fails).
- `.vscode/launch.json`: write the config per §3.
- Validate own files (§8 items 1–4) before reporting.

## 6. Dependencies

- D1: The **§2 contract** (schema + class names) blocks everything else. It's defined in this plan and the Orchestrator confirms it in Phase 0.
- D2: **`app/index.html` rendering depends on the data schema** (Coder writes `app/project-data.json` first, or at least in the same task).
- D3: **`app/styles.css` depends on the class contract**, not on `index.html` being finished.
- D4: **Designer markup review (Phase 2) depends on `app/index.html` and `app/styles.css` both existing.**
- D5: **Final validation depends on all four files**; the browser check needs `.vscode/launch.json`.
- `.vscode/launch.json` depends only on the `app/` directory path and `index.html` filename.

## 7. Parallel work decisions (phases)

**Phase 0 — sequential (Orchestrator):** Confirm the §2 contract with both agents. Reason: it's the only shared interface, and fixing it first removes data and class coupling.

**Phase 1 — parallel:**
- Designer → `app/styles.css`
- Coder → `app/project-data.json` → `app/index.html` (in order, because of D2), plus `.vscode/launch.json` (independent)

Why this is safe to run in parallel: the file scopes don't overlap, and the agents share only the fixed contract with no runtime data dependencies.

**Phase 2 — sequential:** The Designer reviews the integrated page (read-only) → the Coder applies markup/accessibility fixes in `app/index.html` → the Designer adjusts `app/styles.css` if needed. Reason: `index.html` has a single writer (the Coder), and review needs both files to exist.

**Phase 3 — sequential (Orchestrator):** Run the §8 validation and report to the learner. The learner handles all git operations.

## 8. Validation expectations

1. `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both succeed (strict JSON, no comments or trailing commas).
2. `app/project-data.json` has a top-level `projects` array; every entry has `name`, `owner`, `status`, `recentActivity`, `priority`.
3. `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
4. `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and a media query or responsive grid.
5. `.vscode/launch.json` contains `Run Project Pulse Dashboard`, `"cwd": "${workspaceFolder}/app"`, `index.html`, and `http://localhost:%s/index.html`.
6. Run **Run Project Pulse Dashboard** (Run and Debug). The browser opens `/index.html` showing the dashboard (not a directory listing). Also check with `curl -s localhost:5500/index.html` and `curl -s localhost:5500/project-data.json`.
7. Every project renders as a visible `.project-card` with status, recentActivity, and priority. Browser console has no errors, and the network tab shows no 404s.
8. Error path: renaming the JSON temporarily or opening via `file://` shows the friendly error message (revert afterward).
9. Accessibility: one `h1`; `header`/`main`/`footer` landmarks; skip link works; Tab order is logical with a visible focus ring; badges readable without color; contrast meets AA (DevTools/Lighthouse accessibility ≥ 90).
10. Responsive: no horizontal scroll at 320px, a single column on mobile, a multi-column grid on desktop, and readable at 200% zoom.
11. Stop the preview server after checking. No files outside §3 changed (`git status`).

## 9. Edge cases and risks

- **Opening via `file://`:** fetch is blocked there, so the page must show a helpful error message.
- **Missing fields, unknown enum values, or an empty array:** fall back gracefully (see §5).
- **Port 5500 already in use:** stop the other process; changing the port is fine because `serverReadyAction` reads it from the output.
- **`serverReadyAction` may not fire:** Python can buffer stdout, so the "Serving HTTP on … port 5500" line may never appear. `node-terminal` uses a real TTY, which usually avoids this. If it still fails, use `python3 -u -m http.server 5500`.
- **Codespaces:** `openExternally` goes through port forwarding, so confirm port 5500 is forwarded.

## 10. Open questions

- Should optional `summary` be shown on every card, or only when present? (Plan: only when present.)
- Is a status summary bar wanted, or just cards? (Plan includes it; low cost.)
- Should the launch type be `node-terminal` (built-in) or `debugpy` (needs the Python extension)? The plan assumes `node-terminal`.
