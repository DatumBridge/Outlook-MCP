# API — Outlook MCP

HTTP:

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | `{"status":"ok","service":"outlook-mcp"}` |
| GET | `/register` | Remote gateway install card (`server_id=outlook`, `tools[]`). No session. |
| POST | `/mcp/` | Streamable HTTP MCP |

MCP tools: `list_folders`, `list_messages`, `get_message`, `mark_message_read`, `mark_messages_read`, `send_message`, `create_draft`, `list_drafts`, `get_draft`, `send_draft`, `reply_message`.

Auth: `credentials_json` (vault inject) or `credentials_path`.

Graph: `https://graph.microsoft.com/v1.0/me/mailFolders`, `/me/messages`, `/me/sendMail`.

