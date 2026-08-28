# SpendWise — Personal Expense Analyzer

SpendWise is a professional, beginner-friendly **Python-only CLI personal finance tracker**. It stores transactions in SQLite, calculates useful financial KPIs, manages monthly budgets, generates spending insights, and exports CSV reports.

## Features

- Add income and expenses
- Expense categories: Food, Transport, Shopping, Education, Bills, Entertainment, Healthcare, Other
- Store amount, category, date, payment method, and description
- Edit and delete transactions
- Search transactions
- Filter by category and month
- Dashboard with:
  - Total income
  - Total expenses
  - Remaining balance
  - Average daily spending
  - Highest expense
  - Most expensive category
- Monthly financial analysis
- Monthly budget management
- Budget usage percentage and warnings
- Automatic insights, including category share and month-over-month spending change
- CSV export for transactions and monthly summaries
- SQLite database created automatically on first run

## Technology

- Python 3.9+
- `sqlite3`
- `datetime`
- `decimal`
- `csv`
- No HTML, CSS, JavaScript, Flask, Django, or React
- No external packages required

## Project Structure

```text
SpendWise/
├── spendwise.py
├── README.md
├── requirements.txt
├── sample_transactions.csv
├── sample_monthly_summary.csv
└── exports/
    └── (generated CSV reports)
```

The SQLite database `spendwise.db` is created automatically when `spendwise.py` starts.

## Installation

1. Install Python 3.9 or newer.
2. Open a terminal in the project directory.
3. Run:

```bash
python spendwise.py
```

On some systems:

```bash
python3 spendwise.py
```

No `pip install` command is required.

## Using Sample Data

The included CSV files demonstrate the expected transaction/report format. SpendWise intentionally does not automatically import them, keeping the application simple and safe for beginners.

To add the sample transactions manually, choose **Add Income** or **Add Expense** from the menu.

## Database

SQLite creates these tables:

### `transactions`

- `id`
- `transaction_type`
- `amount`
- `category`
- `transaction_date`
- `payment_method`
- `description`

### `budgets`

- `month`
- `amount`

Indexes are created for transaction dates and categories.

## CSV Export

Choose **8. Export Report**.

- Enter `YYYY-MM` to export one month's transactions and a monthly summary.
- Press Enter to export all transactions.

Generated files are saved inside `exports/`.

## Example Insight

If monthly Food spending is ₹8,000 and total monthly expenses are ₹25,000:

> Food represents 32.0% of your monthly spending.

If the previous month's expenses were ₹20,000 and the current month is ₹22,800:

> Your spending increased by 14.0% compared with the previous month.

These values are calculated from the database; they are never hard-coded.

## Portfolio Value

This project demonstrates:

- CRUD operations
- Relational database design
- SQLite persistence
- Input validation
- Financial calculations with `Decimal`
- Date-based filtering
- Aggregation and reporting
- CSV data export
- Exception handling
- Modular Python functions
- A clean, professional CLI workflow
