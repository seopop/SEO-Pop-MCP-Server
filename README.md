<p align="center"><img src="assets/logo-512.png" width="96" height="96" alt="SEOPop logo"></p>

<h1 align="center">SEOPop MCP Server: SEO and AI search for one site or many</h1>

<p align="center"><b>SEO and AI search for one site or many: site audits, keywords, backlinks, competitors, rank tracking, content briefs, ChatGPT, Gemini and Perplexity mentions, Business Profile and Maps rank grids.</b></p>

<p align="center">
<a href="https://seopop.io">Website</a> ·
<a href="https://seopop.io/mcp/">Connector setup</a> ·
<a href="https://seopop.io/pricing/">Pricing</a> ·
<a href="https://seopop.io/privacy/">Privacy</a> ·
<a href="mailto:info@seopop.io">Support</a>
</p>

SEOPop brings a full SEO toolkit into Claude: technical audits, keyword and backlink data, competitor research, rank checks, content briefs, AI search visibility and local SEO, for one site or many.

Site audits: crawls your site and checks indexing, content, links, schema, security, mobile and Core Web Vitals, then puts the most important issues first so you know what to fix.

Keywords: search volume, difficulty, CPC, intent and trends, keyword ideas and question keywords, and a keyword gap against up to 3 competitors.

Backlinks: referring domains, anchor texts, new and lost links, broken backlinks to win back, toxic links for a disavow list, and a link gap list for outreach.

Competitors and rankings: organic competitors, top pages, ranking keywords, estimated traffic, paid keywords, live Google positions for up to 50 keywords by country or city, and rank tracking reports with share of voice.

Content: data-based briefs with the outlines of the ranking pages, the questions people ask and the subtopics to cover.

AI search: asks ChatGPT, Claude, Gemini and Perplexity real buyer questions and reports how often your brand is mentioned and cited and which competitors appear instead. Also shows mentions in Google AI Overviews and AI Mode.

Local SEO: Google Business Profile audit against nearby competitors, review analysis, Google Maps geo-grid rank maps from 3×3 to 15×15, NAP consistency and directory citations.

Try: "Audit example.com and tell me what to fix first", "Where do I rank on Google Maps for 'plumber' across my city?", "Does ChatGPT recommend my brand?"

The SEOPop web panel keeps your audit history, re-audits your verified sites every week and emails you when the score drops, and creates white-label client reports on the Agency plan. There is a 7-day free trial. Paid plans add more sites, up to unlimited, plus more lookups and tracked keywords. SEOPop never changes your website.

- **Endpoint:** `https://seopop.io/mcp` (Streamable HTTP, OAuth 2.1 sign-in)
- **Changes nothing outside SEOPop:** no tool changes a website, a Google account or a Business Profile
- **Visual results:** score cards, tables, charts and an interactive Geo-Grid map inside the chat (MCP Apps)
- **One site or many:** audit and compare as many sites as your plan allows, from one chat
- **7-day free trial:** no credit card; paid plans raise the limits
- **Listed in:** the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.seopop) as `io.github.seopop/seo-pop` and on [Glama](https://glama.ai/mcp/connectors/io.github.seopop/seo-pop)

[![SEOPop MCP connector](https://glama.ai/mcp/connectors/io.github.seopop/seo-pop/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.seopop/seo-pop)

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

No tool changes a website, a Google account or a Business Profile. `audit_site`, `geo_grid` and `gbp_audit` save their result in your SEOPop account so you can open it again, and every other tool only reads data. Rank tracking projects are created and changed in the [SEOPop panel](https://seopop.io/app/#/rank); `rank_projects` and `rank_project` read them.

### Technical SEO audit

| Tool | What it returns |
|---|---|
| **Audit a website** `audit_site` | Run a full technical SEO audit of a website (crawl, indexing, content, links, schema, security, Core Web Vitals). |
| **Audit summary** `get_audit` | Get the summary and top findings of an audit by its id. |
| **Fix recipes** `get_fixes` | What to change for each finding: the page, the current value, the new value and example code for Next.js, React, HTML, PHP or WordPress. |
| **Audit findings** `get_findings` | List all findings of an audit, optionally for one category (indexing, content, links, speed, mobile, schema, security, international, social, local). |
| **Audited page details** `get_page` | Get what the crawler saw on one page of an audited site: status, title, description, canonical, robots, headings, word count, schema types, links, load time. |

### Keyword research and content

| Tool | What it returns |
|---|---|
| **Keyword ideas** `keyword_ideas` | Keyword ideas for a seed keyword in one country: suggestions that contain the seed, related searches and broader ideas, each with monthly volume, difficulty (0-100), CPC, intent and SERP features. |
| **Keyword metrics** `keyword_metrics` | Search volume, difficulty, CPC, competition, intent, 12-month trend and SERP features for up to 200 keywords in one country. |
| **Keyword gap** `keyword_gap` | Keyword gap between a domain and up to 3 competitors : missing (all competitors rank, you don't), untapped (at least one competitor ranks, you don't), weak (you rank below all of them), strong (you rank above all of them) and shared keywords, with volume, difficulty and positions. |
| **Content brief** `content_brief` | Data-based content brief for a keyword: search volume, difficulty and intent, SERP features, questions people ask, the pages that rank with their word counts and heading outlines, and subtopic keywords to cover. |
| **Google search results** `serp` | Live Google results for a keyword in one country (desktop or mobile): organic positions with domains, SERP features, whether an AI Overview appears and which sources it cites, People Also Ask questions, featured snippet and ads. |
| **Search trends** `trends` | Google Trends interest over time (0-100) for up to 5 keywords in one country or worldwide, with average, latest value, peak period and change over the period. |

### Domain and competitor analysis

| Tool | What it returns |
|---|---|
| **Domain overview** `domain_overview` | Organic search overview of any domain in one country: ranking keywords, estimated monthly traffic and its ad value, top-3/top-10 counts, position distribution, keywords won and lost, paid search footprint, 12-month traffic history, plus domain rank and referring domains. |
| **Ranking keywords** `ranked_keywords` | Keywords a domain ranks for in Google in one country, with position, ranking URL, search volume, difficulty, intent and estimated traffic. |
| **Top pages by traffic** `top_pages` | Pages of a domain that get the most estimated organic traffic in one country, with keywords per page and how many rank in the top 3 and top 10. |
| **Organic competitors** `competitors` | Organic search competitors of a domain in one country: sites ranking for the same keywords, with keywords in common, their total keywords and traffic, and average position on the shared keywords. |
| **Paid search keywords** `paid_keywords` | Google Ads footprint of a domain in one country: paid keywords, estimated monthly ad spend, ad copy and the landing pages used. |
| **Technology stack** `technologies` | Technologies a website uses (CMS, analytics, ads, CDN, ecommerce, chat...), grouped by category, plus public contact details found on the site. |
| **Domain age and WHOIS** `whois` | Domain registration facts: creation date and age, expiry date, registrar and status, plus link counts. |

### Backlinks

| Tool | What it returns |
|---|---|
| **Backlink profile** `backlinks_summary` | Backlink profile of a domain or page: domain rank (0-100), backlinks, referring domains, dofollow share, spam score, broken links, new and lost backlinks and referring domains in the last 30 days, top countries and link types. |
| **Backlinks** `backlinks` | Individual backlinks to a target: linking page, anchor text, target page, dofollow, authority, spam score and dates. |
| **Referring domains** `referring_domains` | Domains linking to a target, with their authority, number of links, dofollow status, spam score and first seen date. |
| **Backlink anchor texts** `anchors` | Anchor texts used in links to a target, with how many domains use each, nofollow share and spam score. |
| **New and lost backlinks** `new_lost_backlinks` | New and lost backlinks and referring domains over time for a domain (daily, weekly or monthly), with totals. |
| **Backlink gap** `backlink_gap` | Link gap: domains that link to your competitors but not to you (outreach list), with authority, spam score and how many competitors each links to. |
| **Broken backlinks** `broken_backlinks` | Backlinks that point to broken pages (404/5xx) on a domain, grouped by the page to fix, with how many domains link to each. |
| **Spammy backlinks** `toxic_backlinks` | Spam review of a domain's backlink profile: linking domains with a high spam score (default 50+), sorted worst first, with how many links each sends. |
| **Spam score** `spam_score` | Spam score (0-100) of up to 100 domains at once, e.g. |
| **Most linked pages** `top_linked_pages` | Pages of a domain with the most backlinks and referring domains (best by links). |

### Rank tracking

| Tool | What it returns |
|---|---|
| **Rank check** `rank_check` | Live Google positions of a domain for up to 50 keywords in one country or city, on desktop or mobile (checks the top 100). |
| **Rank tracking projects** `rank_projects` | List your rank tracking projects with their latest visibility and average position. |
| **Rank tracking project** `rank_project` | Rank tracking report of one project: positions, changes, best positions, visibility, average position, share of voice against competitors and history over the last days. |

### AI search visibility (ChatGPT, Gemini, Perplexity)

| Tool | What it returns |
|---|---|
| **AI visibility** `ai_visibility` | Does a brand show up in AI assistants? Asks ChatGPT, Claude, Gemini and Perplexity real buyer questions (yours, or built from the domain's top keywords) and reports how often the brand is mentioned and cited, which competitors are named, and which sources the assistants cite. |
| **AI mentions** `ai_mentions` | How often a domain or brand is mentioned in Google AI Overviews/AI Mode and ChatGPT answers, from an index of AI answers (mentions and the AI search volume of the questions where it appears). |
| **Google AI Overview** `ai_overview` | Google AI Overview for a keyword: whether one appears, its text, the sources it cites, and whether a given domain is cited or mentioned. |

### Local SEO, Google Business Profile and Maps rank grids

| Tool | What it returns |
|---|---|
| **Geo-Grid local rank map** `geo_grid` | Geo-grid local rank tracking: checks where a business ranks on Google Maps for a search phrase at every point of an N×N grid around it (3, 5, 7, 9, 11, 13 or 15 per side), like customers searching from different streets. |
| **Find a local business** `business_lookup` | Find a local business by name, website or phone number near a place. |
| **Local competitors** `local_competitors` | List businesses of the same category near a point from our open business database (free), nearest first. |
| **Business Profile audit** `gbp_audit` | Audit a Google Business Profile against the top local competitors: categories, description, hours, photos, website, phone, attributes, claim status, rating, review count, review velocity, reply rate, posting frequency and unanswered questions. |
| **Google reviews analysis** `gbp_reviews` | Analyse the Google reviews of a business: rating distribution, reply rate and reply speed, new reviews per month, recurring positive and negative themes, and recent low-star reviews that still need a reply. |
| **Business Profile posts** `gbp_posts` | List the recent Google Business Profile posts (updates, offers, events) of a business and how often it posts. |
| **NAP consistency check** `nap_check` | Check that the business name, address and phone (NAP) on the website match the Google Business Profile and the open business databases. |
| **Local citations** `local_citations` | Check where a business is listed: the main online directories for its country (found through Google) and the open map datasets behind many apps (Overture Maps with its Meta, Microsoft and Foursquare sources, OpenStreetMap). |

### Google Search Console (your own sites)

Connect once at [seopop.io/account/google/connect](https://seopop.io/account/google/connect) with the Google account that owns the site. SEOPop asks only for read-only Search Console access.

| Tool | What it returns |
|---|---|
| **Search Console sites** `gsc_sites` | The Search Console properties of the connected Google account, with permission level and unverified properties. |
| **Search Console performance** `gsc_performance` | Clicks, impressions, CTR and average position by query, page, country, device or date (or combinations such as page and query), with the property's real totals. |
| **Search Console URL inspection** `gsc_url_inspect` | Google's index status of one URL: indexed or not, coverage, last crawl, robots, canonical chosen by Google and rich results. |
| **Search Console sitemaps** `gsc_sitemaps` | Submitted sitemaps with last download by Google, errors, warnings and URL counts. |

## Ready-made prompts

SEOPop also publishes eleven prompt templates (MCP prompts). In Claude they appear in the **+** menu under SEOPop; each asks for a few values, such as a URL or a keyword, and runs the right tools.

| Prompt | Asks for | What you get |
|---|---|---|
| Audit a website | URL | Technical SEO audit with the most important fixes first |
| Fix audit findings in my code | URL | In Claude Code: the audit findings fixed in your project, after you approve the plan |
| Google Maps rank grid | Business, keyword, city | Geo-Grid ranks across the area and the competitors that win |
| AI search visibility | Brand, domain (optional) | How often ChatGPT, Claude, Gemini and Perplexity mention and cite the brand |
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
| Keyword, backlink and SERP lookups per month | 15 | 500 | 2,500 | 6,000 | 20,000 |
| Geo-Grids per month (largest grid) | 2 (5×5) | 30 (7×7) | 150 (9×9) | 250 (13×13) | 600 (15×15) |
| AI visibility prompts per month | 3 | 50 | 250 | 600 | 2,000 |
| Business Profile audits per month | 2 | 30 | 150 | 750 | 3,000 |

The free trial limits apply for the 7 days after sign-up; then a paid plan keeps the tools running, and saved results stay in your account. When a limit is reached, the tools answer with the plans link instead of an error. Yearly billing costs ten months' price. Current prices and limits: [seopop.io/pricing](https://seopop.io/pricing/).

## Security and privacy

- Sign-in uses OAuth 2.1 with PKCE; the assistant never sees your password. You can disconnect at any time in your client or in the SEOPop panel.
- Search Console access is read-only (`webmasters.readonly`); the refresh token is stored encrypted and can be removed at any time in the SEOPop panel or in your Google account.
- The other tools only read public web data and licensed SEO data. SEOPop does not scrape Google, Apple, Yandex or Yelp; search, keyword and backlink data come from licensed data providers, local business data from open datasets (Overture Maps, Foursquare OS Places, OpenStreetMap).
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
No. No SEOPop tool changes a website or a Business Profile. A few tools save results (audits, Geo-Grid runs, rank tracking projects) in your own SEOPop account.

**Who makes SEOPop?**
SEOPop is built by [Opus Growth](https://opus-growth.com). Questions and bug reports: [info@seopop.io](mailto:info@seopop.io) or a GitHub issue in this repository.

## License

The plugin files in this repository are released under the [MIT License](LICENSE). The SEOPop service is subject to its [terms](https://seopop.io/terms/).
