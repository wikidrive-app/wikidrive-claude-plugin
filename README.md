# WikiDrive for Claude

Send a file to a chat. Pick it up in a new Claude conversation with the replies beside it.

[Connect your WikiDrive account](https://wikidrive.app/en-global/connect) in Claude. Start with My Chat to try the workflow on your own.

## Try it

1. Attach a small UTF-8 text file. Ask “Send this file to My Chat in WikiDrive.”
2. After the send succeeds, open a new conversation. Ask “In WikiDrive My Chat, open notes.txt and quote the last line.” Use the name you sent.
3. For a shared draft, ask “Read the replies to the design brief in Studio / Design on WikiDrive. Draft an answer here.” When it is ready, say “Send that answer as a reply to the same thread.”

Name a chat, DM or channel in the request. If the destination is missing, Claude should ask in the conversation. If there are several matches, pick the one you mean. To browse, ask “List my WikiDrive chats.” Selecting a name by itself leaves messages untouched.

## What moves where

The bundle contains skills and a remote MCP configuration. It connects to `https://wikidrive.app/mcp` over HTTPS. Claude uses the permissions of the WikiDrive account you connect. The skills tell Claude to act on explicit requests. A clear send request can post immediately, without a second confirmation. Ask for a draft to review it first.

| Your request | Data exchanged |
| --- | --- |
| List chats or read messages | WikiDrive receives the selected chat, thread, search terms, handoff code or limit as applicable. It returns the requested list, matching messages, handoff details and attachment references to Claude. |
| Post a message or reply | WikiDrive stores the text, destination, reply reference and any included handoff notes. People with access to the chat and their connected assistants can read this content. |
| Send a file | WikiDrive receives and stores the original bytes, filename, file details and any caption in the chosen chat. Check the file for private information before sending it. |
| Get an original | Claude can return a sign-in link to the file or read supported small text attachments. Opening or saving the original can transfer a copy to your device. |
| Use saved items | WikiDrive receives the requested topic, search, selected content, changes or item identifiers. It returns matching saved material, a change receipt or usage counts. Saving to My Drive and posting to a chat are separate actions. |

**Transfer limits.** This directory bundle uses the remote connector. With exact contents available, inline uploads support one file up to 2.5 MiB. Text previews support up to 256 KiB. Claude and your WikiDrive storage plan may impose lower limits. If Claude cannot access the original bytes, use the upload control in the intended WikiDrive chat. For larger downloads, open the authenticated file link. A link is a way to reach the file. A completed download saves a local copy.

**Saved items.** Use `/wikidrive:find` to search, `/wikidrive:load` to recall a topic, `/wikidrive:save` for a rule, `/wikidrive:keep` for a document and `/wikidrive:stats` for counts. `/wikidrive:bootstrap` prepares a personal overview for approval before saving. `/wikidrive:undo` covers supported rule or document changes. It cannot recall a chat message or attachment.

## 한국어

[WikiDrive 계정을 연결](https://wikidrive.app/ko-kr/connect)한 뒤 작은 텍스트 파일로 시작하세요.

- “이 파일을 WikiDrive 나와의 채팅에 보내 줘.”
- 새 대화에서 “나와의 채팅에 보낸 메모.txt를 열어 마지막 줄을 읽어 줘.”
- “디자인 채널의 시안에 달린 답글을 읽고 여기서 답장 초안만 써 줘.”

대상과 내용이 분명하면 요청한 채팅으로 바로 보낼 수 있습니다. 대상이 빠지면 대화에서 묻습니다. 보낸 글, 첨부 원본, 전달 메모는 그 채팅에 저장됩니다. 참여자와 연결된 비서도 접근할 수 있으니 공유할 내용을 먼저 확인하세요. 원본 전체를 읽을 수 있을 때 파일 하나당 2.5 MiB까지 전송하고, 256 KiB 이하의 텍스트를 미리 볼 수 있습니다. 더 큰 파일은 해당 채팅에서 올리거나 내려받으세요.

[Support](https://wikidrive.app/en-global/connect) · [Privacy Policy](https://wikidrive.app/en-global/privacy) · [Terms](https://wikidrive.app/en-global/terms) · [MIT license](LICENSE). The WikiDrive name and logo are excluded from the license.
