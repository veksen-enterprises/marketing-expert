# What can an agent safely read from Google Search Console data? (checked 2026-12-10)

Question: `check_search_console` reads Search Console rows and URL Inspection results that another tool fetched. What do the rows mean, what do they leave out, and which checks hold up at founder traffic? Which Search Console MCP server exists for agents to fetch with, and what shape is its output?

Hop 0 (seed). Access: Google pages and the seotesting.com post were seen through WebFetch (fetch summary). A direct curl of developers.google.com was refused by the proxy (403). The mcp-search-console package was downloaded from PyPI and its source read. Already in the repo and cited, not repeated: 46.77% of clicks sit in queries Search Console hides (`query-page-outcomes.md` item 2); AI Overviews cut organic CTR (`landscape-2026.md`, Ahrefs and Seer); Performance report fields (`seo-advanced.md` §C).

## Sources

1. Google, "Performance report (Search results): About the data." Search Console Help. https://support.google.com/webmasters/answer/17011364 [read 2026-12-10; fetch summary] [first-party]
2. Google, "About Search Console data." Search Console Help. https://support.google.com/webmasters/answer/96568 [read 2026-12-10; fetch summary] [first-party]
3. Google, "Search Analytics: query." Search Console API reference. https://developers.google.com/webmaster-tools/v1/searchanalytics/query [read 2026-12-10; fetch summary] [first-party]
4. Google, "Usage limits." Search Console API. https://developers.google.com/webmaster-tools/limits [read 2026-12-10; fetch summary] [first-party]
5. AminForou (GitHub) and contributors, mcp-search-console 0.6.0 (PyPI, released 2026-12-09; MIT). https://github.com/AminForou/mcp-gsc, https://pypi.org/project/mcp-search-console/ [read 2026-12-10: package source `gsc_server.py`; README through a fetch summary]
6. Swan, N., "Striking Distance Keywords," SEOTesting, updated 9 Mar 2026. https://seotesting.com/blog/striking-distance-keywords/ [read 2026-12-10; fetch summary] [practitioner; vendor: sells SEO testing software; no outcome data]
7. Google, "A deep dive into Search Console performance data filtering and limits," Search Central Blog, Oct 2022. https://developers.google.com/search/blog/2022/10/performance-data-deep-dive [not read: the fetch returned navigation only and curl was refused]

## 1. What a row means

- Position: "The topmost position of your property in Search results is reported" when aggregated by property; by page, "the topmost position of that specific page". [first-party, 1]
- Impressions: by property, a site shown twice on one results page counts once; by page, "each unique page is counted separately". [first-party, 1] So a page-grouped table can add up to more impressions than the property total. [derived]
- An average position mixes searches, days, devices and countries; a row at 12 is not a page sitting at 12. [derived from 1]

## 2. What the rows leave out

- Data "should be available in 2-3 days"; the newest days are preliminary and "may change". [first-party, 1, 2]
- Google "might not track some queries that are made a very small number of times", and "not all queries beyond anonymized queries will be shown". [first-party, 2]
- The API "does not guarantee to return all data rows but rather top ones"; `rowLimit` is 1 to 25,000 (default 1,000), paged with `startRow`. Default `dataState` returns only finalised data. [first-party, 3]
- How far back data goes is not stated on pages 1-3; the 16-month figure often quoted was not found in what was read. [derived]
- So: never sum query rows and call it the site's traffic. Compare the rows with the property total for the same dates. [derived from 2, 3]

## 3. URL Inspection

- Quota per property: 2,000 a day and 600 a minute. [first-party, 4]
- A site with more sitemap URLs than that needs several days, or a sample, to inspect them all. [derived]

## 4. A Search Console MCP server agents can use

- mcp-search-console (AminForou/mcp-gsc): about 20 tools, MIT, Python 3.11+, run with `uvx mcp-search-console`. Releases on 17 Apr, 29 Jul, 15 Sep, 6 Nov, 8 Dec and 9 Dec 2026. [5]
- Auth: OAuth with the user's own Google account (a Desktop app client secrets file), or a service account added as a user on the property. [5]
- Output: JSON. `get_search_analytics` and `get_advanced_search_analytics` return `rows` of `{<dimension>: value, clicks, impressions, ctr, position}`, plus `coverage` with `total_clicks`, `total_impressions` and `clicks_share` (the same request with no dimensions). `position` is null for Discover, News and AI results. `batch_url_inspection` takes up to 10 URLs and returns `results` of `{url, index_verdict, coverage_state, last_crawled}`; `inspect_url_enhanced` returns `verdict` and `coverage_state`. [5, source read]
- `get_search_analytics` caps `row_limit` at 500; `get_advanced_search_analytics` pages past that. [5]
- Several other Search Console MCP servers are listed in directories; none was checked. [derived]

## 5. Checks and their basis

- **Striking distance.** Practitioners call queries just off the top results "striking distance" and suggest improving the page that ranks, linking to it, then links from other sites. Ranges vary: source 6 uses average position 11-30. No source gives outcome data. [practitioner, 6] `check_search_console` uses 8-20 by default, adjustable; that choice is a judgment call. [derived]
- **Low CTR.** No fixed CTR-by-position curve is used: CTR at a position moves with AI Overviews (see `landscape-2026.md`), ads and query type. The tool compares a row with the site's own other rows in the same position band, and lists it only when its CTR is at most half of theirs and a binomial lower tail puts the chance below 1%. Bands are narrow at the top (1-2, 2-3) because CTR falls fast there. Brand searches can be left out with `brandTerms`. [derived]
- **Overlapping pages.** A query showing two of the site's pages with real impressions each; `seo-content-and-architecture.md` gives merging and 301 as the fix when they compete. Google can show two pages on one results page, so the tool asks for a date view before acting. [derived]

## Open questions

- None of these checks has been run on a real property's data. First run: compare the striking-distance and low-CTR lists with what an SEO would pick by hand.
- Whether 8-20 or 11-30 finds more pages that then move.
- Read source 7 when a session can reach developers.google.com: it likely states the daily row cap per property.
