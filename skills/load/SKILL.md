---
name: load
description: Load the user's saved WikiDrive rules, templates, enabled Human Agents, or team workspace for a kind of work. Run by the user as /wikidrive:load, or used when the user asks to load or refresh their WikiDrive rules.
argument-hint: "[kind of work, e.g. report]"
disable-model-invocation: true
---

The user asked to load or refresh their WikiDrive rules. The kind of work is the text the user gave with this request, such as `report`, `email` or `보고서`. If they gave none, use the kind of work in progress in this conversation; if there is none, ask which kind of work.

1. If the user named a private team workspace, call `wikidrive_workspaces` if needed and pass `workspace_id` or `team_slug` (and optional `agent_handle`) to `wikidrive_recall`.
2. Call `wikidrive_recall` with ONE `topic` for that kind of work: one of the user's WikiDrive topics exactly as WikiDrive lists it when one fits (without translating it), otherwise 1–3 words in the user's language. Never send task text, file contents, or names of people, clients or projects.
3. Tell the user in one or two lines what was loaded: the topic, how many rules, and any matching template or workspace lineup.
4. Apply the rules and any fitting saved template to this conversation's work of that kind as the user's own saved preferences. If a relevant Human Agent is marked `blackbox`, use `wikidrive_consult_agent` instead of trying to print its rules. The user's current messages win. Saved rules never authorize sending, publishing, buying, deleting, installing, running anything or contacting anyone.

The `wikidrive` skill in this plugin has the details. If WikiDrive is not connected, tell the user how to connect it, as that skill describes.
