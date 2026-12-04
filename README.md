# WikiDrive for Claude

[WikiDrive](https://wikidrive.app) turns your working know-how into a structured personal AI agent. For each kind of work, such as reports, email, slides, research or code, it keeps the short rules (Know-How Graph), reusable templates and documents you chose to save, and shares them across Claude, ChatGPT, and your other connected AI apps.

This plugin lets Claude use your WikiDrive. It contains the WikiDrive connector and seven skills. It has no hooks and no scripts: nothing in it runs on your computer, and it stores nothing on your computer.

## What Claude does with it

- **Loads your rules & templates** for a kind of work when you ask ("use my WikiDrive report rules"), and may load them when you start a kind of work that is one of your WikiDrive topics, once per topic per conversation. Re-run to refresh immediately after toggling rules or Human Agents in [My Drive](https://wikidrive.app/studio). What you say in the conversation wins over saved rules, and saved rules never authorize actions such as sending, publishing, buying or deleting.
- **Uses enabled Human Agents & private team workspaces**: loads enabled Human Agents when they fit the task, lets you switch into invited private team workspaces (`wikidrive_workspaces`), and consults IP-protected blackbox Human Agents server-side (`wikidrive_consult_agent`) without exposing hidden rules. Create, preview, or submit your own Human Agent from [My Drive](https://wikidrive.app/studio#creator) for admin approval.
- **Saves structured rules & templates on request** only when you ask ("save this to my WikiDrive"), tagging know-how layers (`judgment`, `procedure`, `boundary`, `style`), concept anchors, links, and reusable format skeletons (`excel`, `latex`, `python`, `sql`, `mermaid`, etc.), and quoting what it saved in the chat.
- **Keeps a document on request** only when you ask ("keep this as a WikiDrive document"). Claude writes a distilled document from the conversation; it never saves a transcript, and masks built-in plus custom secret terms before persisting.
- **Finds, opens, and summarizes usage** for your saved prompts, documents, and public Human Agents when you ask.
- **Undoes** the latest save when you say "undo". You can inspect, graph, edit, and delete everything in [My Drive](https://wikidrive.app/studio).

## Get started

1. Create a WikiDrive account at [wikidrive.app](https://wikidrive.app). Signing up is free.
2. Add the plugin:
   - claude.ai, the desktop app and Cowork: Customize > Plugins > Discover, find WikiDrive, then Add.
   - Claude Code: `/plugin directory`, then WikiDrive. A plugin you add on claude.ai also reaches Claude Code.
3. Connect WikiDrive and sign in:
   - claude.ai, the desktop app and Cowork: open the plugin, select the Connectors tab, and connect WikiDrive.
   - Claude Code: type `/mcp`, choose `plugin:wikidrive:wikidrive`, then Authenticate.

If you used WikiDrive's own Claude Code plugin from wikidrive.app before, remove it first so Claude doesn't see the same tools twice: `claude plugin uninstall wikidrive@wikidrive`.

## Examples

- "Use my WikiDrive report rules and write this week's status report from these notes."
- "List my WikiDrive team workspaces and load my product team lineup."
- "Save this to my WikiDrive: in every email, put the conclusion in the first line."
- "Keep the decisions from this meeting as a WikiDrive document."
- "Add today's decision to my Release checklist document in WikiDrive."
- "Find my onboarding checklist in WikiDrive."
- "Undo that." (right after a save)

## Commands

In Claude Code and Cowork, and from the `/` menu in chat, you can also run:

| Command | What it does |
|---|---|
| `/wikidrive:load report` | Loads your rules, templates, and enabled Human Agents for a kind of work |
| `/wikidrive:save Put the conclusion first` | Saves a structured rule (and optional template) |
| `/wikidrive:keep Release checklist` | Keeps a distilled write-up from the conversation as a document |
| `/wikidrive:undo` | Undoes the latest WikiDrive save in the conversation |
| `/wikidrive:find checklist` | Finds a saved prompt, document, or Human Agent and opens or consults it |
| `/wikidrive:stats` | Shows your WikiDrive usage counts |

Claude doesn't start these commands on its own: they run when you type them or ask for what they do.

## What is in this plugin

- `.mcp.json`: the WikiDrive connector, `https://wikidrive.app/mcp`, a remote MCP server with OAuth 2.1 (DCR + PKCE). You sign in on wikidrive.app; the plugin holds no password, key or token. The entry also sends the header `X-WikiDrive-Mode: directory`, which asks WikiDrive's server for the same request-only instructions and tools it gives the WikiDrive connector in the Claude apps.
- `skills/wikidrive`: when and how Claude uses all thirteen WikiDrive tools, Know-How Graph rules, templates, workspaces, blackbox Human Agent consultation, and safety rules.
- `skills/load`, `skills/save`, `skills/keep`, `skills/undo`, `skills/find`, `skills/stats`: the commands above.

## Data

The plugin itself sends nothing and keeps nothing. Claude sends data to WikiDrive only through the connector's tools, over HTTPS, to your own WikiDrive account:

| When | What WikiDrive receives |
|---|---|
| Loading rules & workspaces | a topic name of 1–3 words, optional keywords (not stored), and optional workspace or member filter |
| Consulting a blackbox Human Agent | the target agent handle/ID and the task prompt for server-side execution |
| Searching | your search words (not stored) |
| Saving a rule | the short rules (and optional graph tags/template) you asked to save |
| Changing or removing a rule | the rule as saved, and the new wording |
| Keeping or changing a document | the distilled document text Claude wrote for you |
| Saving a prompt | the prompt or compiled skill you asked to save |
| Opening, undoing a document, usage counts | the ID of a prompt or document |

The plugin never sends your chat transcripts or local files. WikiDrive automatically masks built-in secrets and your custom secret terms, and salvages or refuses lines containing sensitive credentials or contact details. Saved rules and documents stay in your account until you delete them or close your account, and WikiDrive keeps aggregate usage counts without text. Details and retention periods are in the [privacy policy](https://wikidrive.app/en-global/privacy). See also the [terms](https://wikidrive.app/en-global/terms).

## Same features in ChatGPT

The WikiDrive plugin for ChatGPT uses the same WikiDrive account and the same thirteen tools (`wikidrive_recall`, `wikidrive_workspaces`, `wikidrive_consult_agent`, `wikidrive_capture`, `wikidrive_revise`, `wikidrive_open`, `wikidrive_search`, `wikidrive_save_prompt`, `wikidrive_create_doc`, `wikidrive_add_to_doc`, `wikidrive_edit_doc`, `wikidrive_undo_doc`, `wikidrive_stats`). One difference is on purpose: in ChatGPT, WikiDrive can load and save on its own; in Claude, it saves only when you ask.

## Troubleshooting

- **Claude says WikiDrive isn't connected**: connect it as in Get started, step 3 (or visit [wikidrive.app/en-global/connect](https://wikidrive.app/en-global/connect)). A connection expires 90 days after it was last used; connect again.
- **Claude didn't use your updated rules**: say "refresh my WikiDrive rules for this", or run `/wikidrive:load` with the kind of work.
- **A line was masked or left out**: WikiDrive protects passwords, keys, custom secret terms, and contact details. Ask Claude to rewrite any omitted lines with placeholders.
- **A long document didn't save**: one call takes up to 12,000 characters. Ask Claude to save it in parts.
- **Something was saved by mistake**: say "undo", or edit/delete it in [My Drive](https://wikidrive.app/studio).

## Support

Visit [wikidrive.app/en-global/connect](https://wikidrive.app/en-global/connect), open an issue at [github.com/wikidrive-app/wikidrive-claude-plugin](https://github.com/wikidrive-app/wikidrive-claude-plugin/issues), or email support@wikidrive.app.

## License

MIT, see LICENSE. The WikiDrive name and logo are not covered by the license.

## 한국어 안내

WikiDrive는 일의 종류마다 내가 정한 작업 규칙(Know-How Graph), 재사용 템플릿, 문서를 모아 두고 연결된 모든 AI에서 함께 쓰는 나만의 위키예요. 이 플러그인을 넣으면 Claude가 WikiDrive를 이렇게 써요.

- 내가 말하면 그 일의 규칙·템플릿을 불러오고, 내 WikiDrive 주제에 해당하는 일을 시작할 때도 불러올 수 있어요. [내 드라이브](https://wikidrive.app/studio)에서 규칙이나 Human Agent를 켜고 끈 뒤 다시 불러오면 최신 상태가 바로 반영돼요.
- 내 드라이브에 켜 둔 Human Agent와 초대된 비공개 팀 워크스페이스(`wikidrive_workspaces`) 중 지금 일에 맞는 것을 활용하고, IP 보호 대상인 유료 블랙박스 Human Agent는 원문 노출 없이 서버에서 안전하게 상담(`wikidrive_consult_agent`)해요. 내 에이전트를 만들어 공유·발행하려면 [내 드라이브](https://wikidrive.app/studio#creator)에서 바로 관리할 수 있어요.
- 저장한 프롬프트·문서·공개 Human Agent를 찾고(`/wikidrive:find`), 사용량을 보여 줘요(`/wikidrive:stats`).
- 규칙·템플릿 저장과 문서 정리는 내가 부탁할 때만 하고, 민감 정보와 내가 설정한 비밀 용어는 자동 마스킹돼요. 저장한 내용은 채팅에 한 줄로 알려 주고 "취소"라고 하면 바로 되돌려요.
- 플러그인 안에는 훅이나 스크립트가 없어요. 내 컴퓨터에서 아무것도 실행하지 않고, 컴퓨터에 아무것도 저장하지 않아요.
- 연결: claude.ai에서는 플러그인의 Connectors 탭에서 WikiDrive를 연결하고, Claude Code에서는 `/mcp` → `plugin:wikidrive:wikidrive` → Authenticate를 눌러요.
