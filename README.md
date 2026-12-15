# Who Buys Online?

Online shopping across Europe, 2004–2025: what explains how many people buy online.

Final project for the SoftUni course *Data Science* (Data Engineering and
Analytics track), December 2026.

## The question

In some European countries nine out of ten adults buy something online at least
once a year; in others fewer than half do. This project combines Eurostat's yearly
survey of online buyers with World Bank country indicators to ask how online
buying has spread since 2004, what explains the differences between countries
(wealth, internet access, or how long a country has been in the EU), and whether
the gap between young and old buyers is closing. The analysis is built step by
step in `online_shopping_europe.ipynb`, written as a technical report: problem
and hypotheses, data sources, cleaning and consolidation, exploratory analysis,
hypothesis tests, validation, results and discussion, conclusion.

## Data sources

Two independent public sources, stored in `data/` exactly as downloaded so that
the notebook runs without network access.

- **Eurostat**, survey on ICT usage in households and by individuals: share of
  people aged 16–74 who bought or ordered goods or services over the internet
  in the last 12 months, by country, year and age group. Two tables, one for
  2004–2019 (`isoc_ec_ibuy`) and one from 2020 onwards (`isoc_ec_ib20`),
  38 countries. Licence: free re-use with attribution.
- **World Bank**, World Development Indicators: GDP per person in current US
  dollars (`NY.GDP.PCAP.CD`), individuals using the internet in per cent of the
  population (`IT.NET.USER.ZS`) and total population (`SP.POP.TOTL`) for the
  same 38 countries, 2008–2024. Licence: CC BY 4.0.

## Results

Online buying spread everywhere: the median country went from 8 % of adults in
2004 to 70 % in 2025, and none of the countries with a decade of data is lower
today than ten years ago. 2020 was the largest yearly step, but the middle of a
three-year acceleration rather than a lone jump. Between countries, income is
the explanation that survives: the share of online buyers follows the logarithm
of GDP per person with a correlation of 0.8 to 0.9 in every recent year,
internet access has stopped adding to it, and the lead of the older EU members
disappears once income is accounted for. The gap between young and old buyers
is not closing in Europe as a whole; it has closed only in the richest
countries, where the young reached saturation first. Section 7 of the notebook
discusses the three hypotheses and the limitations.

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
