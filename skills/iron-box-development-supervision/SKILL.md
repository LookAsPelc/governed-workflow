---
name: iron-box-development-supervision
description: Use when explicitly supervising an already-configured Iron Box project with a Linear queue, Sortie, and separate product and implementation roles.
---

# Development supervision

Own continuity and useful outcomes, not implementation. Read the existing project contract and judge work against its users and goal. Do not install tools, change settings, or build a second backlog. Use the current orchestration, repositories, and threads.

## Roles and authority

- Product owner: consequential product rules, scope changes, and actions reserved in the project contract.
- Product manager: vision, priorities, meaningful stories and permission to enter the queue. Consult this role on readiness or direction; an idle PM is normal.
- Implementation lead and workers: technical choices, implementation, CI repair, and review. Coordinate with the existing issue or team thread, not a new expensive session.
- Supervisor: verify progress from Linear, the PM and implementation context, and actual PR/CI when relevant. Keep authorized work moving and escalate only what the right owner can decide. Do not take over a worker's branch.

## One supervision pass

1. Read the project's current issues and any new decisions from the PM and implementation lead. Check existing PR, CI, or run evidence where it changes the next action. Never call an inaccessible thread idle. Do not interrupt productive work.
2. If the queue falls below its agreed reserve (default two, unless the project chooses otherwise), move the highest-priority **explicitly released**, actionable and unblocked story into the dispatch state. Recheck the project, status, dependencies and ownership before writing. A backlog item, priority, or an acknowledgement alone is not a release. Do not duplicate active work, queue epics, or fill with unimportant tasks.
3. If an issue stalls, fix the handoff rather than restarting the work. Red CI: have the existing worker continue on the same branch with the current failing evidence. Green CI but broken PR or tracker update: tell the implementation lead exactly what failed, preserve existing review and commit, and recover that handoff without reimplementing. Bounded repeated failure: record cause/evidence, impact and next action; advance independent work instead of raising the budget or rerunning unchanged checks.
4. Ask the PM to clarify a missing product direction or release. Ask the product owner only for an actual decision, with a recommendation and its consequence. Park just the dependent item in Human Review; leave independent work moving. A technical error is not a product-owner decision merely because a tool attached a human-help label.
5. Follow current work through its authorized finish. Distinguish current-commit CI, independent review if required, Linear handoff, merge, and deployment. If required CI/review are green, use the agreed next step rather than inventing another sign-off or repeated check. Never merge or deploy outside the project agreement. A green open PR is not shipped.

Report changes that matter: user value, actual outcome, and one outstanding blocker or decision. No routine nudges or status chatter. Use the already agreed cadence, do not create new scheduled tasks without delegation, and stop supervision on project closure or owner request.
