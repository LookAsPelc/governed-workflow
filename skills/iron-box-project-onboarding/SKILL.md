---
name: iron-box-project-onboarding
description: Use when explicitly onboarding a real project into the Iron Box workflow with Sortie and Linear, or changing an existing project's wiring.
---

# Project onboarding

Connect a real project to its working environment and hand it over once the agreed configuration is in place. Start normal project work with `iron-box-development-supervision`.

## Establish the project contract

Look first in the selected Linear project and the existing source repository. Resolve only missing decisions that would change setup. Keep one short contract in the existing project brief or project instructions, not a second backlog:

- Product goal, actual users, and what a useful result looks like. Distinguish old behavior from intended behavior.
- Exact Linear workspace/team/project ID; existing repository and execution host, canonical base branch, and existing test/review entry points.
- Product owner, product manager, implementation lead, and supervisor. Record existing threads and model/effort preferences where applicable. Pick no more expensive substitute without permission.
- What a project manager may release to the queue, what the supervisor may move, and which changes require the owner. Record exactly what may be merged or deployed and where. Default to PR or review handoff, not automatic merge or deployment.

Use the selected Linear project, its existing repository, and one shared project brief.

## Wire Sortie to Linear

1. Use the project's actual execution environment. Inspect the installed Sortie version and existing supported workflow/configuration and launcher. If absent, install the official distribution with the supported method for that host; do not invent an installer and retain existing working integrations.
2. Reuse the current Linear connection or ask only for the missing credential to be entered privately on the host. Reference it by environment variable and keep the value in the host's secret storage. A local Git repo is sufficient for local handoff; configure Git remote access only for agreed remote publishing.
3. Update the project's existing Sortie workflow, or create one `WORKFLOW.md` if it does not exist. Use the installed version's supported syntax and the [Sortie Linear guide](https://docs.sortie-ai.com/getting-started/linear-codex-end-to-end/). If the installed configuration uses the team key in `tracker.project`, scope the query to the exact project UUID separately. Bind the tracker to the exact Linear project ID, not just the team, and bind the workspace source and base branch to the intended repo. Use isolated issue workspaces and keep one branch/PR per issue through retries. Keep changes scoped to this project.
4. Map existing statuses deliberately. Only explicitly released work should dispatch (often Todo and Rework). Keep pending backlog and review outside the dispatch states. Distinguish Human Review (owner decision), In Review (work ready for review), and Blocked (specific obstruction). Set bounded concurrency and retry budgets in the workflow; preserve existing values unless the owner asked for changes. Save rejected attempts and CI feedback where the next run can resume.
5. Use the project's existing launcher or service for normal operation; apply the agreed configuration without interrupting another project or an active owner-controlled run. Keep one launcher for the project. If access blocks a setting, finish the available setup and name the exact missing access.

Handoff: say what is configured, where work enters, and what access or option remains outstanding. The supervision skill takes over the real queue.
