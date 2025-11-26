# Google Maps Scraper

A Node.js scraper using Playwright to extract comprehensive business information from Google Maps.

## Features

- **Basic Info**: Name, Address, Phone, Website, Rating, Review Count
- **Reviews**: Extracts up to 10 reviews per business with full expanded text
- **Review Categories**: Formatted as `subject (count)` - e.g., "questions (11)", "knowing (4)"
- **Mentioned Names**: Extracts human first+last names from reviews
- **Emails**: Visits business websites and extracts emails

## Installation

```bash
npm install
```

## Usage

```bash
node scraper.js "your search query"
```

Example:
```bash
node scraper.js "bookkeepers in Dallas Fort Worth"
```

## Output

Results are saved to:
- `results.csv` - CSV format with all extracted data
- `results.json` - JSON format with detailed information

## Configuration

- `MAX_RESULTS`: Currently set to 10 for testing (line 6 in scraper.js)
- Review limit: 10 reviews per business (line 249 in scraper.js)

## CSV Columns

- Name
- Address
- Phone
- Website
- Rating
- Review Count
- Mentioned in # of Reviews (formatted as "subject (count)")
- Mentioned Names (human first+last names)
- Email
- URL
