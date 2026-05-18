# AL Project System

Project management for Ackroyd Lowrie, with fee proposal as the backbone.

## How it works

**Fee Proposal IS the project.** When you complete a fee proposal in the AL Fee Tool, click "Send to Project Management" — the proposal becomes a project with planned days per role per stage, programme months, total fee, and construction value. The project tracker then shows actual progress vs that fee proposal baseline.

## Pages

- `dashboard.html` — Project Management overview (default landing). Shows fee, planned days, construction value per project.
- `workflowmaxxer.html` — Fee Proposal hub linking to Site Analysis, Fee Tool, Quick Wizard
- `site-maxxer.html` — Site analysis (address, planning, conservation, listed, flood, TPOs)
- `fee-tool.html` — AL Fee Tool with "Send to Project Management" button
- `briefer.html` — Stage-by-stage briefing agent
- `tracker.html` — Project tracker — shows fee proposal baseline + RIBA stage progress
- `lessons.html` — Lessons Library
- `launch-guide.html` — Deployment + integration roadmap
- `project-tanner-street.html` / `project-hackney-wick.html` — Hand-crafted example projects

## Deploy via GitHub Pages

1. Create public repo (e.g. `al-tracker`)
2. Drop all HTML files in
3. Settings → Pages → Source: main, root → Save
4. Live in ~60s at `https://YOURUSERNAME.github.io/al-tracker/`

## Data

Persists in browser localStorage (key: `al_projects_v1`). Per device, per browser. For real multi-user persistence see launch-guide.html.
