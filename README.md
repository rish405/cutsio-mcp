# Cutsio

Search and organize a Cutsio video workspace from an MCP client.

Cutsio is a video workspace for teams that need to find footage, cite exact
moments, and keep a library organized. This plugin connects to Cutsio's hosted
MCP server; there is no local process and no API key to copy.

## Install

Point your client at `https://studio.cutsio.com/mcp` and sign in with Cutsio
when the OAuth consent screen appears. The connection requests two scopes:

- `assets:read` — search, listings, transcripts, and plan usage.
- `assets:write` — create folders and move assets.

Any workspace member on the Studio or Enterprise plan can connect.

## Tools

| Tool | What it does |
| --- | --- |
| `search_assets` | Search titles, summaries, notes, and transcripts |
| `search_transcripts` | Semantic transcript search with timestamped moments grouped by asset |
| `get_asset` | Read one asset's summary, tags, status, and review link |
| `get_workspace_usage` | Read the plan and remaining balances |
| `get_transcript` | Read a transcript as timestamped segments |
| `list_assets` | List assets with folder, collection, unfiled, text, and cursor filters |
| `list_collections`, `list_collection_videos` | List collections and their assets |
| `list_folders`, `create_folder`, `move_video_to_folder` | Organize the folder tree |

Writes are workspace-scoped, rate-limited, and recorded in the workspace audit
trail. The connector never returns media URLs or playback credentials.

## Links

- Documentation: https://cutsio.com/mcp
- Privacy policy: https://cutsio.com/privacy-policy
- Terms of service: https://cutsio.com/terms-of-service
- Support: support@cutsio.com
