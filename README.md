# Rankila

Connects your AI app, such as Claude or Cursor, to [Rankila](https://rankila.com), a website and content management platform, through Rankila's remote MCP server.

## Before you connect

You need a Rankila account on the Pro or Agency plan.

## Connect

1. Install the plugin and choose **Connect**. Without the plugin, add `https://rankila.com/api/mcp` as a custom connector or MCP server.
2. Sign in on rankila.com and choose what to allow. You can allow reading only, or also saving drafts.
3. Ask, for example:
   - "List my Rankila websites and their latest articles."
   - "Which SEO issues should I fix first on my website?"
   - "Write an article for my website and save it as a draft."
   - "Prepare a weekly automation that writes articles for my website."

Sign-in uses OAuth. There is no client ID, secret or token to configure.

## What agents can do

| Permission | Tools |
| --- | --- |
| Read | `list_sites`, `list_articles`, `get_article`, `get_latest_seo_audit`, `get_article_settings` |
| Save drafts (optional) | `create_draft_article`, `update_draft_article`, `add_image`, `update_article_settings`, `create_automation` |

Agents cannot publish, delete, or change a published article. New automations stay paused until you turn them on in Rankila.

The plugin also has one skill, `write-draft`, which guides the agent when it writes an article or page.

## Limits

- 60 requests per minute per account.
- 30 new drafts and automations, and 120 edits, per hour per account.
- Images up to 25 MB.

Articles written in the conversation use no Rankila credits. Articles written by an automation that you turned on use the credits of your plan.

## If something does not work

- **The tools say that AI agent access is not included:** your plan is not Pro or Agency.
- **"This connection can only read":** connect Rankila again and allow drafts.
- **The app asks you to sign in again:** a connection ends after 30 days without use, or when you change your password.

## Disconnect

In Rankila, open **Settings > AI apps** and disconnect the app. Its access stops at once.

## Privacy and support

- [Privacy policy](https://rankila.com/privacy)
- [Security](https://rankila.com/security)
- support@rankila.com

## License

The files in this repository are under the [MIT License](LICENSE). The Rankila service, name and logo are not.
