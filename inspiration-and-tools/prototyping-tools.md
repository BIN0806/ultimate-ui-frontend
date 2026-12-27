# Prototyping, Debugging & Tuning Tools

Companion developer tools that inspect live browser state, refine physics interactively, and catch visual regressions during implementation.

| Tool | URL / Repository | Primary Purpose | Where Documented |
|---|---|---|---|
| **Chrome DevTools MCP** | [`ChromeDevTools/chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 69 MCP/CLI primitives + 8 skills for live LCP/CLS traces, accessibility tree, cookies, memory leaks, and network profiling (`Claude: claude mcp add` / `Codex: codex mcp add`) | [`../upstream/ui-frontend/08-frontend-engineering/browser-inspection-and-live-debugging.md`](../upstream/ui-frontend/08-frontend-engineering/browser-inspection-and-live-debugging.md) |
| **DialKit** | [dialkit.dev](https://dialkit.dev) | Live on-screen parameter sliders that tune spring physics, durations, and CSS values directly back into code | [`../upstream/ui-frontend/06-motion-animation/animation-libraries-and-tuning.md`](../upstream/ui-frontend/06-motion-animation/animation-libraries-and-tuning.md) |
| **Agentation** | [agentation.com](https://agentation.com) | Point-and-click DOM visual annotations routed directly to coding agents via MCP | [`../upstream/ui-frontend/09-design-tools-references/developer-workflow-and-collaboration-tools.md`](../upstream/ui-frontend/09-design-tools-references/developer-workflow-and-collaboration-tools.md) |
| **img2threejs** | [`img2threejs/img2threejs`](https://github.com/img2threejs/img2threejs) | Pass-gated procedural Three.js 3D object reconstruction from a single reference photo | [`../upstream/ui-frontend/08-frontend-engineering/3d-webgl-and-img2threejs.md`](../upstream/ui-frontend/08-frontend-engineering/3d-webgl-and-img2threejs.md) |
| **Unslop Snapshot & Story Tools** | [`heydamir/unslop`](https://github.com/heydamir/unslop) | Playwright live-site snapshotter (`snapshot.mjs`) and optional before/after MP4 redline story generator (`story.mjs` + ffmpeg) | [`../anti-ai-slop/SKILL.md`](../anti-ai-slop/SKILL.md) |
| **Amoeba** | [useamoeba.com](https://useamoeba.com) | Multiplayer AI coding IDE coordinating team agents with Git worktree isolation | [`../upstream/ui-frontend/11-ai-agent-skills-workflows/agent-skill-ecosystems.md`](../upstream/ui-frontend/11-ai-agent-skills-workflows/agent-skill-ecosystems.md) |
