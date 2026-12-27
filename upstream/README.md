# Upstream Repositories

This directory hosts substantial external repositories integrated via Git submodules rather than duplicating their files locally.

## Active Submodules

| Path | Upstream Repository | Pinned Commit | Purpose | Documentation |
|---|---|---|---|---|
| `upstream/ui-frontend/` | [`BIN0806/ui-frontend`](https://github.com/BIN0806/ui-frontend) | `4a974f5a2681d21ea1580c0d595fc7b53e4aa76a` | 11 frontend design disciplines, `INDEX.md` / `INDEX.json`, `SOURCE_REGISTRY.md`, and 4 verbatim skills (`design-styles`, `ux-principles`, `text-animations`, `unslop-writing` + `clean.py`) | [`ui-frontend/README.md`](ui-frontend/README.md) |

## Activation & Usage

Consult files under `upstream/ui-frontend/` when a task router, discipline guide, or local skill directs you to a verbatim skill recipe or upstream synthesis document. Start from [`ui-frontend/INDEX.md`](ui-frontend/INDEX.md) or [`ui-frontend/INDEX.json`](ui-frontend/INDEX.json) rather than scanning every directory.

## Clone & Initialization

```bash
# Clone with submodules
git clone --recurse-submodules https://github.com/BIN0806/ultimate-ui-frontend.git

# Initialize submodules in an existing clone
git submodule update --init --recursive
```

## Why Other Upstream Resources Are Direct References

Smaller single-skill repositories and hosted component registries (such as `charles-ux-animation`, `heydamir/unslop`, Anthropic `frontend-design`, Cult UI, Watermelon UI, and Refero Styles) are integrated via direct versioned hyperlinks in `references/` and `index/resource-index.json` instead of heavy submodules. See [`../references/SOURCE_REGISTRY.md`](../references/SOURCE_REGISTRY.md).

## Related Directories

- [`../index/`](../index/README.md) — Task routing and machine-readable resource indexes
- [`../references/`](../references/README.md) — Provenance, licenses, and external skill installation instructions
