---
name: iron-box-issue-driven-development
description: Use when preparing, implementing, reviewing, or integrating a software issue in a tracker-driven project.
---

# Issue-driven development

Deliver the issue's user or operational outcome in the actual repository. Use the section for your role. The tracker owns product intent, priorities and current work; code and tests own executable behavior; repository decisions own lasting technical rationale. Link the authoritative source rather than keeping competing copies. A plan is a working aid; document durable cross-issue contracts where the next engineer can find them.

## Prepare the issue

State who benefits, why the work matters, the desired observable outcome and any important bounds. Link relevant decisions, existing issues and real dependencies. Include a failing example for a bug where known. If work crosses a shared boundary, record the agreed rule and an end-to-end example before handing out independent pieces. Leave ordinary engineering choices to the implementer. Use the project's workflow for admitting work.

## Implement or resume

Read the issue and relevant decisions, current code and project instructions. Resume from the existing branch or checkpoint. Prefer small, idiomatic changes and existing libraries. Match the evidence to the change:

- Bug: reproduce the defect with a failing regression test where feasible, then fix the cause.
- Feature: deliver the behavior, keep existing tests working and add focused coverage of what changed.
- Refactor: preserve observable behavior; add characterization coverage when existing tests do not establish the baseline.
- UI: exercise the changed real journey; automate the important repeatable behavior where useful.
- Calculation, data integrity or security invariant: check independent expected results or invariants, and cover the real integration boundary when changed.

Use the project's relevant checks and fix regressions on the same branch. Record significant, hard-to-reverse decisions in the existing ADR format (MADR is a concise default): motivation, options, choice, consequences and issue link. Keep run/architecture documentation proportional to what somebody must understand or operate.

## Review and deliver

Review against the issue, repository conventions and changed interfaces. For a shared rule, exercise the common scenario across affected components, not just the individual modules. Review in an independent session when required and available; accurately identify self-review otherwise and use review handoff if independent approval is required.

Preserve changes in the project's durable Git destination before workspace cleanup or terminal status. Record the outcome, checks, artifact, and remaining decision if any. Use the authorized integration and delivery path once its required checks pass; mark complete at the project's actual delivery boundary. If an expected ability is missing, retain the work and hand it to the role that has it.

In a Sortie run, use the installed runtime's advertised tracker, status and review protocol. Leave dispatch, retries, cleanup and configured transitions to Sortie. On a blocker, record the cause, impact and next action in the issue or configured status channel and stop that attempt. Use the documented no-change path only if the requested behavior already holds.
