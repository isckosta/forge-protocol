# Forge vs Spec Kit vs Superpowers vs BMAD vs OpenSpec

An honest comparison by the Forge author. Where Forge loses, it says so.

## The short version

Most AI-assisted development frameworks are **instruction layers**: they tell the agent how to work and trust it to comply. Forge is built on the opposite premise — the agent's claims must be **independently verified**, mechanically where possible.

| | Spec Kit | Superpowers | BMAD | OpenSpec | **Forge** |
|---|---|---|---|---|---|
| Core idea | Spec-driven workflow, templates + CLI | Skills/methodology for agents | Multi-agent roles (PM, architect, dev…) | Lightweight delta specs for existing codebases | Repository-native engineering protocol |
| State lives in | Spec files in repo | Agent skills/prompts | Planning artifacts | Spec deltas in repo | Change artifacts in repo (`.forge/`) |
| Independent verification | No | Partial (self-review skills) | No | No | **Yes — adversarial Strict Review, reviewer ≠ resolver** |
| Mechanical enforcement (CI gates) | No | No | No | No | **Yes — validate + merge-readiness checks** |
| Risk-proportional flows | No | No | No | Partial | **FAST / STANDARD / FULL, no auto-downgrade** |
| TDD enforced | Optional | Encouraged | Optional | No | **RED → GREEN is a gate** |
| Cost/token budget enforcement | No | No | No | No | No (roadmap) |
| Codebase context graph | No | No | No | No | No (roadmap) |
| Maturity / community | Large (GitHub) | Large | Large | Growing | **Small — pre-release, 0.1.0b4** |
| Learning curve | Low | Low | High | Low | Medium |

## When to choose something else

- **Spec Kit**: you want the mainstream, well-documented spec-driven flow with the biggest community.
- **Superpowers**: you want better agent behavior with near-zero setup.
- **BMAD**: large greenfield product work where role-playing a full team helps.
- **OpenSpec**: brownfield maintenance where full specs are too heavy and delta specs fit.

## When Forge fits

- You don't trust the agent's self-report and want an independent reviewer with fresh context.
- You want the process enforced by CI, not by prompt compliance.
- You want every change — spec, tests, evidence, review — durable in the repository, auditable months later.

## Known gaps (stated plainly)

No measurable cost/token/diff budget yet. No codebase context graph. Efficacy evidence is dogfooding (58 Changes building Forge itself), not controlled external studies. Human review is always mandatory, even for FAST changes.

Repo: https://github.com/isckosta/forge-protocol · PyPI: `pip install forge-protocol` · Apache-2.0
