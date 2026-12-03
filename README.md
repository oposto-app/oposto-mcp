# Oposto MCP server: social media posts, carousels and campaigns from Claude, ChatGPT, Cursor or any MCP client

**Oposto is a remote MCP server that lets an AI assistant plan, write, schedule and track social media posts in your brand's voice, on Instagram, TikTok, LinkedIn, Facebook, YouTube, X, Threads and Pinterest.** Connect it once with OAuth, then ask in plain language: "write 3 LinkedIn posts about our new feature and schedule them Tuesday to Thursday at 9 am".

| | |
|---|---|
| Server URL | `https://api.oposto.app/functions/v1/mcp` |
| Transport | Streamable HTTP (remote, nothing to install) |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration |
| Tools | 55 (39 read, 16 write), each annotated `readOnlyHint` or `destructiveHint` |
| Networks | Instagram, TikTok, LinkedIn, Facebook, YouTube, X, Threads, Pinterest |
| Account | An [Oposto](https://oposto.app) account (free plan available) |

## Connect in one minute

**Claude (web, desktop, mobile)**: Settings > Connectors > Add custom connector, paste the server URL, then sign in to Oposto.

**ChatGPT**: Settings > Plugins > Add custom MCP server, paste the server URL, then sign in to Oposto.

**Claude Code**

```bash
claude mcp add --transport http --scope user oposto https://api.oposto.app/functions/v1/mcp
claude mcp login oposto
```

**Codex**

```bash
codex mcp add oposto --url https://api.oposto.app/functions/v1/mcp
```

**Cursor, Windsurf, Kiro and other clients** (`mcp.json`)

```json
{ "mcpServers": { "oposto": { "url": "https://api.oposto.app/functions/v1/mcp" } } }
```

**All terminal agents at once** (Claude Code, Codex, Gemini CLI, OpenClaw, Cursor, Kiro, Windsurf, Hermes; macOS and Linux; backs up every file it touches):

```bash
curl -fsSL https://oposto.app/install.sh | sh
```

Step-by-step guides for each assistant: [oposto.app/en/agents](https://oposto.app/en/agents).

## What you can ask

- "List my posts scheduled this week on Instagram and LinkedIn."
- "Read my brand profile and write 3 LinkedIn posts about our new feature, then schedule them Tuesday, Wednesday and Thursday at 9 am."
- "Find the photos in the Products folder and make a carousel from them."
- "What worked best on my account this month? Prepare three post ideas in the same spirit and add them to my idea board."
- "Turn this 2-hour Twitch VOD into 10 vertical clips with captions." (through the `assistant` tool)
- "Rename the last 10 media I uploaded and move them into a folder called Summer 2026."

## Tools

**Read**: projects, the full brand profile (Content DNA: voice, audience, rules, products, colors, fonts), posts and schedule, campaigns, ideas, media library and folders, documents and memory files, videos, storyboards and quick clips, statistics and Oposto's reading of them, weekly inspirations (hooks, trends, posts to react to), competitors, radar watches, link-in-bio pages, notifications, quota, publish options, past Oposto conversations.

**Write**: `assistant` (creates posts, carousels, slides, videos and campaigns, and runs any skill of the Oposto chat), `update_post`, `schedule_post`, `set_publish_options`, `archive_posts`, `delete_post`, `update_campaign`, `delete_campaign`, `update_content_dna` (field by field, guarded against concurrent edits), `import_media`, `update_assets`, `delete_assets`, `create_media_folder`, `create_idea`, `update_ideas`, `delete_ideas`.

<details>
<summary>Full list of the 55 tools</summary>

| Tool | Type |
|---|---|
| list_my_projects, get_project_info, get_project_summary, check_quota | read |
| get_content_dna | read |
| list_posts, list_scheduled_posts, get_post, get_publish_options | read |
| list_campaigns, get_campaign | read |
| list_ideas, list_inspirations, get_weekly_inspirations | read |
| list_assets, get_asset, list_media_folders, list_documents, get_document | read |
| list_video_projects, get_video_project, list_storyboards, get_storyboard, list_quick_clips | read |
| get_analytics, get_insights_reading, list_benchmark_syntheses, list_competitors | read |
| list_radar_searches, list_radar_watches, list_networks, list_avatars, search_voices | read |
| list_link_pages, list_project_skills, list_conversations, get_conversation, list_my_notifications, get_job_status | read |
| assistant | write |
| update_post, schedule_post, set_publish_options, archive_posts, delete_post | write |
| update_campaign, delete_campaign, update_content_dna | write |
| import_media, update_assets, delete_assets, create_media_folder | write |
| create_idea, update_ideas, delete_ideas | write |

</details>

## Safety

- Everything the assistant creates is a **draft** you review in the Oposto app. A post goes out only once scheduled with an approved version on a connected account.
- No immediate publishing, no billing, no team management from the connector.
- Your permissions are the same as in the app: a read-only team member cannot change anything.
- Tool descriptions contain no hidden instructions. Oposto never reads your assistant's memory or history; it keeps a call log without arguments.

## Skills

Writing and format skills that go with this server (hooks, story loops, carousels, short video scripts, founder posts on LinkedIn): [oposto-skills](../oposto-skills).

## Links

- Product: [oposto.app](https://oposto.app)
- Documentation: [oposto.app/help/oposto-connect](https://oposto.app/help/oposto-connect)
- Privacy: [oposto.app/en/privacy-policy](https://oposto.app/en/privacy-policy)
- Support: support@oboolot.com

---

Oposto est édité par Oboolot (France). Le connecteur marche aussi en français : écrivez vos demandes dans votre langue.
