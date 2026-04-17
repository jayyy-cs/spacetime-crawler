# Web Crawler (UCI Domains)

##Overview
Developed a web crawler to explore and analyze web pages within UCI domains. The crawler extracts links, processes page content, and collects statistics such as word frequencies and subdomain information.

## Features

- Crawls pages within:
  - *.ics.uci.edu
  - *.cs.uci.edu
  - *.informatics.uci.edu
  - *.stat.uci.edu
- URL normalization and filtering (removes fragments, invalid links)
- Tracks unique pages discovered
- Computes:
  - total number of unique pages
  - longest page by word count
  - top 50 most frequent words (excluding stop words)
  - subdomain statistics
- Avoids duplicate pages and crawler traps
- Respects politeness delay between requests

## Technical Details

- Frontier-based crawling system for managing URLs
- Scraper module parses HTML and extracts links
- Uses sets and dictionaries for deduplication and statistics
- Implements URL validation and filtering logic to restrict crawl scope
