# Agentic Product Development Lifecycle

A program management playbook for building products when AI agents do more of the work: **12 stages, five human decision gates and one traceability spine** from objectives and key results to evidence. Every objective is measured by OKR-style key results with a written spec and a measured baseline. It ships as standing instructions and a skill, so Claude follows the same lifecycle in every project.

![Lifecycle diagram](docs/portfolio-deck/assets/lifecycle.svg)

## What's here

| File | What it is |
| --- | --- |
| [PLAYBOOK.md](PLAYBOOK.md) | The full reference: principles, stage-by-stage table, traceability rules, metrics and OKRs, artifact templates, and how AI changes program management |
| [standing-instructions.md](standing-instructions.md) | The condensed rules, ready to paste into a Claude Project's instructions or a `CLAUDE.md` |
| [skill/agentic-pdl/SKILL.md](skill/agentic-pdl/SKILL.md) | The same rules as a Claude Code skill that loads for roadmap, deck, status and gate work |
| [docs/portfolio-deck](docs/portfolio-deck/) | A seven-slide overview ([view it live](https://vipulvs91.github.io/projects/agentic-pdl/)) |

## Use it

- **Claude Projects:** paste `standing-instructions.md` into the project's instructions.
- **Claude Code, one repo:** save it as `CLAUDE.md` at the repo root.
- **Claude Code, every repo:** copy `skill/agentic-pdl` to `~/.claude/skills/`.

Then give Claude the idea in a sentence and say which stage you are at. It produces that stage's outputs with their IDs, labels every assumption, and stops at the gate for your decision.

## The idea in one paragraph

The stages and gates of good program management don't go away with AI; what changes is who does the work inside them. Agents draft, analyse, build, test and monitor, each with an explicit autonomy level (L0 to L4) and a charter. People keep scope, priority, risk acceptance, release and spend. The program lead's job moves from coordinating and reporting to designing that system of people and agents, and to owning the traceability spine that ties every piece of work to an objective and the evidence that it's done.

Author: Vipul V Suresh
