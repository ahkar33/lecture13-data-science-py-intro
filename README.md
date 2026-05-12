# Lecture 13 — Pandas Intro

A hands-on Jupyter notebook covering **Lecture 13: Introduction to Python Libraries for Data Science**.

Based on the course *Fundamentals of Data Science and Data Analytics* (BC262918) by Dr. Rahat Izhar.

---

## What You Will Learn

- What pandas is and why it matters
- Core data structures: Series and DataFrame
- Viewing and inspecting data
- Selecting and filtering rows/columns
- Cleaning missing values
- Analyzing data with aggregations and groupby
- Transforming data (new columns, binning, apply)
- Visualizing patterns with Matplotlib and Seaborn

---

## Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/) — fast Python package manager

Install uv if you don't have it:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/lecture13-pandas-intro.git
cd lecture13-pandas-intro
```

**2. Install dependencies**

```bash
uv sync
```

**3. Launch the notebook**

```bash
uv run jupyter notebook pandas_course.ipynb
```

Your browser will open automatically. Run each cell from top to bottom with `Shift + Enter`.

---

## Project Structure

```
lecture13-pandas-intro/
├── pandas_course.ipynb   # main notebook
├── DS&A-Lecture-13.pdf   # original lecture slides
├── pyproject.toml        # project dependencies
├── uv.lock               # locked dependency versions
└── README.md
```

---

## Dependencies

| Library | Purpose |
|---------|---------|
| pandas | data handling and analysis |
| numpy | numerical operations |
| matplotlib | basic visualization |
| seaborn | advanced visualization |
| jupyter | notebook environment |
