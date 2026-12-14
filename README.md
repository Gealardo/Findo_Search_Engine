Phase 0 — my proposed answers

* Requirements and objectives: a general-purpose crawler that discovers pages from seed URLs, stores clean text in PostgreSQL, and serves ranked search over a REST API.
*System architecture: two separate pipelines.
    Crawling: Discover → Download → Extract → Clean → Store → Index
    Searching: Query → Process → Retrieve → Rank → Display
*Crawling scope and limits: start with a curated list of about 10 to 20 seed sites, English-language pages only, a depth limit of 2 to 3, a cap on pages per domain, and robots.txt respected.
*Tech stack: Node.js, Express, PostgreSQL, React, all JavaScript. No Google Search API.
Folder structure: