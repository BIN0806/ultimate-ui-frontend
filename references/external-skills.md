# External & Local Skills Installation Guide

Simply storing a `SKILL.md` file inside a repository directory **does not automatically register it** in every AI coding agent. Each client scans specific global or project-scoped skill directories (or plugin marketplaces).

All local routing skills in `ultimate-ui-frontend` follow the open [Agent Skills specification](https://agentskills.io/specification) (`name` matches parent directory, YAML frontmatter with `name` + `description`).

---

## 1. Local Skills Included in `ultimate-ui-frontend`

- `aesthetics/` -> `aesthetics`
- `backgrounds-and-textures/` -> `backgrounds-and-textures`
- `ux-psychology/` -> `ux-psychology`
- `motion-and-animation/` -> `motion-and-animation`
- `design-systems/` -> `design-systems`
- `copywriting/` -> `copywriting`
- `anti-ai-slop/` -> `anti-ai-slop`

Plus the four verbatim skills bundled in the initialized submodule:
`upstream/ui-frontend/11-ai-agent-skills-workflows/skills/{design-styles,ux-principles,text-animations,unslop-writing}`

---

## 2. Registering Skills in Compatible Agents

> [!TIP]
> Prefer **symlinks** or selective copying into your target client's discovery directory so updates pull cleanly when you update this repo. Avoid installing both a plugin version and a manual file copy of the exact same skill simultaneously, or agents may load duplicates.

### Claude Code
- **Global skills:** `~/.claude/skills/<skill-name>/SKILL.md`
- **Project-local skills:** `.claude/skills/<skill-name>/SKILL.md`
- **External upstream plugin installs (verified commands):**
  ```bash
  # Heydamir Unslop (CC BY 4.0)
  claude plugin install unslop --marketplace heydamir/unslop

  # Charles UX & Animation (MIT)
  npx skills add LemonFace0309/charles-skills --skill charles-ux-animation

  # Anthropic Frontend Design (Apache-2.0)
  npx skills add https://github.com/anthropics/skills --skill frontend-design

  # Vercel Web Design Guidelines / React Best Practices
  npx skills add vercel-labs/agent-skills --skill web-design-guidelines
  ```

### OpenAI Codex
- **Global skills:** `~/.agents/skills/<skill-name>/SKILL.md`
- **Project-local skills:** `.agents/skills/<skill-name>/SKILL.md`
- **Upstream direct installs:**
  ```bash
  npx skills add LemonFace0309/charles-skills --skill charles-ux-animation
  # or in Codex:
  # $skill-installer install https://github.com/heydamir/unslop/tree/main/skills/unslop
  ```

### Cursor
- **Project / Global Agent Skills (`skills` CLI):**
  ```bash
  npx skills add https://github.com/anthropics/skills --skill frontend-design -a cursor
  ```
- Or link local `ultimate-ui-frontend` skill folders into `.agents/skills/` (or Cursor rules/skills paths per your workspace config) and reference `AGENTS.md` in project rules.

### Google Antigravity / Gemini CLI
- **Global skills:** `~/.gemini/config/skills/<skill-name>/SKILL.md`
- **Project-local skills:** `.agent/skills/<skill-name>/SKILL.md` or `.agents/skills/<skill-name>/SKILL.md`

### Using `ultimate-ui-frontend` Without Global Installation
Any agent inspecting a repository alongside `ultimate-ui-frontend` can read [`../AGENTS.md`](../AGENTS.md) and [`../index/task-router.md`](../index/task-router.md) directly on demand, loading only the specific `SKILL.md` and guides required for the active request.
