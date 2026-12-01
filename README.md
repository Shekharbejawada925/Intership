# OLX Car-Cover Listing Scraper

A Python script for extracting publicly visible car-cover listing details from OLX India and saving them in CSV format.

## Features
- Requests listing page HTML with an identifying user-agent
- Parses listing information using Beautiful Soup
- Exports title, price, location and link to `olx_car_covers.csv`

## Technology
Python · requests · beautifulsoup4 · csv

## Installation
```bash
python -m venv .venv
pip install requests beautifulsoup4
python olx_car_cover_scraper.py
```

## Limitations and responsible use
OLX's website structure can change. Selectors may no longer work, so this script is not verified against the live site. Respect the website's terms, robots policies, rate limits and applicable data-protection requirements. Do not collect sensitive personal data.

## Repository layout
- [`olx_car_cover_scraper.py`](olx_car_cover_scraper.py) — source code
- `olx_car_covers.csv` — generated output (not committed)

**Status:** Code sample; no current automated test or live scraping verification.
