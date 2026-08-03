# Fuelprice Dashboard

Interactive dashboard for visualizing fuel prices at German gas stations, built with [Plotly Dash](https://dash.plotly.com/).

## About the Project

As part of a data science project, price data from around 14,400 German gas stations was analyzed (raw dataset: ~125 GB, ~2.3 billion price changes). Since this scale isn't practical for an interactive web app, this dashboard uses a curated, reduced subset of the data to clearly present key trends.

The full raw data analysis lives in a separate project repository.

## Screenshots

![Overview](assets/screenshot_home.png)
*Home page — key metrics at a glance*

![Autobahn Price Premium](assets/screenshot_autobahn.png)
*Autobahn price premium over time, with 95% confidence interval*

## Features

- Overview metrics (number of stations, data volume, price changes per day; data covers 2014–2026)
- Branded vs. independent gas stations comparison
- "When is the best time to fill up?" analysis
- Autobahn price premium & effect of station density on average price
- Impact of extreme weather on price volatility
- Oil price pass-through test: whether price increases are passed on faster than decreases
- Regional price differences and diesel vs. E10 price comparison

## Tech Stack

- Python
- Dash (Plotly)
- Pandas & NumPy
- scikit-learn & statsmodels (statistical modeling behind the pass-through test and confidence intervals)

## Installation & Local Setup

```bash
git clone https://github.com/tomalexeggert/Fuelprice-Dashboard.git
cd Fuelprice-Dashboard
pip install -r requirements.txt
python app.py
```

The app then runs locally at `http://127.0.0.1:8050`.

## Project Structure

- `app.py` – application entry point
- `pages/` – individual dashboard pages
- `src/` – data processing & logic
- `data/` – reduced dataset used for visualization
- `assets/` – styling & static files
