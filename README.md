# Personal Expense Tracker

A mini project that uses Python and pandas to analyse personal expenses in Pakistani rupees (PKR).

## Questions answered

- How much was spent in each category?
- How much was spent in each month?
- What was the biggest single expense?
- What share of spending was cash versus online?

## Results

These results come from the **sample (made-up) data** in `expenses.csv`: 20 expenses, September to November 2026, totalling **PKR 67,330**.

| Category | Amount (PKR) |
|---|---:|
| Groceries | 19,300 |
| Education | 16,200 |
| Bills | 10,550 |
| Shopping | 10,000 |
| Transport | 5,230 |
| Food | 3,100 |
| Health | 2,950 |

| Month | Amount (PKR) |
|---|---:|
| September 2026 | 20,400 |
| October 2026 | 25,980 |
| November 2026 | 20,950 |

- **Biggest single expense:** Course fee, PKR 15,000 (online, 8 October 2026)
- **Cash vs online (by amount):** Cash 25.2%, Online 74.8%

## Skills used

- Loading CSV files with `read_csv`
- Cleaning text, dates and numbers, and removing invalid rows
- Grouping and summing with `groupby`
- Filtering rows to find the maximum value
- Calculating percentage shares

## How to run

```bash
pip install -r requirements.txt
python expense_tracker.py
```

## Data format

| Column | Description |
|---|---|
| `date` | Date as `YYYY-MM-DD` |
| `category` | Type of expense, such as Food or Bills |
| `item` | What was bought or paid for |
| `amount_pkr` | Amount as a plain number |
| `payment_mode` | `Cash` or `Online` (any non-cash mode counts as online) |

## Project files

- `expense_tracker.py`: analysis script
- `expenses.csv`: sample data
- `requirements.txt`: dependencies

