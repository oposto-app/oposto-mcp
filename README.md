# Oposto MCP server: social media posts, carousels and campaigns from Claude, ChatGPT, Cursor or any MCP client

**Oposto is a remote MCP server that lets an AI assistant plan, write, schedule and track social media posts in your brand's voice, on Instagram, TikTok, LinkedIn, Facebook, YouTube, X, Threads and Pinterest.** Connect it once with OAuth, then ask in plain language: "write 3 LinkedIn posts about our new feature and schedule them Tuesday to Thursday at 9 am".

| | |
|---|---|
| Server URL | `https://api.oposto.app/functions/v1/mcp` |
| Transport | Streamable HTTP (remote, nothing to install) |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration |
| Tools | 135 (50 read, 85 write), each annotated `readOnlyHint` or `destructiveHint` |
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
- "Turn this 2-hour Twitch VOD into 10 vertical clips with captions."
- "Rename the last 10 media I uploaded and move them into a folder called Summer 2026."

## Who writes your posts

When you ask for a post, a campaign plan, a reaction, a link page or a score, your assistant sends your request to Oposto, and **another AI model writes the result, not your assistant**. That AI is run by Oposto (made by Oboolot) on models hosted by OpenAI, Google (Gemini) and Anthropic. ElevenLabs turns speech into text when you ask for a transcript or for clips. Your assistant then shows you the text Oposto wrote. When you give the exact text yourself, it is saved word for word.

## Tools

**Read**: projects, the full brand profile (Content DNA: voice, audience, rules, products, colors, fonts), posts and schedule, campaigns, ideas, media library and folders, documents and memory files, videos, storyboards and quick clips, statistics and Oposto's reading of them, weekly inspirations (hooks, trends, posts to react to), competitors, radar watches, link-in-bio pages, notifications, quota, publish options, past Oposto conversations.

**Write**: create and edit posts, carousels, slides, images, voice-overs, videos, clips and whole campaigns, each with its own tool (`create_post`, `create_campaign`, `edit_post_text`, `set_post_images`, `generate_image`, `create_video`, `clip_long_video`…), schedule and move posts (`schedule_post`, `move_posts`), score a post before it goes out (`score_post`), organise the media library, edit the brand profile field by field, follow competitors and topics, build link-in-bio pages.

<details>
<summary>Full list of the 135 tools</summary>

| Tool | Type |
|---|---|
| list_my_projects, get_project_info, get_content_dna, list_networks, list_documents | read |
| get_document, check_quota, list_posts, get_post, list_scheduled_posts | read |
| get_publish_options, get_job_status, list_campaigns, get_campaign, list_ideas | read |
| list_assets, get_asset, list_media_folders, list_video_projects, get_video_project | read |
| list_quick_clips, list_avatars, search_voices, list_link_pages, get_insights_reading | read |
| get_analytics, get_weekly_inspirations, list_radar_watches, list_competitors, list_benchmark_syntheses | read |
| get_project_summary, list_inspirations, list_storyboards, get_storyboard, list_conversations | read |
| get_conversation, list_radar_searches, list_my_notifications, get_post_activity, find_sounds | read |
| search_stock_media, search_gifs, list_team_members, read_oposto_help, get_cutout | read |
| search_social_posts, read_post_comments, find_creators, get_trending_hashtags, get_import_status | read |
| update_content_dna, schedule_post, update_post, set_publish_options, archive_posts | write |
| delete_post, update_campaign, delete_campaign, create_idea, update_ideas | write |
| delete_ideas, import_media, update_assets, delete_assets, create_media_folder | write |
| create_post, edit_post_text, set_post_images, change_post_format, duplicate_post | write |
| score_post, add_post_comment, resolve_post_comment, create_share_link, set_post_sound | write |
| create_campaign, write_campaign_posts, move_posts, edit_campaign_posts, add_campaign_posts | write |
| undo_post_changes, transcribe_media, import_stock_media, import_gif, create_video_script | write |
| update_video_script, clip_long_video, schedule_videos, create_radar_watch, update_radar_watch | write |
| delete_radar_watch, run_radar_watch, sort_radar_post, add_competitor, remove_competitors | write |
| refresh_inspirations, refresh_analytics, update_brand_design, refresh_brand_profile, save_feedback | write |
| save_brand_rule, set_logo_rule, delete_brand_rules, add_product, update_product | write |
| remove_product, link_product_photos, set_networks, create_link_page, update_link_page | write |
| create_post_from_media, edit_post_slides, redo_post, replan_campaign, generate_image | write |
| edit_image, create_product_photos, create_meme, cut_out_subject, render_html_image | write |
| generate_voiceover, generate_dialogue, generate_music, create_video, edit_video | write |
| create_avatar, update_avatar, delete_avatars, design_avatar_voice, clone_avatar_voice | write |
| read_social_account, import_social_post, prepare_reaction, run_code, manage_ad_plan | write |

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
