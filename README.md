<p align="center"><img src="assets/logo-512.png" width="96" height="96" alt="SEOPop logo"></p>

# SEOPop MCP server: SEO audit, keyword research and rank tracking

[Website](https://seopop.io) · [Setup](https://seopop.io/mcp/) · [Pricing](https://seopop.io/pricing/) · [Privacy](https://seopop.io/privacy/) · [Support](mailto:info@seopop.io)

Check and improve your website's SEO by asking in plain words. SEOPop returns scores, tables, charts and maps, and tells you what to fix first.

- **Website audit:** broken links, titles, indexing, structured data, mobile, security and Core Web Vitals.
- **Keyword research:** search volume, difficulty, ideas, competitor gaps and content briefs.
- **Rankings and traffic:** Google positions by country or city, and estimated organic traffic of any site.
- **Backlinks:** who links to you, broken links, spammy links and link building targets.
- **Local SEO:** Google Business Profile audits, reviews and Google Maps rankings across an area.
- **Google Search Console:** your clicks, queries and index status, read-only.
- **AI visibility:** how often ChatGPT, Claude, Gemini and Perplexity mention your own brand, with competitors you name shown only for comparison.

## Try asking

- "Audit example.com and tell me what to fix first."
- "Find keyword ideas for 'running shoes' in the US with volume and difficulty."
- "Where does example.com rank on Google for 'trail shoes' in the US?"
- "Audit my Google Business Profile and show where I rank on Google Maps for 'plumber'."
- "Which of my Search Console queries get many impressions but few clicks?"
- "Does ChatGPT mention my brand when people ask for running shoes?"

## What it can change

Connecting GitHub is optional. In repositories you choose, SEOPop can read code, create a branch, open a pull request with a fix, close it and delete the branch it made. To undo a merged fix, it opens another pull request. It never merges and never writes to a branch it didn't create: you review and merge.

No tool edits your live website, Google account or Business Profile, sends messages for you, makes payments or changes anyone's access.

## What it stores

Audits, map grids and most other results are saved in your SEOPop account together with your inputs. Search Console results aren't added to that history. Prepared code changes are stored encrypted for up to 7 days. Every tool result is also held for up to 24 hours so it can be delivered. The websites and brand names you check for AI visibility are kept in your account.

## Free trial

7 days, no credit card, with usage limits. Pull requests and rank tracking projects need a paid plan.

## Contents

- [What you can ask](#what-you-can-ask)
- [Install](#install)
- [Tools](#tools)
- [Ready-made prompts](#ready-made-prompts)
- [Plans and limits](#plans-and-limits)
- [Security and privacy](#security-and-privacy)
- [FAQ](#faq)

## What you can ask

- *"Run a technical SEO audit of example.com and list the five most important fixes."*
- *"Fix what SEOPop found on example.com in this project. Show me the changes before you edit."* (Claude Code)
- *"Find keyword ideas for 'running shoes' in Germany with volume and difficulty."*
- *"Which keywords do my three competitors rank for that I don't?"*
- *"Show the backlink profile of example.com and flag spammy links."*
- *"Is my brand mentioned when people ask ChatGPT, Gemini and Perplexity about CRM software?"*
- *"Write a content brief for 'best running shoes for flat feet' based on the pages that rank."*
- *"Compare the SEO health of my five client sites and tell me which one needs work first."*
- *"Build a 7×7 Geo-Grid for 'plumber' around my business and compare me with the top local competitors."*
- *"Audit my Google Business Profile against the businesses that outrank me."*

## Install

### Claude (claude.ai, desktop and mobile)

SEOPop is listed in Claude's connector directory: **[Add to Claude](https://claude.ai/plugins/id/plugin_01AdWWoCDrEFz1n3nEhakw9y)**. Open the listing, click **Connect** and sign in to SEOPop with a one-time email code.

To add it by hand instead:

1. Open **Settings → Connectors → Add custom connector**.
2. Name it **SEOPop** and paste `https://seopop.io/mcp`.
3. Click **Connect** and sign in to SEOPop with a one-time email code.

### Claude Code

Add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add seopop/SEO-Pop-MCP-Server
/plugin install seo-pop@seo-pop
```

The plugin registers the SEOPop MCP server (`.mcp.json`) and a skill that tells Claude which tool answers which SEO question.

### ChatGPT

In **Settings → Apps & Connectors → Advanced**, turn on developer mode, then **Create** a connector with the URL `https://seopop.io/mcp` and sign in.

### Other MCP clients (Cursor, VS Code, Windsurf and more)

Any client that supports remote MCP servers over Streamable HTTP with OAuth can connect:

```json
{
  "mcpServers": {
    "seo-pop": { "type": "http", "url": "https://seopop.io/mcp" }
  }
}
```

## Tools

Audits, map grids and most other results are saved in your SEOPop account so you can open them again. `github_fix_open` and `github_fix_undo` write to a GitHub repository you connected (see [Fixes as pull requests](#fixes-as-pull-requests)). The other tools change nothing outside your SEOPop account. No tool changes a live website, a Google account or a Business Profile. Rank tracking projects are created and changed in the [SEOPop panel](https://seopop.io/app/#/rank); `rank_projects` and `rank_project` read them.

### Technical SEO audit

| Tool | What it returns |
|---|---|
| **Audit a website** `audit_site` | Runs a technical SEO audit of a website and shows what is wrong with it: crawls its pages and finds problems such as broken links, missing or duplicate titles, noindex, redirects, sitemap and robots.txt errors, blocked AI crawlers, security issues and slow pages (Core Web Vitals). |
| **Open an existing audit** `get_audit` | Opens the results of the last SEO audit of a site, or of an audit by its scan_id: score, category scores, page counts and the top 25 findings. |
| **How to fix audit findings** `get_fixes` | Explains how to fix the issues an audit found in the website's own code: for each finding the pages to edit, the current and new value (or the rule for writing it) and example code for Next.js, React, HTML, PHP or WordPress. |
| **All findings of an audit** `get_findings` | Lists all issues a finished audit found, or those of one category such as speed, links or indexing, with severity, evidence, affected pages and the fix. |
| **Audit details of one page** `get_page` | Shows what the crawler saw on one page of an audited site: status code, title, meta description, canonical, robots, headings, word count, structured data types, links and response time. |

### Keyword research and content

| Tool | What it returns |
|---|---|
| **Keyword research and ideas** `keyword_ideas` | Finds new keywords around a topic for keyword research: phrases that contain it, related searches, questions people ask and easier keywords, each with monthly search volume, difficulty (0-100), CPC and intent in one country. |
| **Search volume and difficulty** `keyword_metrics` | Shows how many people search for a keyword each month, with difficulty, CPC, competition, search intent and the 12-month trend, for a list of up to 200 keywords in one country. |
| **Keyword gap with competitors** `keyword_gap` | Finds keywords that competitors rank for in Google and you do not, and shared keywords where you rank below or above them, with search volume, difficulty and every position. |
| **Content brief for a keyword** `content_brief` | Collects what a writer needs for a page on one keyword: search volume, difficulty, intent, the questions people ask, subtopic keywords, the pages that rank now, and word counts and headings of up to three of them. |
| **Google results for a keyword** `serp` | Shows the live Google results page (SERP) for one keyword in a country or city, on desktop or mobile: the ranking pages, ads, featured snippet, People Also Ask questions, local pack, and whether an AI Overview appears and whom it cites. |
| **Google Trends interest** `trends` | Shows how interest in up to 5 search terms changes over time in Google Trends, from the last 30 days to 5 years, in one country or worldwide. |

### Domain and competitor analysis

| Tool | What it returns |
|---|---|
| **Website traffic and rankings overview** `domain_overview` | Estimates how much Google traffic any website gets in one country and how it ranks: number of keywords, monthly organic visits and their ad value, top 3 and top 10 counts, new and lost keywords, 12-month trend, domain rank (0-100, an authority score) and referring domains. |
| **Keywords a website ranks for** `ranked_keywords` | Lists the keywords any website already ranks for in Google in one country, with position, ranking page, search volume, difficulty, intent and estimated traffic. |
| **Pages with the most search traffic** `top_pages` | Shows which pages of any website get the most visitors from Google in one country, with estimated traffic, number of ranking keywords and how many are in the top 3 and top 10. Use it to find a competitor's strongest content. |
| **Organic search competitors** `competitors` | Finds who a website's competitors are in Google's organic results in one country, by the number of keywords both rank for, with each site's total keywords, estimated traffic and average position. |
| **Competitor Google Ads keywords** `paid_keywords` | Shows which keywords a website advertises on in Google Ads in one country, with ad headline, ad position, landing page, CPC and an estimate of clicks and monthly spend. |
| **What a website is built with** `technologies` | Shows what a website is built with: CMS, shop system, analytics, ad and chat tools, CDN and frameworks, plus contact details and social profiles published on the site. |
| **Domain age and registration** `whois` | Shows when a domain was registered, how old it is, when it expires, its registrar and status, from the official registry. |

### Backlinks

| Tool | What it returns |
|---|---|
| **Backlink profile summary** `backlinks_summary` | Shows how many backlinks and referring domains a website or page has and how strong its link profile is: domain rank (0-100, an authority score), dofollow share, spam score, broken links, top countries and link types. |
| **List of backlinks** `backlinks` | Lists the individual links pointing to a domain or page: linking page, anchor text, target page, dofollow, authority, spam score and first seen date. |
| **Websites that link to a site** `referring_domains` | Lists the websites that link to a domain or page, one row per website, with authority, number of links, dofollow, spam score and first seen date. |
| **Backlink anchor texts** `anchors` | Shows which anchor texts (the clickable words) other sites use when they link to a domain or page, with linking domains, share, dofollow share and spam score for each. |
| **New and lost backlinks over time** `new_lost_backlinks` | Shows how a domain's backlinks changed over time: links and linking domains gained and lost per day, week or month, for the last 7 to 730 days, with totals. |
| **Backlink gap with competitors** `backlink_gap` | Finds websites that link to your competitors but not to you, as targets for link building and outreach. |
| **Backlinks to broken pages** `broken_backlinks` | Finds links from other websites that lead to missing or failing pages (404 or 5xx) on a domain, grouped by the page to restore or redirect, with the number of linking domains. |
| **Spammy backlinks and disavow list** `toxic_backlinks` | Finds spammy websites that link to a domain, worst first, with spam score and number of links, and a disavow list in Google's format for those scoring 60 or more. |
| **Spam score of domains** `spam_score` | Checks how spammy up to 100 domains look, with a score from 0 to 100 and a verdict (low, review, high). |
| **Pages with the most backlinks** `top_linked_pages` | Shows which pages of a website have the most backlinks and linking domains, with status code and page rank. |

### Rank tracking

| Tool | What it returns |
|---|---|
| **Check Google rankings now** `rank_check` | Checks where a website ranks in Google for up to 50 given keywords, in one country or city, on desktop or mobile, down to position 100. Shows position, ranking page and who is first. |
| **List rank tracking projects** `rank_projects` | Lists the user's rank tracking projects with domain, location, number of keywords, latest visibility, average position and last check, and how much of the plan's tracking limit is used. |
| **Rank tracking report** `rank_project` | Shows how the tracked Google rankings of the user's own project changed over time: positions, gains and losses, best position, visibility, average position and share of voice against the chosen competitors. |

### AI visibility of your own brand (ChatGPT, Gemini, Perplexity)

These reports follow your own brand and website. Your plan sets how many own brands you can follow.

| Tool | What it returns |
|---|---|
| **Does AI recommend your brand?** `ai_visibility` | Checks whether ChatGPT, Claude, Gemini and Perplexity mention or recommend your own brand when buyers ask them for advice (AI visibility, also called LLM visibility, GEO or AEO). Competitors you name are counted only for comparison. |
| **Your brand in AI answers (index)** `ai_mentions` | Counts how often your own brand or website is mentioned in Google AI Overviews, AI Mode and ChatGPT answers, from an index of stored AI answers, with the estimated monthly searches of the questions behind them. |
| **AI Overview check for a keyword** `ai_overview` | Checks whether Google shows an AI Overview for one keyword, which sources it cites and whether your own domain is among them. |

### Local SEO, Google Business Profile and Maps rank grids

| Tool | What it returns |
|---|---|
| **Google Maps rank grid (Geo-Grid)** `geo_grid` | Shows where a business ranks on Google Maps for a search phrase at many points around it, as a map grid (local rank tracking). |
| **Find a local business** `business_lookup` | Finds a local business by name, website or phone number and returns its address, phone, website and category. |
| **Nearby businesses of the same kind** `local_competitors` | Lists businesses of the same category near a place, nearest first, for example dentists around an address. |
| **Google Business Profile audit** `gbp_audit` | Checks a Google Business Profile (formerly Google My Business) and shows how to improve it: description, hours, contact details, claim status, posts, review replies and unanswered questions, with categories, photos, rating and review count compared to nearby competitors. |
| **Google reviews analysis** `gbp_reviews` | Analyses the Google reviews of a business: star distribution, new reviews per month, how often and how fast the owner replies, what customers praise or complain about, and reviews of 3 stars or less from the last year without a reply. |
| **Google Business Profile posts** `gbp_posts` | Shows the newest public posts on a business's Google Business Profile: text, date, link and image, and how recently and regularly it posts. |
| **Name, address and phone check** `nap_check` | Checks whether a business's name, address and phone number are the same on its website, on Google and in open map data (NAP consistency). |
| **Business directory listings check** `local_citations` | Checks in which online directories and open map datasets a business is listed, and finds missing, duplicate and closed entries (local citations). |

### Google Search Console (your own sites)

Connect once at [seopop.io/account/google/connect](https://seopop.io/account/google/connect) with the Google account that owns the site. SEOPop asks for read-only Search Console access and your Google email address.

| Tool | What it returns |
|---|---|
| **Search Console properties** `gsc_sites` | Lists the sites (properties) in the user's connected Google Search Console account with the permission level, and those not verified yet. |
| **Search Console clicks and queries** `gsc_performance` | Shows Google Search traffic from Search Console: clicks, impressions, CTR and average position of the user's own site, by query, page, country, device or date. |
| **Search Console: is this page indexed?** `gsc_url_inspect` | Checks whether a page of the user's own site is indexed by Google and why not: coverage state, last crawl, robots and noindex state, the canonical Google chose and the rich results verdict. |
| **Search Console sitemaps** `gsc_sitemaps` | Shows the sitemaps submitted to Google Search Console for the user's own site: when Google last read them, whether they are pending, errors, warnings and the number of submitted URLs. |

### Fixes as pull requests

These tools work only after you connect GitHub in SEOPop and choose the repositories it may use. You can remove the access at any time on GitHub or in the SEOPop panel.

| Tool | What it does |
|---|---|
| **Your repositories** `github_repos` | Lists the repositories you gave access to. Reads only. |
| **Search the code** `github_search` | Finds a text or a file in one of these repositories. Reads only. |
| **Read a file** `github_read` | Reads one file. Files with secrets or build settings are not available. |
| **Prepare a fix** `github_fix_preview` | Shows the exact changes as a diff. Writes nothing to GitHub; the draft is kept encrypted in your SEOPop account for up to 7 days. |
| **Open the pull request** `github_fix_open` | **Writes to GitHub:** creates a new `seopop/` branch and opens a pull request with the changes you saw. Never merges. |
| **Check fixes** `github_fixes` | Shows your fixes and whether their pull requests are open, merged or closed. |
| **Undo a fix** `github_fix_undo` | **Writes to GitHub:** discards a draft, or closes the open pull request and deletes the branch SEOPop created for it. If the fix was already merged, it opens a second pull request that restores the files. |

## Ready-made prompts

SEOPop also publishes eleven prompt templates (MCP prompts). In Claude they appear in the **+** menu under SEOPop; each asks for a few values, such as a URL or a keyword, and runs the right tools.

| Prompt | Asks for | What you get |
|---|---|---|
| Audit a website | URL | Technical SEO audit with the most important fixes first |
| Fix audit findings in my code | URL | In Claude Code: the audit findings fixed in your project, after you approve the plan |
| Google Maps rank grid | Business, keyword, city | Geo-Grid ranks across the area and the competitors that win |
| AI search visibility | Your brand, your website | How often ChatGPT, Claude, Gemini and Perplexity mention and cite your brand |
| Backlink review | Domain | Profile strength, spammy links, broken backlinks to recover |
| Competitor keyword gap | Domain, competitors (optional), country (optional) | The ten best keywords competitors rank for and you don't |
| Content brief | Keyword, country (optional) | Intent, outline, questions and subtopics from the ranking pages |
| Business Profile audit | Business, city | Profile gaps against local competitors and reviews needing a reply |
| Search Console opportunities | Site | High-impression, low-CTR queries and pages close to page one |
| Keyword research | Seed keyword, country (optional) | Keyword ideas grouped by topic and intent |
| Check Google rankings | Domain, keywords, location (optional) | Live positions and the keywords closest to the top |

## Plans and limits

| | Free trial (7 days) | Starter | Pro | Agency | Enterprise |
|---|---|---|---|---|---|
| Price per month | $0 for 7 days | $29 | $79 | $199 | $499 |
| Pages per audit | 100 | 1,000 | 5,000 | 20,000 | 50,000 |
| Audits per day | 3 | 20 | 60 | 300 | Unlimited |
| Data lookups per month (keywords, rankings, backlinks, local, reviews) | 15 | 500 | 2,500 | 6,000 | 20,000 |
| Geo-Grids per month (largest grid) | 2 (5×5) | 30 (7×7) | 150 (9×9) | 250 (13×13) | 600 (15×15) |
| Own brands in AI visibility | 1 | 1 | 5 | 30 | 100 |
| AI visibility checks per month | 3 | 50 | 250 | 600 | 2,000 |
| Business Profile audits per month | 2 | 30 | 150 | 750 | 3,000 |

The free trial runs for 7 days after sign-up, once per person; then a paid plan keeps the tools running, and saved results stay in your account. When a limit is reached, the tools answer with the plans link instead of an error. Yearly billing costs ten months' price. Current prices and limits: [seopop.io/pricing](https://seopop.io/pricing/).

## Security and privacy

- Sign-in uses OAuth 2.1 with PKCE; the assistant never sees your password. You can disconnect at any time in your client or in the SEOPop panel.
- Search Console access is read-only (`webmasters.readonly`); the refresh token is stored encrypted and can be removed at any time in the SEOPop panel or in your Google account.
- Search results, Google Maps results, reviews, keyword, backlink and AI answer data come from data providers. Local business data also comes from open datasets (Overture Maps, Foursquare OS Places, OpenStreetMap).
- GitHub access covers only the repositories you choose and can be removed at any time on GitHub or in the SEOPop panel.
- Text from web pages, reviews and search results is passed to the assistant as data, marked as untrusted.
- Privacy policy: [seopop.io/privacy](https://seopop.io/privacy/) · Terms: [seopop.io/terms](https://seopop.io/terms/)

## FAQ

**What is a Geo-Grid?**
A Geo-Grid checks where a business ranks on Google Maps for one search phrase from every point of a grid laid over its area (3×3 up to 15×15). The map shows each point's rank, so you can see where you win and where competitors take the searches.

**Do I need a SEOPop account?**
Yes. Sign-in happens once when you connect, and the 7-day free trial needs no credit card.

**Which countries are supported?**
Keyword, SERP, ranking and backlink tools work for most countries and languages Google serves. Local tools work worldwide; give a place as "City, Country" or coordinates.

**Can the assistant change my website or Business Profile?**
Not directly. If you connect GitHub, it can open a pull request with a fix in your website's repository after you agree to the changes; your site changes only when you merge it. No tool changes a Business Profile or a Google account. Most results are saved in your own SEOPop account.

**Who makes SEOPop?**
SEOPop is built by [Opus Growth](https://opus-growth.com). Questions and bug reports: [info@seopop.io](mailto:info@seopop.io) or a GitHub issue in this repository.

## Listed in

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.seopop) as `io.github.seopop/seo-pop`, and [Glama](https://glama.ai/mcp/connectors/io.github.seopop/seo-pop).

## License

The plugin files in this repository are released under the [MIT License](LICENSE). The SEOPop service is subject to its [terms](https://seopop.io/terms/).
