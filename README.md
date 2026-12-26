# Rankila for GitHub Copilot

Works on the SEO audit of your website where the cause is: in its source code. The plugin connects GitHub Copilot to [Rankila](https://rankila.com), a website and content management platform, through its remote MCP server.

It is made by Rankila. It needs a Rankila account on the Pro or Agency plan, which are paid plans, and a website that is connected to that account.

## Skills

| Skill | What it does |
| --- | --- |
| `fix-seo-audit` | Reads the latest audit, groups its findings by cause (layout, route, content or hosting), fixes the code in the open repository, and checks the server's HTML |
| `write-draft` | Checks for an existing article on the topic, writes a new one and saves it as a draft |

Example requests:

- "Fix the findings of my Rankila SEO audit in this repository."
- "Which findings of the audit come from the layout, and which from the articles?"
- "Write an article about this feature and save it as a draft in Rankila."

## Connect

After you install the plugin, sign in on rankila.com when Copilot asks, and choose what to allow: reading only, or also saving drafts. Sign-in uses OAuth. There is no key or token to configure. In Rankila, **Settings > AI apps** disconnects the app at once.

## Data and permissions

The plugin has no scripts and no hooks. It runs nothing on your computer by itself.

| Permission | Tools |
| --- | --- |
| Read | `list_sites`, `list_articles`, `get_article`, `get_latest_seo_audit`, `get_article_settings` |
| Save drafts (optional) | `create_draft_article`, `update_draft_article`, `add_image`, `update_article_settings`, `create_automation` |

- The tools receive only what Copilot puts in a call, such as a website id or the text of a draft. The skills never send your source code to Rankila.
- Copilot cannot publish, delete, or change a published article. New automations stay paused until you turn them on in Rankila.
- The server runs at rankila.com and is updated separately from this plugin.

## Limits

- An audit is started in Rankila. The plugin reads the latest one, up to 50 findings, the most severe first.
- 60 requests per minute, and per hour 30 new drafts and automations and 120 edits, for each account.

## Support

[Privacy policy](https://rankila.com/privacy) · support@rankila.com

The files in this repository are under the [MIT License](LICENSE). The Rankila service, name and logo are not.
