# คุ้ม (Khum): which Thai credit card earns the most miles for how you spend

Enter your monthly spending by category and Khum ranks Thai credit cards by the airline miles (or cashback) you would earn, after filtering by annual fee, minimum income, bank and the airline programmes you care about.

- **180 cards from 13 banks** (KBank, SCB, KTC, UOB, BBL, AMEX, Krungsri, TTB, GSB, ICBC, BOC, AEON, Lotus), with fees, income requirements, per-category earn rates, transfer ratios to airline programmes, caps and perks.
- **Seven spending categories:** dining, online shopping, groceries, airline and hotel bookings, overseas spending, fuel, and everything else.
- **Real earn maths, not a lookup table.** For each card and each airline partner it converts spend to miles per category (points per baht times the points-to-miles transfer ratio) and picks the card's best partner among the airlines you selected.
- **Two-card suggestion.** It tests pairs of cards for each airline, assigns every category to whichever card earns more there, and shows the pair only when it beats the best single card by at least 8%, including the combined annual fee.
- **Honest about uncertainty.** Entries whose rates are not confirmed carry a `confidence: low` flag and a visible warning; AirAsia points are shown as points, not miles.
- **Shareable.** Your inputs are kept in the URL query string, so a result can be sent as a link. Nothing is sent to a server.

## Run it

It is a static site with no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Data

`cards.js` is generated. Card facts are researched into JSON files (one object per card) and merged by `build.py`:

```bash
python3 build.py path/to/researched-json-folder
```

The script checks that card ids are unique, that every bank is a known one, and that earn rates are in a sane range, then rewrites `cards.js` and cache-busts the asset URLs in `index.html`.

## Files

| File | What it does |
|---|---|
| `index.html`, `style.css` | Page and styling (Thai UI) |
| `app.js` | Ranking logic, filters, two-card search, rendering |
| `cards.js` | Card dataset (generated) |
| `build.py` | Merges and validates researched card data |
| `img/` | Card images |

## Caveat

Credit card terms change often. Check the issuer's current terms before applying; this tool is for comparison, not financial advice.
