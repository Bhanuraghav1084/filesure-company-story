# A Company's Story — Tarangini Packaging

FileSure AI Builder internship take-home project.

A single web page that turns one made-up company's filings into a story a
business owner can understand in about a minute: year-by-year revenue and
profit, key moments on a searchable timeline, and an honest section on the
problems hidden in the data.

## Data problems found and handled

- Mixed units (rupees / lakhs / crores) — everything converted to ₹ lakh.
- 2023–24 labelled "lakhs" but clearly crores — corrected and disclosed.
- Duplicate filing S1081 with two date formats — counted once.
- Missing 2020–21 accounts — shown as a gap, never guessed.
- Revised 2021–22 accounts — revised figures used, change disclosed.
- Loan repayment dated before the loan — flagged as inconsistent.
- Filings out of date order — timeline sorted chronologically.

## Run

Open `index.html` in any browser. No build step, no dependencies.
Live version is hosted on GitHub Pages.

## Files

- `index.html` — the page (structure, styling and logic in one file)
- `filings.json` — the sample data provided for the project
- `ai-chats/` — exported AI conversation history used to build this

## Author

Bhanu Pratap Raghav — B.Tech CSE, JECRC University, Jaipur
