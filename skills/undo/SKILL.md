---
name: undo
description: Undo one specified rule save or document change made in this conversation in WikiDrive.
disable-model-invocation: true
---

Use the receipt for the requested change. If the target is unclear, ask which change to undo. Explain the effect before acting when the requested version is ambiguous.

- For a rule save, use `wikidrive_revise` with its saved line and topic or prompt ID, omitting the replacement.
- For a document edit, use `wikidrive_undo_doc` with the matching `prompt_id` and `version`.
- For a chat message, attachment or an unsupported change, explain that this command cannot undo it. Do not modify other items.

Use a fresh `idempotency_key` where supported. Report only the outcome the tool confirms.
