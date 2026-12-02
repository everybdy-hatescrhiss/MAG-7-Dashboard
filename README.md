# MAG 7 Historical Market Cap Dashboard

A Power BI dashboard tracking the historical market capitalisation of the "Magnificent 7" tech stocks, Apple, Microsoft, Nvidia, Google, Amazon, Meta and Tesla, from 2000 to the present.

## What it does

- Models company reference data (ticker, brand colours, full company name, IPO date, logo) alongside a year-by-year market capitalisation dataset
- Applies a custom Power BI theme and branded company icons for a polished, presentation-ready look
- Lets you compare how each company's market cap has grown (or shrunk) relative to the others over more than two decades

## Tech stack

- **Power BI** for the dashboard and data modelling
- **Custom Theme.json** for consistent, on-brand styling
- **CSV** source data for company reference info and historical market cap figures

## Project structure

```
.
├── MAG 7 Analysis.pbix     # Power BI dashboard file
├── data/
│   ├── companies.csv               # Ticker, brand colours, full name, IPO date, logo URL
│   └── mag7_historical_market_cap.csv  # Year-by-year market cap by company, 2000-present
└── assets/
    ├── theme.json           # Custom Power BI theme
    └── icons/               # Branded company icons used in the dashboard
```

## Running it

Open `MAG 7 Analysis.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/). The data model already points at the files in `data/`, so refreshing the dashboard after moving/cloning the repo will pick them up from their new location.

## Author

Built by [Khutso Sentsho](https://github.com/everybdyhateschrisss) - data engineer and consultant.
