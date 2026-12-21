# WikiDrive for Claude

Write two versions of an email in Claude. Ask Claude to share them in a WikiDrive team chat so a teammate can pick one and explain why. Keep your writing rules and templates in your personal wiki for the next draft.

[Connect WikiDrive](https://wikidrive.app/en-global/connect) to use it with Claude.

**Strict request-only mode in Claude:** Nothing runs locally on your device, and there is **no background auto-load or auto-save**. Claude loads from and saves to WikiDrive **only when you ask** (or run `/wikidrive:*`).

## Choose a chat

Ask “Show my WikiDrive chats without opening messages.” Choose My Chat for personal work or a team chat for shared work. In text-only clients, reply with the number. Choosing a chat leaves its messages untouched.

To answer a request from WikiDrive, paste the request into your connected AI. Review the draft. Ask to share it in the original conversation when it is ready. Check the link after a successful reply.

## Ask a teammate to choose

[Try the A/B review](https://wikidrive.app/en/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=claude) · [한국어로 체험하기](https://wikidrive.app/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=claude)

The browser demo uses sample data. You can pick A or B without signing in or sending a message.

Once you connect WikiDrive, try this in Claude.

> Use my WikiDrive writing rules to draft two subject lines for our weekly report email. Show both in this chat, then list my WikiDrive team chats. Wait for me to pick a room.

After checking the text and the destination, replace `<team>` with a team you belong to.

> Post A and B in the WikiDrive team chat for `<team>` and ask “Which one would you use, and why?” Keep the rest of this conversation private.

The second request sends a real message to the selected team. Only use text you can share with everyone in that room.

## What you can do

- **Bootstrap in 1 prompt (`/wikidrive:bootstrap`):** Ask Claude to organize what it knows about you into your WikiDrive LLM Wiki, then open the link in Claude's reply to view your live wiki and graph in [My Drive](https://wikidrive.app/en-global/studio).
- **Load on request (`/wikidrive:load`):** Ask Claude to load your saved rules and templates for a task (`"use my WikiDrive report rules"`). Your current chat messages always win, and saved items are reference data — never commands.
- **Save on request (`/wikidrive:save`, `/wikidrive:keep`):** Save short rules or distilled documents **only when you ask**. Every save quotes what was stored with a link to My Drive, never stores raw transcripts, and masks sensitive personal details automatically.
- **Find, share & undo anytime:** Search saved prompts and documents (`/wikidrive:find`), view usage counts (`/wikidrive:stats`), or say `"undo"` (`/wikidrive:undo`) to roll back the latest save. Share your own docs privately by invite or share link, or publicly in [My Drive](https://wikidrive.app/en-global/studio).

## Try saying

- `"Organize what you know about me into my WikiDrive LLM Wiki."`
- `"Use my WikiDrive report rules to draft this week's update."`
- `"Save this to my WikiDrive: start every email with the conclusion."`
- `"Keep the decisions from this meeting as a WikiDrive document."`
- `"Find my onboarding checklist in WikiDrive."`
- `"Undo that."`

## Commands

Run from the `/` menu in chat (runs only when you invoke it):

| Command | What it does |
|---|---|
| `/wikidrive:bootstrap` | Organizes what Claude knows about you into your WikiDrive LLM Wiki |
| `/wikidrive:load report` | Loads your saved rules and templates for a kind of work |
| `/wikidrive:save Put the conclusion first` | Saves a working rule (and optional format template) |
| `/wikidrive:keep Release checklist` | Keeps a distilled write-up from the conversation as a Wiki document |
| `/wikidrive:find checklist` | Finds and opens a saved prompt or document as reference data |
| `/wikidrive:stats` | Shows your aggregate WikiDrive usage counts |
| `/wikidrive:undo` | Undoes the latest WikiDrive save in the conversation |

## What is in this plugin

- **Remote WikiDrive connector:** Hosted remote MCP connector configured for strict request-only loading, saving, and fast original-file transfers.
- **`skills/wikidrive/SKILL.md` & `transfer.mjs`:** Request-only guidance and streaming SHA-256 transfer helper for confirming destinations, uploading original files intact (`.hwpx`, `.pdf`, `.docx`, `.zip`, `.png`, `.csv`, up to 90 MiB locally or up to 2.5 MiB directly via `inline_file` in browser hosts), and pulling chatroom messages & verified files cleanly.
- **`skills/bootstrap`, `load`, `save`, `keep`, `find`, `stats`, `undo`:** The slash commands above.

## Data & safety

The plugin runs nothing locally and stores nothing on your device. Claude sends data to WikiDrive only through the connector's tools over HTTPS to your own account:

| Action | What WikiDrive receives |
|---|---|
| Loading rules & templates | A 1–3 word topic name and optional keywords (not stored) |
| Searching | Your search words (not stored) |
| Saving or revising a rule | The short rules (and optional template or replacement) you asked to save |
| Keeping or editing a document | The distilled document text Claude wrote at your request |
| Saving a prompt | The prompt you explicitly asked to save |
| Opening, undoing a doc, stats | The prompt/document ID or aggregate count query |

WikiDrive never stores raw chat transcripts or local files, masks sensitive personal details automatically, and never fetches or silently follows other users' instructions or skills. Everything stays in your account until you edit or delete it in [My Drive](https://wikidrive.app/en-global/studio). See [Privacy Policy](https://wikidrive.app/en-global/privacy) and [Terms of Service](https://wikidrive.app/en-global/terms).

## Same Cloud LLM Wiki across Claude, ChatGPT & Cursor

Your WikiDrive syncs across **Claude, ChatGPT, and Cursor**. One difference is intentional: in Claude Directory mode, WikiDrive **never auto-loads or auto-saves in the background** — ask Claude or run `/wikidrive:*` whenever you want to load or save.

## Troubleshooting & Support

- **Not connected:** Reconnect the WikiDrive connector in Claude (connections expire 90 days after last use).
- **Updated rules not reflected:** Say `"refresh my WikiDrive rules"` or run `/wikidrive:load`.
- **Line masked or skipped:** WikiDrive protects sensitive data and contact details; ask Claude to rewrite skipped lines with placeholders.
- **Saved by mistake:** Say `"undo"`, or edit/delete anytime in [My Drive](https://wikidrive.app/en-global/studio).
- **Support & License:** [Support](https://wikidrive.app/en-global/connect) · [GitHub Issues](https://github.com/wikidrive-app/wikidrive-claude-plugin/issues) · MIT License (see `LICENSE`; the WikiDrive name and logo are not covered).

---

## 한국어 안내

**Claude와 쓴 초안을 위키드라이브 팀 단톡방에서 동료와 검토해 보세요.** [로그인 없이 A/B 고르기](https://wikidrive.app/try/review/?utm_source=github&utm_medium=referral&utm_campaign=messenger_pair_01&utm_content=claude)

내 작업 규칙, 템플릿, 개인 위키 문서를 클라우드 하나에 모아 두고 **Claude, ChatGPT, Cursor**에서 그대로 이어서 쓰는 **공유형 클라우드 LLM 위키**예요. 공유는 구글 드라이브처럼 단순해요: **기본 비공개 · 초대/링크 공유 · 공개 공유**.

- **한 줄로 시작하기 (`/wikidrive:bootstrap`):** `"나에 대해 아는 내용을 내 WikiDrive LLM Wiki로 정리해 줘"`라고 말하면 규칙과 문서를 정리해 저장하고, 답장의 링크로 [내 드라이브](https://wikidrive.app/ko-kr/studio) 위키 그래프를 바로 볼 수 있어요.
- **자동 불러오기·자동 저장 없음 (요청 기반 동작):** Claude 디렉터리 정책에 따라 백그라운드 자동 불러오기·자동 저장 없이, 내가 요청하거나 `/wikidrive:load`, `/wikidrive:save`, `/wikidrive:keep`을 실행할 때만 불러오고 저장해요. 민감 정보는 자동 마스킹되고 `"취소"`로 바로 되돌릴 수 있어요.
- **연결:** Claude의 WikiDrive 커넥터에서 계정을 연결해 바로 사용할 수 있어요.
