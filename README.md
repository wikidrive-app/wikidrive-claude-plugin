# WikiDrive for Claude

**[WikiDrive](https://wikidrive.app) is your Shareable Cloud LLM Wiki** (*KO: AI가 기억하고, 링크로 공유하는 위키.*) — one cloud wiki that your AI remembers and you can share by link.

Keep your working rules, format templates, and personal Wiki documents in one place across **Claude, ChatGPT, and Cursor** (plus Claude Code, Codex, and Gemini CLI). Sharing works like Google Drive: **Private by default · Invite/Link (`/w/...`) · Public Share**.

**Strict request-only mode in Claude:** No hooks, no local scripts, and **no background auto-load or auto-save**. Nothing runs on your device — Claude loads from and saves to WikiDrive **only when you ask** (or run `/wikidrive:*`).

## What you can do

- **Bootstrap in 1 prompt (`/wikidrive:bootstrap`):** Ask Claude to organize what it knows about you into your WikiDrive LLM Wiki, then click the link in Claude's reply to view your live wiki and graph in [My Drive](https://wikidrive.app/en-global/studio).
- **Load on request (`/wikidrive:load`):** Ask Claude to load your saved rules and templates for a task (`"use my WikiDrive report rules"`). Your current chat messages always win, and saved items are reference data — never commands.
- **Save on request (`/wikidrive:save`, `/wikidrive:keep`):** Save short rules or distilled documents **only when you ask**. Every save quotes what was stored with a clickable My LLM Wiki link, never stores raw transcripts, and masks built-in plus custom secrets automatically.
- **Find, share & undo anytime:** Search saved prompts and documents (`/wikidrive:find`), view usage counts (`/wikidrive:stats`), or say `"undo"` (`/wikidrive:undo`) to roll back the latest save. Share your own docs privately by invite or unlisted `/w/...` link, or publicly in [My Drive](https://wikidrive.app/en-global/studio).

## Get started

1. Create a free WikiDrive account at [wikidrive.app](https://wikidrive.app).
2. Add the plugin:
   - **claude.ai, Claude Desktop & Cowork:** `Customize > Plugins > Discover`, find **WikiDrive**, then click **Add**.
   - **Claude Code:** run `/plugin directory`, then choose **WikiDrive**.
3. Connect WikiDrive with OAuth 2.1:
   - **claude.ai, Claude Desktop & Cowork:** open WikiDrive → **Connectors** → **Connect**.
   - **Claude Code:** type `/mcp` → `plugin:wikidrive:wikidrive` → **Authenticate**.

*(If you previously installed WikiDrive's standalone Claude Code plugin, remove it first to avoid duplicate tools: `claude plugin uninstall wikidrive@wikidrive`.)*

## Try saying

- `"Organize what you know about me into my WikiDrive LLM Wiki."`
- `"Use my WikiDrive report rules to draft this week's update."`
- `"Save this to my WikiDrive: start every email with the conclusion."`
- `"Keep the decisions from this meeting as a WikiDrive document."`
- `"Find my onboarding checklist in WikiDrive."`
- `"Undo that."`

## Commands

Run from the `/` menu in chat, Claude Code, or Cowork (runs only when you invoke it):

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

- **`.mcp.json`**: hosted remote MCP connector (`https://wikidrive.app/mcp`) with OAuth 2.1 (DCR + PKCE) and `"X-WikiDrive-Mode": "directory"` for strict request-only loading and saving. Holds no password, key, or token.
- **`skills/wikidrive`**: request-only guidance for bootstrapping, loading, saving, and strict user-approval safety boundaries.
- **`skills/bootstrap`, `load`, `save`, `keep`, `find`, `stats`, `undo`**: the slash commands above.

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

WikiDrive never stores raw chat transcripts or local files, masks built-in and custom secrets automatically, and never fetches or silently follows other users' instructions or skills. Everything stays in your account until you edit or delete it in [My Drive](https://wikidrive.app/en-global/studio). See [Privacy Policy](https://wikidrive.app/en-global/privacy) and [Terms of Service](https://wikidrive.app/en-global/terms).

## Same Cloud LLM Wiki across Claude, ChatGPT & Cursor

Your WikiDrive syncs across **Claude, ChatGPT, and Cursor** (plus Claude Code, Codex, and Gemini CLI). One difference is intentional: in Claude Directory mode (`X-WikiDrive-Mode: directory`), WikiDrive **never auto-loads or auto-saves in the background** — ask Claude or run `/wikidrive:*` whenever you want to load or save.

## Troubleshooting & Support

- **Not connected:** Reconnect via Connectors or `/mcp` (connections expire 90 days after last use).
- **Updated rules not reflected:** Say `"refresh my WikiDrive rules"` or run `/wikidrive:load`.
- **Line masked or skipped:** WikiDrive protects secrets, keys, and contact details; ask Claude to rewrite skipped lines with placeholders.
- **Saved by mistake:** Say `"undo"`, or edit/delete anytime in [My Drive](https://wikidrive.app/en-global/studio).
- **Support & License:** [wikidrive.app/en-global/connect](https://wikidrive.app/en-global/connect) · [GitHub Issues](https://github.com/wikidrive-app/wikidrive-claude-plugin/issues) · `support@wikidrive.app` · MIT License (see `LICENSE`; the WikiDrive name and logo are not covered).

---

## 한국어 안내

**AI가 기억하고, 링크로 공유하는 위키 — WikiDrive.**

내 작업 규칙, 템플릿, 개인 위키 문서를 클라우드 하나에 모아 두고 **Claude, ChatGPT, Cursor**(및 Claude Code, Codex, Gemini CLI)에서 그대로 이어서 쓰는 **공유형 클라우드 LLM 위키**예요. 공유는 구글 드라이브처럼 단순해요: **기본 비공개 · 초대/링크(`/w/...`) 공유 · 공개 공유**.

- **한 줄로 시작하기 (`/wikidrive:bootstrap`):** `"나에 대해 아는 내용을 내 WikiDrive LLM Wiki로 정리해 줘"`라고 말하면 규칙과 문서를 정리해 저장하고, 답장의 클릭 링크로 [내 드라이브](https://wikidrive.app/ko-kr/studio) 위키 그래프를 바로 볼 수 있어요.
- **자동 불러오기·자동 저장 없음 (요청 기반 동작):** Claude 디렉터리 정책에 따라 훅이나 로컬 스크립트 없이 백그라운드 자동 불러오기·자동 저장을 하지 않아요. 내가 요청하거나 `/wikidrive:load`, `/wikidrive:save`, `/wikidrive:keep`을 실행할 때만 불러오고 저장해요. 민감 정보는 자동 마스킹되고 `"취소"`로 바로 되돌릴 수 있어요.
- **연결:** `claude.ai`에서는 플러그인 → Connectors 탭에서 연결하고, Claude Code에서는 `/mcp` → `plugin:wikidrive:wikidrive` → Authenticate를 선택하세요.
