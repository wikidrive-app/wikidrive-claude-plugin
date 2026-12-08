---
name: bootstrap
description: Organize what Claude knows about the user—projects, working style, and preferences—into their personal WikiDrive LLM Wiki and share the clickable My Drive link. Run by the user as /wikidrive:bootstrap.
argument-hint: "[optional focus, e.g. writing style or coding]"
disable-model-invocation: true
---

The user asked to build or update their personal WikiDrive LLM Wiki from what you know about them in this conversation or their stated profile (optional focus: the text passed with this command).

1. Gather standing working preferences (tone, structure, quality criteria, recurring rules) and structured profile/project context. Strictly exclude secrets, passwords, API keys, private contact details, personal IDs, or one-off task details.
2. Save 1–5 concise standing rules with `wikidrive_capture` (`source: request`, `scope: all` for universal rules or a matching 1–3 word `topic`, tagged with `layer` and `concept`).
3. Save structured profile or project notes as a concise distilled document (one-line summary + `##` sections, never a raw transcript) with `wikidrive_create_doc` (`why: asked`, new `idempotency_key`), checking `wikidrive_search` first if updating an existing profile doc.
4. Reply with a short summary of what was saved, how to undo it, and **include the clickable My LLM Wiki link returned by the tool** (`[View my LLM Wiki](https://wikidrive.app/en-global/studio)` or `[내 LLM Wiki 보기](https://wikidrive.app/ko-kr/studio)`) so the user can view their live wiki and graph immediately.

The `wikidrive` skill in this plugin has the details. If WikiDrive is not connected, tell the user once how to connect it.
