# Intelligent Competitor Pricing Scraper 🕸️📊

An automated Python scraping script that bypasses anti-bot protections to extract real-time pricing and inventory data from competitor e-commerce websites. 

## 🌟 Business Value
- **Dynamic Pricing:** Allows e-commerce owners to automatically adjust their prices based on competitors.
- **Market Intelligence:** Tracks when competitors go out of stock.
- **Scalability:** Uses proxy rotation and headless browsers to scrape thousands of pages daily without getting blocked.

## 🛠️ Tech Stack
- **Scraping Engine:** Playwright (for dynamic JS rendering), BeautifulSoup4
- **Anti-Bot:** BrightData Proxy Networks
- **Data Export:** Pandas (CSV/JSON generation)

## 🚀 How it Works
1. Loads target URLs from `targets.csv`.
2. Launches a headless Chromium browser using Playwright to bypass Cloudflare.
3. Extracts product titles, current prices, original prices, and stock status.
4. Generates a clean Excel report at the end of the run.
