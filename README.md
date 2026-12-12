# Who Buys Online?

Online shopping across Europe, 2004–2025: what explains how many people buy online.

## Data sources

Two independent public sources, stored in `data/` so that the notebook runs
without network access.

- **Eurostat**: share of people who bought online in the last 12 months, by country, year and age group, 2004–2025.
- **World Bank**: GDP per person, internet users and population for the same countries, 2008–2024.

## Repository

```
online_shopping_europe.ipynb   the analysis, read top to bottom
data/                          the three source files as downloaded
requirements.txt               the Python packages used
```

## How to run

```bash
pip install -r requirements.txt
```

Open the notebook in VS Code or Jupyter with a Python 3.11 or newer kernel
that has the packages above. Tested with Python 3.14 on Windows 11. Run the
cells from top to bottom; every figure and table is produced by the cell
above it, nothing is pasted in.
