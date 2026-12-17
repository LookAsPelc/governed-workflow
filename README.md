# Iron Box

![Iron Box](assets/app-icon.png)

Iron Box is an Agent Plugin with a portable skills core and optional Codex integration. It keeps the root accountable for the goal, decisions, coordination, and integration. Luna handles bounded work; Sol is an optional peer for consequential questions. Development workflow artifacts remain the responsibility of native tools such as Superpowers.

## Model routing

GPT-6.1 Terra at Medium is the recommended root. Luna at XHigh is the starting point for coding; Terra handles applications and writing, and Sol provides expert judgment. The manager chooses the model and effort for each task. See the [orchestration contract](skills/iron-box-orchestration/SKILL.md) for routing and context decisions.

The shared [`templates/codex-desktop.recommended.toml`](templates/codex-desktop.recommended.toml) provides desktop workflow defaults. The [Codex config reference](https://learn.chatgpt.com/docs/config-file/config-reference) documents `model_reasoning_effort`. Static configuration does not establish model availability in a client or account; onboarding checks supported capabilities and reports unavailable versus unverified.

## Workflow

Iron Box routes bounded work and verifies evidence; the [orchestration contract](skills/iron-box-orchestration/SKILL.md) covers effort selection, worker reuse, context choice, proportional verification, and Sol consultation. The [why Iron Box essay](docs/why-iron-box.md) explains the design rationale. Superpowers supplies the surrounding development artifacts; Iron Box does not maintain a parallel task or recovery state.

The root checks relevant source, diffs, runtime behavior, or other artifacts and distinguishes static configuration from live client/model capability.

## Installation

If a user asks an agent to install this repository, use the supported plugin installation flow and invoke `$iron-box-onboarding` immediately afterward. Continue through onboarding: it verifies package identity, preserves matching user files, stops on conflicts, explains the recommended model routing, and reports which live model capabilities were tested.

With the supported Codex CLI, the equivalent flow is:

```text
codex plugin marketplace add LookAsPelc/governed-workflow
codex plugin add iron-box@iron-box
```

Then start `$iron-box-onboarding`. For a local development checkout, use its path in place of the repository URL. The equivalent Plugins/Marketplace UI is also supported.

Onboarding explains relevant integrations and asks before installing or activating them. It preserves unrelated user configuration and reports unsupported or unverified capabilities.

## Components

- `$iron-box-orchestration` is the shared root routing and verification skill.
- `$iron-box-onboarding` guides setup and live capability checks.
- The Desktop TOML template documents recommended client settings.
- Jax is an optional onboarding companion.

### Optional project workflow

- [$iron-box-project-onboarding](skills/iron-box-project-onboarding/SKILL.md) connects the selected project to Linear and Sortie and records its goal, authority and dispatch rule.
- [$iron-box-development-supervision](skills/iron-box-development-supervision/SKILL.md) keeps admitted work moving and keeps related changes aligned.
- [$iron-box-issue-driven-development](skills/iron-box-issue-driven-development/SKILL.md) is the portable method for preparing, implementing, reviewing and delivering an issue.

Invoke project onboarding for the selected project, then use the supervision entry point it recorded. Issue-driven development also works on its own. The original Iron Box setup and orchestration skills remain available for tool setup and delegation; the project workflow has no additional planning framework dependency.

## Design influences

Iron Box is independently implemented. It does not contain LongHorizon-Harness code or recreate its runtime. Earlier role profiles were adapted from [Sol-Governed Codex](https://github.com/BusyBee3333/sol-governed-codex); legal attribution is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The design is informed by [LongHorizon-Harness](https://arxiv.org/html/2608.01964v1), [METR long-task measurement](https://arxiv.org/html/2503.14499v4), [Context Rot research](https://www.trychroma.com/research/context-rot), [The Self-Correction Illusion](https://arxiv.org/html/2606.05976v2), and [Anthropic's effective harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). These sources motivate bounded delegation and evidence-based verification; they are not reliability guarantees.
