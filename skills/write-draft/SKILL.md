---
name: write-draft
description: Write a new article or page and save it as a draft on one of the user's Rankila websites. Use when the user asks for an article, blog post or page for a website in Rankila.
---

# Write a draft in Rankila

1. Call `list_sites`. If there are several websites and the user did not name one, ask which one.
2. Call `list_articles` with a few words of the topic, so you do not repeat an article that exists.
3. Write the article in the language of the website, unless the user asks for another. Do not invent facts, figures or sources.
4. Call `create_draft_article` once. If the call fails without a clear answer, look with `list_articles` before you try again, or the draft may be saved twice.
5. Add an image with `add_image` only when the user gives one or asks for one.
6. Tell the user that the draft is saved and that they review and publish it in Rankila. Never say that it is published.
