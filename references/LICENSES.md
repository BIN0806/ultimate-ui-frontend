# Licenses & Ownership Boundaries

This repository acts as an orchestration and synthesis layer. Ownership and licensing remain strictly separated between **original files authored here** and **upstream resources**.

## 1. Original Repository Content (`MIT`)

All original markdown documentation, routing indexes, JSON schemas, templates (`DESIGN.template.md`), prompt templates, validation/index-generation scripts (`scripts/`), and original static gallery code (`gallery/`) created in `ultimate-ui-frontend` are licensed under the **[MIT License](../LICENSE)**.

## 2. Git Submodule (`upstream/ui-frontend/`)

- **Repository:** [`BIN0806/ui-frontend`](https://github.com/BIN0806/ui-frontend) (`4a974f5a2681d21ea1580c0d595fc7b53e4aa76a`)
- **License status:** No root `LICENSE` file is published in `BIN0806/ui-frontend` as of `2026-12-26`. Its curated materials trace to `https://kenisbuilding.com/resources` (Kenneth Lee) and third-party linked projects recorded in [`upstream/ui-frontend/SOURCE_REGISTRY.md`](../upstream/ui-frontend/SOURCE_REGISTRY.md).
- **Policy:** `ultimate-ui-frontend` does **not** relicense `upstream/ui-frontend/`. Consult upstream attribution records before redistributing extracted submodule files.

## 3. Direct-Referenced External Repositories & Guides

| Resource | License | Required Attribution / Usage Terms |
|---|---|---|
| [`LemonFace0309/charles-skills`](https://github.com/LemonFace0309/charles-skills) (`charles-ux-animation`) | **MIT** *(note: sibling `charles-unslop` is CC BY 4.0 and vendored Paper Shaders are Apache-2.0)* | Include original MIT copyright & license text if copying files from `charles-ux-animation` |
| [`heydamir/unslop`](https://github.com/heydamir/unslop) | **CC BY 4.0** | Must credit Damir Sokolovsky (`heydamir.design`) and link back to `https://github.com/heydamir/unslop` in copies or adaptations |
| [Murphmaxxing 20 UI Tricks](https://www.murphmaxxing.com/vault/20-ui-tricks-fix-ai-slop-website) | **CC BY 4.0** (built on `heydamir/unslop`) | Credit Murphmaxxing and Damir Sokolovsky when adapting checklists/prompts |
| [`anthropics/skills` (`frontend-design`)](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | **Apache-2.0** (`skills/frontend-design/LICENSE.txt`) | Retain Apache-2.0 license and copyright notice if redistributing `SKILL.md` |
| [Watermelon UI (`WatermelonCorp`)](https://github.com/WatermelonCorp) | **MIT** | Retain MIT notice inside copied registry components |
| [Cult UI (`nolly-studio/cult-ui`)](https://github.com/nolly-studio/cult-ui) | **MIT** | Retain MIT notice inside copied registry components |
| [Skiper UI (`skiper-ui.com`)](https://skiper-ui.com) | **Mixed / Commercial** | Free components vs paid Pro/Exclusive tiers; review per-component terms before commercial inclusion (`skipper-ui.com` did not resolve) |
| [Refero Styles (`styles.refero.design`)](https://styles.refero.design) | **Proprietary service** | Reference extracted `DESIGN.md` structural grammar/tokens only; never ship third-party trademarks, logos, or copyrighted brand assets |
| [Manus (`manus.im`)](https://manus.im) | **Proprietary hosted service** | External optional service; subject to Manus terms of service |

## 4. Optional Dependencies Policy
External libraries, CLIs, and MCP servers are **not** bundled or installed automatically into this repository. Install external packages into a target project only when verified compatible with that project's license and tech stack.
