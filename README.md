# Pandas DataFrame Column Cleaner

A Python data analysis project using `pandas` to clean and standardize column names on student exam scores (`1,000` records across `Gender`, `Math Score`, `Reading Score`, and `Writing Score`), calculate each student's average score, summarize performance by gender, and export `cleaned_students_exams.csv`.

## Features
- Standardizes column headers by stripping whitespace, converting to lowercase, and replacing spaces with underscores.
- Computes a rounded `average_score` column across math, reading, and writing scores.
- Summarizes average performance grouped by `gender` and exports the cleaned dataset to CSV.

## How to Run
```bash
uv pip install --python .venv\Scripts\python.exe pandas numpy
.venv\Scripts\python.exe clean_columns.py
```