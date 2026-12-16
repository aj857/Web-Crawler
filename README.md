
# Web Crawler & Link Finder

A multithreaded web crawler built using Python that discovers and extracts hyperlinks from web pages while restricting crawling to the target domain.

## Features

- **Concurrent Crawling:** Uses Python threading and a shared queue to process URLs concurrently with eight worker threads.
- **Link Extraction:** Parses HTML pages and extracts hyperlinks using Python's HTMLParser.
- **URL Resolution:** Resolves relative URLs into absolute URLs.
- **Domain Filtering:** Restricts discovered links to the target domain.
- **Persistent Tracking:** Maintains separate queue and crawled URL files to preserve crawling progress.
- **Duplicate Prevention:** Uses sets to avoid repeatedly processing discovered URLs.

## Project Structure

```text
Web-Crawler-Link-Finder/
│
├── main.py
├── spider.py
├── link_finder.py
├── domain.py
├── general.py
├── README.md
└── .gitignore
```

## Technologies Used

- Python 3
- Threading
- Queue
- HTMLParser
- urllib
- File Handling
- URL Parsing

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Web-Crawler-Link-Finder.git
cd Web-Crawler-Link-Finder
```

### 2. Run the crawler

```bash
python3 main.py
```

### 3. Enter the starting URL

Provide a valid website URL when prompted.

The crawler starts discovering links within the target domain.

## How It Works

1. The user provides a starting URL.
2. The crawler extracts the target domain.
3. The initial URL is added to the crawl queue.
4. Multiple worker threads process URLs concurrently.
5. HTML pages are parsed to extract hyperlinks.
6. Discovered URLs are filtered to avoid duplicates and external domains.
7. Queue and crawled URLs are persisted in files.

## Future Improvements

- robots.txt compliance and configurable crawl delays.
- Request timeouts and improved error handling.
- Maximum crawl depth and page limits.
- Improved URL normalization and domain validation.
- Configurable worker count and crawl statistics.

## Author

Arjunsinh Vaghela  
B.Tech – Information and Communication Technology  
Dhirubhai Ambani University
