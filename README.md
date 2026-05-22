# PAUL Cursor Plugin

Installable bundle for colleagues using **Cursor Desktop** or the **Agents** window. Includes production MCP server config and the seven PAUL workflow skills for employer and instructor authoring.

## What's included

### MCP servers (production)

| ID | Purpose |
|----|---------|
| `paul-canvas` | Canvas LMS — courses, modules, external pages |
| `paul-concept` | Concept lessons and sprint tutorials |
| `paul-skills` | Employer competency profiles |
| `paul-learner` | Learner adaptive paths and evidence |

All servers use `mcp-remote` against PAUL production endpoints (`mcp-*.conceptlearning.app`) and **OAuth 2.1** via [paul.conceptlearning.app](https://paul.conceptlearning.app). No shared API tokens — each user authorizes their own account.

### Agent skills

**Employer workflow**

| Skill | Use when |
|-------|----------|
| `employer-profile-author` | Create or refine a draft competency profile from a role title or JD |
| `employer-concept-gap-resolver` | Fill missing PAL concepts that block profile authoring |
| `employer-profile-publisher` | Review readiness and publish an approved profile |

**Instructor workflow**

| Skill | Use when |
|-------|----------|
| `instructor-curriculum-scoper` | Scope a curriculum plan from a published employer profile |
| `instructor-curriculum-author` | Draft the sprint-by-sprint tutorial pathway |
| `instructor-content-gap-resolver` | Generate missing tutorials or concept lessons |
| `instructor-curriculum-publisher` | Review readiness and publish curriculum artifacts |

Invoke skills in Agent chat with `/skill-name` or `@skill-name`.

## Prerequisites

1. **PAUL account** — invitation-only beta. See [docs/mcp-oauth-tester-onboarding.md](../docs/mcp-oauth-tester-onboarding.md) for access.
2. **Node.js 18+** — `mcp-remote` runs via `npx`.
3. **Cursor** — recent build with MCP and skills support.

## Install

### Option 1 — Local plugin (recommended for testing)

1. Symlink or copy this folder to Cursor's local plugins directory:

   ```bash
   mkdir -p ~/.cursor/plugins/local
   ln -sf "$(pwd)/paul-cursor-plugin" ~/.cursor/plugins/local/paul-cursor-plugin
   ```

   From a clone elsewhere on disk, use the absolute path to this folder:

   ```bash
   ln -sf "$HOME/EdTechForLearning/PAUL_Workspace/paul-cursor-plugin" ~/.cursor/plugins/local/paul-cursor-plugin
   ```

2. **Restart Cursor** (or Reload Window).

3. Open **Settings → Plugins** and confirm **PAUL Learning Platform** appears.

4. Open **Settings → Tools & MCP** and enable the four `paul-*` servers.

### Option 2 — Team marketplace (recommended for teams)

If your org has Cursor Teams/Enterprise:

1. Push this repo (or a fork containing `paul-cursor-plugin/`) to GitHub.
2. In the Cursor team dashboard, add the repo as a **team marketplace** plugin source.
3. Colleagues install **PAUL Learning Platform** from **Settings → Plugins**.

### Option 3 — Manual install (no plugin UI)

**MCP config** — merge `mcp.json` from this folder into `~/.cursor/mcp.json`, or copy the live snippet from [Settings → MCP Access](https://paul.conceptlearning.app/settings/mcp-access) while logged in.

**Skills** — copy the `skills/` subfolders into `~/.cursor/skills/`:

```bash
cp -R paul-cursor-plugin/skills/* ~/.cursor/skills/
```

Restart Cursor after either step.

## First-time authorization

The first time an agent calls a PAUL MCP tool:

1. `mcp-remote` opens your browser.
2. Log in to PAUL if needed.
3. On the consent screen, choose your role (**Learner**, **Instructor**, or **Employer**).
4. Click **Approve and connect**.

One approval covers all four servers. Revoke sessions anytime at [Settings → MCP Access](https://paul.conceptlearning.app/settings/mcp-access).

## Smoke tests

**MCP connectivity**

```text
Use the PAUL Learner MCP server to list job profiles I can target.
```

**Employer skill**

```text
/employer-profile-author

Create a job profile for an AI Product Engineer.
```

**Instructor skill**

```text
/instructor-curriculum-scoper

Build curriculum for the AI Product Engineer profile.
```

For full acceptance prompts, see [SkillFirstClaudeTestPromptSequence.md](../SkillFirstClaudeTestPromptSequence.md).

## Workflow guides

- Employer journey: [docs/21-employer-agent-skills-journey.md](../docs/21-employer-agent-skills-journey.md)
- Instructor journey: [docs/22-instructor-agent-skills-journey.md](../docs/22-instructor-agent-skills-journey.md)
- OAuth onboarding: [docs/mcp-oauth-tester-onboarding.md](../docs/mcp-oauth-tester-onboarding.md)

## Local development (engineers)

This plugin targets **production** MCP URLs. For local servers on ports 3100–3103, temporarily swap `mcp.json` entries to `http://localhost:3100/api/mcp` (and 3101–3103) in a personal override — do not commit localhost URLs to the shared plugin bundle.

If this repo is open as a workspace, project [`.cursor/mcp.json`](../.cursor/mcp.json) and the plugin may both define the same `paul-*` server names; **project config wins**. To test the plugin in isolation, rename `.cursor/mcp.json` briefly and reload Cursor.

## Updating the plugin

Skills in this folder are copies of [`.agents/skills/`](../.agents/skills/). When workflow skills change upstream, refresh the bundle:

```bash
for skill in employer-profile-author employer-concept-gap-resolver employer-profile-publisher \
  instructor-curriculum-scoper instructor-curriculum-author instructor-content-gap-resolver \
  instructor-curriculum-publisher; do
  rm -rf "paul-cursor-plugin/skills/$skill"
  cp -R ".agents/skills/$skill" "paul-cursor-plugin/skills/"
done
```

Bump `version` in `.cursor-plugin/plugin.json` when you ship updates to colleagues.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| MCP servers missing after install | Restart Cursor; check **Settings → Tools & MCP** |
| Browser doesn't open on first call | Ensure `npx mcp-remote` works in a terminal; check MCP Logs in Output panel |
| 401 / unauthorized | Re-authorize via a new agent prompt, or revoke and reconnect at MCP Access |
| Skills not found | Confirm skill folders are under `~/.cursor/skills/` or the plugin `skills/` directory; try `/employer-profile-author` explicitly |
| Unsure if MCP comes from plugin or project | Check **Output → MCP Logs** for the hostname (`mcp-*.conceptlearning.app`), or temporarily rename `.cursor/mcp.json` and reload |
| Plugin missing in Settings | Verify the symlink target exists: `readlink ~/.cursor/plugins/local/paul-cursor-plugin` |
| Canvas tools fail | Connect your Canvas token at [Settings → Canvas](https://paul.conceptlearning.app/settings/canvas) |

## Layout

```text
paul-cursor-plugin/
├── .cursor-plugin/
│   └── plugin.json       # Cursor plugin manifest
├── mcp.json              # Production MCP server config
├── skills/               # Seven PAUL workflow skills (+ references)
└── README.md             # This file
```
