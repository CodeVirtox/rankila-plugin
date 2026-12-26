# Rankila

Plugin that connects Cursor to [Rankila](https://rankila.com), a website and content management platform, through Rankila's remote MCP server.

## Before you connect

You need a Rankila account on the Pro or Agency plan.

## Use

1. Install the plugin and choose **Connect**.
2. Sign in on rankila.com and choose what to allow. You can allow reading only, or also saving drafts.
3. Ask, for example:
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

## Disconnect

In Rankila, open **Settings > AI apps** and disconnect the app. Its access stops at once.

## Privacy and support

- [Privacy policy](https://rankila.com/privacy)
- [Security](https://rankila.com/security)
- support@rankila.com

## License

The files in this repository are under the [MIT License](LICENSE). The Rankila service, name and logo are not.
