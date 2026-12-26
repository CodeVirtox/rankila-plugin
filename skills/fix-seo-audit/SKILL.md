---
name: fix-seo-audit
description: Fix the findings of a Rankila SEO audit in the source code of the website that is open in the workspace. Use when the user asks to fix, triage or explain the SEO audit of a website that is in Rankila and whose code is in this repository.
---

# Fix a Rankila SEO audit in the code

The audit reports one finding per page. One template usually causes many of them, so the work is to find the few causes, not to patch pages one by one.

## 1. Match the audit to this repository

1. Call `list_sites`. Pick the website whose domain appears in this repository: site URL setting, sitemap, deployment config or README. If none matches, ask. Do not fix one website with the audit of another.
2. Call `get_latest_seo_audit`. Compare `summary.auditedAt` with the last deployments: a finding may be fixed already.
3. The tool returns at most 50 findings, critical first. If `totalIssues` is higher, say so. The rest shows up in the next audit.

## 2. Group findings by cause

Group by `title` first, then by the route that serves `affectedUrl` (`/blog/a` and `/blog/b` are one route). Then place each group:

| Where the cause is | Sign | Where to fix it |
| --- | --- | --- |
| Shared layout | The finding is on nearly every page | Layout, head or metadata helper |
| One route | The finding is on every page of one route | That route's template |
| Content | The finding is on some pages of a route | The text in Rankila, not the template |
| Hosting | Blocked, rate limited, slow | Firewall, cache or server settings |

Fix the shared layout first. It clears the most findings with one change.

## 3. Read each finding as the crawler sees it

The crawler requests each page once, as `RankilaBot`, and reads the HTML of that response. It does not run JavaScript. Check with the same view, not with the browser's element inspector:

`curl -s -A "RankilaBot" <affectedUrl>`

- **Content may require JavaScript**: fix this first. The crawler stops there for that page, so its missing title, description or H1 is not reported yet and appears in the next audit.
- **Missing title, description, canonical or H1**, but visible in the browser: the tag is added on the client. Move it to the server-rendered output.
- **Missing canonical URL**: build an absolute URL from the production domain and the path of the current page. A fixed value in the layout makes every page point to the home page, and the finding turns into **Canonicalized to another URL**, which hides pages from search engines.
- **Canonical points to foreign domain**: often a `localhost`, preview or `www` host from an environment variable. `www.example.com` and `example.com` count as different hosts.
- **Duplicate title or meta description**: the audit lists each page but not its twins. Fetch the listed pages and compare. If all pages of a route share the text, the route ignores the fields of the content.
- **Title too long** on most pages of a route: the template often adds the site name to each title. The limit is 60 characters with that suffix. Shorten or drop the suffix before you ask for shorter titles.
- **Images missing alt text**: only an absent `alt` attribute counts. `alt=""` is right for decorative images. Do not fill in invented descriptions to clear the finding.
- **Multiple H1 headings**: usually the logo or site name in the header is an H1 as well as the page title. Change the header, not the articles.
- **Page has noindex directive** or **Canonicalized to another URL**: may be on purpose, for example on filters, sign-in or thank-you pages. Ask before you remove it.
- **Broken internal link**: `affectedUrl` is the page that holds the link, not the broken address. If the target moved, change the link and add a redirect.
- **Orphan page**: the page is in the sitemap and no crawled page links to it. An audit reads a limited number of pages, so look for a link in the code before you add one.
- **Crawler was blocked** or **Rate limited**: nothing else was checked on that page. Tell the user which rule to change. Do not weaken the protection for all visitors.

## 4. Change the code

1. Show the user the groups, the cause of each and the files you would change, most pages first. Then make the changes they asked for.
2. Use what the project already has for metadata, such as its framework's metadata API or SEO component. Do not add a second source for the same tag.
3. For content findings, call `get_article`. Drafts can be changed with `update_draft_article`. Published articles cannot be changed from here: give the user the new title, description or text to paste in Rankila.

## 5. Verify

1. Build and start the website locally. For each group, request two pages with `curl` and check the tag in the response. Include a page that had no finding, to catch a regression.
2. For canonicals, check that two pages give two different URLs, both on the production domain.
3. The audit reads the public website, so it cannot confirm the fix before deployment. Say which findings are fixed in the code, which wait for the user in Rankila or in the hosting settings, and that a new audit is started in Rankila after deployment. Do not promise a score or a ranking.
