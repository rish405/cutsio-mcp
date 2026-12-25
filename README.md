# Cutsio

Search and organize a Cutsio video workspace from an MCP client.

Cutsio is a video workspace for teams that need to find footage, cite exact
moments, and keep a library organized. This plugin connects to Cutsio's hosted
MCP server; there is no local process and no API key to copy.

## Install

Point your client at `https://studio.cutsio.com/mcp` and sign in with Cutsio
when the OAuth consent screen appears. The connection requests two scopes:

- `assets:read` — search (metadata, transcripts, and visual/audio moments), listings, transcripts, storyboards, custom field definitions, review comments, and plan usage.
- `assets:write` — create folders/collections, move assets, update asset metadata, and post review comments.

Any workspace member on the Studio or Enterprise plan can connect.

## Tools

| Tool | What it does |
| --- | --- |
| `search_assets` | Search titles, summaries, notes, and transcripts |
| `search_transcripts` | Semantic transcript search with timestamped moments grouped by asset |
| `search_visual_moments` | Visual, audio, or multimodal search across visually indexed footage with timestamped moments grouped by asset |
| `get_asset` | Read one asset's summary, chapters, key moments, technical media specs, transcript capabilities, `visual_index_status`, tags, file note, custom metadata, status, and review link |
| `get_workspace_usage` | Read the plan and remaining balances |
| `get_transcript` | Read a transcript as integer-millisecond segments, with optional word-level timestamps (`includeWords: true`) |
| `get_storyboard` | Read a timestamped visual storyboard contact-sheet image and tile grid for one asset |
| `list_assets` | List assets with folder, collection, unfiled, text, and cursor filters |
| `list_collections`, `list_collection_videos` | List collections and their assets |
| `list_custom_fields` | List workspace custom metadata field definitions |
| `list_review_comments` | List timestamped review comment threads and summary counts on an asset |
| `list_folders`, `create_folder`, `move_video_to_folder` | Organize the folder tree |
| `create_collection`, `move_video_to_collection` | Create collections and move assets into or out of them |
| `update_asset` | Update an asset's title, tags, file note, or custom metadata |
| `add_review_comment` | Post a timestamped review thread or reply to an existing thread |

Writes are workspace-scoped, rate-limited, and recorded in the workspace audit
trail. The connector never returns media URLs or playback credentials. For local editing or rendering, use the Cutsio CLI (`npm i -g cutsio`) to download mezzanine masters (`cutsio download --video <assetId>`) and upload finished cuts (`cutsio upload <file>`).

## Links

- Documentation: https://cutsio.com/mcp
- Privacy policy: https://cutsio.com/privacy-policy
- Terms of service: https://cutsio.com/terms-of-service
- Support: support@cutsio.com
