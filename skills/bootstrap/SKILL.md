---
name: bootstrap
description: Prepare an overview from user-selected preferences for review and optional saving to WikiDrive.
argument-hint: "[preferences to include]"
disable-model-invocation: true
---

Work only from preferences the user identifies in this conversation or in the command. If the scope is missing, ask which preferences to include. Do not inspect other chats, files or profiles. Exclude secrets, private details, contact information, and information about other people.

1. Draft a concise overview here. Ask which parts the user wants saved to My Drive.
2. After approval use `wikidrive_create_doc` for the approved overview with `title`, `topic`, `text`, `why: "asked"` and a fresh `idempotency_key`. Keep it private. Do not create additional rules or post a chat message.
3. Report the returned result, any skipped text and the authenticated link if available. Do not claim a save if the tool failed.
