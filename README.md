# Rozetka Laptop Scraper

Scraper for collecting laptop listings from Rozetka.ua with automatic export to Google Sheets. Supports pagination with crash recovery — if the script stops mid-run, it resumes from the last scraped page.

## Features

- Scrapes laptop title, URL, and price from Rozetka.ua
- Filters by: SSD 1TB, price up to 25,000 UAH, brands: Acer, ASUS, Dell, HP, Lenovo
- Saves data to Google Sheets automatically
- Tracks current page in SQLite — resumes after interruption
- Uses `playwright-stealth` to avoid bot detection

## Requirements

- Python 3.10+
- Google Cloud service account with Sheets + Drive API enabled

## Installation

```bash
pip install playwright playwright-stealth gspread google-auth
playwright install chromium
```

## Google Sheets Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project and enable **Google Sheets API** and **Google Drive API**
3. Create a **Service Account** and download the JSON key
4. Rename the file to `credentials.json` and place it in the project root
5. Open your Google Sheet → Share → paste the service account email → set role to **Editor**
6. Copy the spreadsheet ID from the URL and paste it into `googleSheetsDatabase.py`:
```python
spreadsheetID = 'your_spreadsheet_id_here'
```

## Project Structure

```
├── main.py                 # Main scraper logic
├── sqlDatabase.py          # SQLite page tracker
├── googleSheetsDatabase.py # Google Sheets integration
├── credentials.json        # Service account key (not committed)
└── pages.db                # Auto-created SQLite database
```

## Usage

```bash
python main.py
```

The browser will open visibly (headless=False). The scraper goes page by page, saves each page's data to Google Sheets, and updates the current page number in SQLite.

If the script is interrupted, just run it again — it will continue from where it stopped.

## Data Format

Each row in Google Sheets contains:

| URL | Title | Price |
|-----|-------|-------|
| https://rozetka.com.ua/... | Ноутбук ASUS VivoBook ... | 24 999₴ |

## Notes

- `credentials.json` should be added to `.gitignore` — never commit it
- `pages.db` resets automatically after a full scrape completes
- Price values contain `\xa0` (non-breaking space) — strip it if needed for further processing