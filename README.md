# Alpha Crucible Signals - Google Trends

Fetches Google Trends data from ORE, calculates signal scores, and stores them in the main database.

## Overview

This repository is responsible for:
1. Fetching Google Trends data from the ORE database
2. Calculating signal scores from the data (momentum, volatility, etc.)
3. Storing signal scores in the main database

## Setup

1. Clone this repository
2. Copy `.env.example` to `.env` and fill in your credentials
3. Install dependencies: `pip install -r requirements.txt`
4. Run: `python main.py`

## Docker

Build and run with Docker:

```bash
docker build -t alpha-crucible-signals-google-trends .
docker run --env-file .env alpha-crucible-signals-google-trends
```

## Environment Variables

See `.env.example` for required environment variables.

## Exit Codes

- `0`: Success
- `1`: Failure

## Development

This is a skeleton repository. Implement your Google Trends signal calculation logic in `main.py`.

