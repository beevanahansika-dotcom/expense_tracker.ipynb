# Personal Expense Tracker & Reporting CLI

A command-line personal expense tracking and reporting application built in **Python**. It lets users log daily expenses, view all recorded transactions, generate category-wise spending summaries, and persist data automatically to a CSV file.

## Features

- **Add New Expense:** Log amount (₹), category, and a short description with input validation and error handling.
- **View All Expenses:** Display saved expense records in a clean, readable format.
- **Category Summary Report:** Aggregate spending by category and view overall totals.
- **Persistent CSV Storage:** Save and reload expense data via `expenses.csv` so entries are retained across sessions.

## Concepts & Tech Stack

- **Language:** Python 3
- **Development Environment:** Google Colab (`expense_tracker.ipynb`)
- **Core Concepts:** Object-Oriented Programming (OOP), File Handling (`csv`), Exception Handling (`try`/`except`), Data Aggregation & Formatting

## Repository Files

- `expense_tracker.ipynb` — Interactive Python notebook containing the CLI expense tracker implementation.
- `expenses.csv` — Sample/saved CSV dataset storing expense records.

## How to Run

1. Open `expense_tracker.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Run the code cell to start the interactive CLI menu (`1–4`).
3. Follow the on-screen prompts to add expenses, view records, inspect the category summary report, and exit (`4`) to save `expenses.csv`.
