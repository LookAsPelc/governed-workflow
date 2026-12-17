---
name: iron-box-project-onboarding
description: Use when connecting a real project to an existing Linear, Sortie, and coding-agent environment or changing that project's workflow.
---

# Project onboarding

Connect the selected project and leave it ready for its first real issue. Reuse the authorized host, installed tools and existing repository, tracker project and launch path. Create a missing Linear project in the agreed team when authorized.

## Record the project contract

Use one existing project brief or repository instruction file and link it from the other system. Record the product goal, users and what useful delivery means; link any existing domain rules. Record the actual Linear team and project, repository, base branch, execution host and workflow path.

Name who owns product decisions, prepares and admits work, implements it and supervises delivery. One person or agent can fill several roles; arrange independent review only where project policy or risk warrants it. Record who may move work, how review works, which actions require the owner, and exactly where work may be published, merged or deployed. Use review handoff as the default until further authority is granted. Use available, approved model and effort settings.

## Configure the project

1. Resolve the installed Sortie version and the workflow file the launcher actually reads. Map the team's existing states to backlog, runnable, review, blocked, owner decision and terminal roles. Record the agreed admission marker (normally a dedicated Linear label) and who applies it. Backlog and both kinds of review stay outside dispatch.
2. Configure Linear and the repository in that workflow using the installed version's [Linear adapter](https://docs.sortie-ai.com/reference/adapter-linear/#query-filter) and [end-to-end example](https://docs.sortie-ai.com/getting-started/linear-codex-end-to-end/). For the documented Linear schema, `tracker.project` is the team key; `tracker.query_filter` scopes candidates by both exact project UUID and the admission label. Combine both with existing filters and active states. Example query filter value (substitute the real UUID and label):
   ```json
   {"project":{"id":{"eq":"PROJECT_UUID"}},"labels":{"some":{"name":{"eq":"ADMISSION_LABEL"}}}}
   ```
   If the installed version cannot express both constraints, leave automatic dispatch inactive and report the exact missing capability. Admission applies to selection; manage a running issue through the runtime's controls.
3. Point issue workspaces at the agreed source and base; reuse a durable issue branch or PR on retries. Use the configured Git destination; a local repo and durable local branches are sufficient for local delivery. Give independent Sortie instances distinct workspace roots and state databases, and distinct dashboard ports where enabled. Allocate capacity across instances; preserve existing concurrency and retry budgets when updating a project. Reuse the authorized credentials through the host's secret mechanism, with only references in the workflow.
4. In the actual [workflow prompt](https://docs.sortie-ai.com/guides/write-prompt-template/) and any rule/stage template that replaces it, pass the issue identifier, title and description, plus the location of the project instructions. Explicitly tell the receiving agent to load the relevant section of `iron-box-issue-driven-development` for its role. For a headless runner, configure a readable path to the packaged skill on that host, or use the runner's existing prompt/context mechanism to provide the needed section from the same version. A desktop plugin installation alone does not put a skill in a worker's context. If the worker cannot get those instructions, hand off the available configuration with that exact gap, leaving dispatch inactive.
5. Apply the agreed configuration via the existing launch path. Record how supervision is invoked: the authorized scheduler/event and recipient if available, otherwise the named operator or agent who can invoke it on demand. Sortie dispatches issues; a supervisor invocation is separate. Apply normal startup only when requested and supported for that project.

Hand off the project link, workflow path, admission rule and authority, Git delivery target, supervision entry point and actual operating status. Name any operator-owned setup still needed. The handoff ends at configuration; real work proceeds under `iron-box-development-supervision`.
