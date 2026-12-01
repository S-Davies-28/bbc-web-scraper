# BBC News Scraper

A Python web scraper that collects news headlines from the BBC Technology, World and UK news pages and exports them into a CSV file.

## Features

- Scrapes headlines from three BBC news sections.
- Uses BeautifulSoup to parse HTML.
- Uses Requests to retrieve webpage content.
- Exports collected headlines into a CSV file.
- Prints scraped headlines to the terminal.

## Requirements

- Python 3
- Requests
- BeautifulSoup4

## Installation

Clone the repository:

```bash
git clone https://github.com/s-davies-28/bbc-web-scraper.git
cd bbc-web-scraper
```

Install dependencies:

```bash
pip install requests beautifulsoup4
```

## Usage

Run the scraper:

```bash
python app.py
```

The program will:
1. Retrieve the BBC Technology, World and UK news pages.
2. Extract up to seven headlines from each section.
3. Print the headlines to the terminal.
4. Save the results to `bbc_headlines.csv`.

## Output

The CSV file contains three columns:

- Technology News
- World News
- UK News

## Technologies

- Python
- Requests
- BeautifulSoup
- CSV
