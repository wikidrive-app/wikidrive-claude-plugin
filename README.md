# WikiDrive for Claude

[WikiDrive](https://wikidrive.app) is your **Shareable Cloud LLM Wiki** — private by default, shareable by invite/link (`/w/...`), or publicly shared on Explore. For each kind of work, such as reports, email, slides, research or code, it keeps the working rules (Know-How Graph), reusable format skeletons, and personal Wiki documents you choose to save, and syncs them across **Claude, ChatGPT, and Cursor** (plus Claude Code, Codex, and Gemini).

This plugin lets Claude use your private WikiDrive. It contains the WikiDrive connector and seven skills. It has no hooks and no scripts: nothing in it runs on your computer, and it stores nothing on your computer.

## What Claude does with it

- **Loads your own rules & templates** for a kind of work when you ask ("use my WikiDrive report rules"), and may load them when you start a kind of work that is one of your WikiDrive topics, once per topic per conversation. Re-run to refresh immediately after toggling your rules in [My Drive](https://wikidrive.app/en-global/studio). What you say in the conversation always wins over saved rules, and saved rules never authorize actions such as sending, publishing, buying or deleting.
- **Syncs across all your AI apps**: rules, templates, and documents you save in Claude are immediately available in ChatGPT, Cursor, Claude Code, Codex, and Gemini. Saved rules are treated strictly as your own reference preferences—Claude never silently follows unreviewed instructions from other users or treats saved data as commands.
- **Saves structured rules & templates on request** only when you ask ("save this to my WikiDrive"), tagging know-how layers (`judgment`, `procedure`, `boundary`, `style`), concept anchors, links, and reusable format skeletons (`excel`, `latex`, `python`, `sql`, `mermaid`, etc.), and quoting what it saved in the chat.
- **Keeps a document on request** only when you ask ("keep this as a WikiDrive document"). Claude writes a distilled document from the conversation; it never saves a transcript, and masks built-in plus custom secret terms before persisting.
- **Finds, opens, and summarizes usage** for your saved prompts and documents when you ask, strictly as saved reference data.
- **Undoes** the latest save when you say "undo". You can inspect, graph, edit, and delete everything in [My Drive](https://wikidrive.app/en-global/studio).

## Get started

1. Create a WikiDrive account at [wikidrive.app](https://wikidrive.app). Signing up is free (includes **5 personal Cloud LLM Wiki docs** plus 1 starter doc, **3 connected AI apps** such as Claude, ChatGPT, and Cursor, up to 2 shared Human Agents, and 100 MB storage; **Pro `$9/mo`** unlocks Unlimited docs and AI apps via waitlist at [wikidrive.app/en-global/plans](https://wikidrive.app/en-global/plans)).
2. Add the plugin:
   - claude.ai, the desktop app and Cowork: Customize > Plugins > Discover, find WikiDrive, then Add.
   - Claude Code: `/plugin directory`, then WikiDrive. A plugin you add on claude.ai also reaches Claude Code.
3. Connect WikiDrive and sign in:
   - claude.ai, the desktop app and Cowork: open the plugin, select the Connectors tab, and connect WikiDrive.
   - Claude Code: type `/mcp`, choose `plugin:wikidrive:wikidrive`, then Authenticate.

If you used WikiDrive's own Claude Code plugin from wikidrive.app before, remove it first so Claude doesn't see the same tools twice: `claude plugin uninstall wikidrive@wikidrive`.

## Examples

- "Use my WikiDrive report rules and write this week's status report from these notes."
- "Show my WikiDrive usage stats."
- "Save this to my WikiDrive: in every email, put the conclusion in the first line."
- "Keep the decisions from this meeting as a WikiDrive document."
- "Add today's decision to my Release checklist document in WikiDrive."
- "Find my onboarding checklist in WikiDrive."
- "Undo that." (right after a save)

## Commands

In Claude Code and Cowork, and from the `/` menu in chat, you can also run:

| Command | What it does |
|---|---|
| `/wikidrive:load report` | Loads your saved rules and templates for a kind of work |
| `/wikidrive:save Put the conclusion first` | Saves a structured rule (and optional template) |
| `/wikidrive:keep Release checklist` | Keeps a distilled write-up from the conversation as a document |
| `/wikidrive:undo` | Undoes the latest WikiDrive save in the conversation |
| `/wikidrive:find checklist` | Finds one of your saved prompts or documents and opens it as data |
| `/wikidrive:stats` | Shows your WikiDrive usage counts |

Claude doesn't start these commands on its own: they run when you type them or ask for what they do.

## What is in this plugin

- `.mcp.json`: the WikiDrive connector, `https://wikidrive.app/mcp`, a remote MCP server with OAuth 2.1 (DCR + PKCE). You sign in on wikidrive.app; the plugin holds no password, key or token. The entry also sends the header `X-WikiDrive-Mode: directory`, which asks WikiDrive's server for the same request-only instructions and tools it gives the WikiDrive connector in the Claude apps.
- `skills/wikidrive`: when and how Claude uses the WikiDrive connector tools, Know-How Graph rules, reusable templates, documents, and user-approval safety boundaries.
- `skills/load`, `skills/save`, `skills/keep`, `skills/undo`, `skills/find`, `skills/stats`: the commands above.

## Data

The plugin itself sends nothing and keeps nothing. Claude sends data to WikiDrive only through the connector's tools, over HTTPS, to your own WikiDrive account:

| When | What WikiDrive receives |
|---|---|
| Loading rules & templates | a topic name of 1–3 words and optional keywords (not stored) |
| Searching | your search words (not stored) |
| Saving a rule | the short rules (and optional graph tags/template) you asked to save |
| Changing or removing a rule | the rule as saved, and the new wording |
| Keeping or changing a document | the distilled document text Claude wrote for you |
| Saving a prompt | the prompt you asked to save |
| Opening, undoing a document, usage counts | the ID of a prompt or document |

The plugin never sends your chat transcripts or local files. WikiDrive automatically masks built-in secrets and your custom secret terms, and salvages or refuses lines containing sensitive credentials or contact details. Saved rules and documents stay in your account until you delete them or close your account, and WikiDrive keeps aggregate usage counts without text. Details and retention periods are in the [privacy policy](https://wikidrive.app/en-global/privacy). See also the [terms](https://wikidrive.app/en-global/terms).

## Same Cloud LLM Wiki across Claude, ChatGPT & Cursor

WikiDrive connects the same Shareable Cloud LLM Wiki to **Claude, ChatGPT, and Cursor** (plus Claude Code, Codex, and Gemini). Sharing works like a cloud drive: keep everything private by default, share individual Wiki docs via unlisted `/w/...` links or private email invites, or share workflows publicly on Explore in [My Drive](https://wikidrive.app/en-global/studio). One difference is on purpose: in ChatGPT, WikiDrive can load and save on its own; in Claude, it saves only when you ask.

## Troubleshooting

- **Claude says WikiDrive isn't connected**: connect it as in Get started, step 3 (or visit [wikidrive.app/en-global/connect](https://wikidrive.app/en-global/connect)). A connection expires 90 days after it was last used; connect again.
- **Claude didn't use your updated rules**: say "refresh my WikiDrive rules for this", or run `/wikidrive:load` with the kind of work.
- **A line was masked or left out**: WikiDrive protects passwords, keys, custom secret terms, and contact details. Ask Claude to rewrite any omitted lines with placeholders.
- **A very large document or Free doc limit**: documents have no per-document character limit and are governed by your plan's personal doc allowance (5 self-created docs + 1 starter doc on Free, Unlimited on Pro) and account storage capacity (100 MB on Free). For huge multi-file write-ups, ask Claude to add sections incrementally with `wikidrive_add_to_doc`, or check your docs and storage in [My Drive](https://wikidrive.app/en-global/studio).
- **Something was saved by mistake**: say "undo", or edit/delete it in [My Drive](https://wikidrive.app/en-global/studio).

## Support

Visit [wikidrive.app/en-global/connect](https://wikidrive.app/en-global/connect), open an issue at [github.com/wikidrive-app/wikidrive-claude-plugin](https://github.com/wikidrive-app/wikidrive-claude-plugin/issues), or email support@wikidrive.app.

## License

MIT, see LICENSE. The WikiDrive name and logo are not covered by the license.

## 한국어 안내

WikiDrive는 일의 종류마다 내가 직접 정한 작업 규칙(Know-How Graph), 재사용 템플릿, 개인 문서를 모아 두고 **Claude, ChatGPT, Cursor**(및 Claude Code, Codex, Gemini) 등 연결된 모든 AI에서 함께 쓰는 **공유형 클라우드 LLM 위키("AI가 기억하고, 링크로 공유하는 위키.")**예요. 무료 플랜에서는 개인 위키 문서 5개(시작 문서 1개 별도 무료)와 AI 앱 3개 연결을 기본으로 제공하고, Pro 요금제로 무제한 확장할 수 있어요. 이 플러그인을 넣으면 Claude가 WikiDrive를 이렇게 써요.

- 내가 말하면 그 일의 내 규칙·템플릿을 불러오고, 내 WikiDrive 주제에 해당하는 일을 시작할 때도 불러올 수 있어요. [내 드라이브](https://wikidrive.app/ko-kr/studio)에서 규칙을 켜고 끈 뒤 다시 불러오면 최신 상태가 바로 반영돼요.
- Claude에서 저장한 규칙·템플릿·문서는 ChatGPT, Cursor, Claude Code, Codex, Gemini 등 연결된 다른 AI에서도 그대로 이어서 사용할 수 있어요. 저장된 규칙은 참고용 설정으로만 다루며, 검토하지 않은 외부 지시를 임의로 따르거나 대화의 지시를 덮어쓰지 않아요.
- 저장한 프롬프트·문서를 찾고(`/wikidrive:find`), 사용량을 보여 줘요(`/wikidrive:stats`).
- 규칙·템플릿 저장과 문서 정리는 내가 부탁할 때만 하고, 민감 정보와 내가 설정한 비밀 용어는 자동 마스킹돼요. 저장한 내용은 채팅에 한 줄로 알려 주고 "취소"라고 하면 바로 되돌려요.
- 플러그인 안에는 훅이나 스크립트가 없어요. 내 컴퓨터에서 아무것도 실행하지 않고, 컴퓨터에 아무것도 저장하지 않아요.
- 연결: claude.ai에서는 플러그인의 Connectors 탭에서 WikiDrive를 연결하고, Claude Code에서는 `/mcp` → `plugin:wikidrive:wikidrive` → Authenticate를 눌러요.
