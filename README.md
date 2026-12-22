# Can earlier weather help flag late departures from New York?

Final project for **SFT6526 Exploratory Data Analysis** — Team NYCFlights:
- Alexeyenko Artyom (37463)
- Akparov Dilshat (37341)

## Overview

This project looks at whether hourly airport weather recorded before departure helps identify flights at higher risk of leaving at least 15 minutes late. We join 336,776 scheduled departures from EWR, JFK, and LGA in 2013 with 26,115 hourly weather observations from `nycflights13`.

Among flights with a recorded departure delay, **42.2%** left late after a wet hour compared with **20.9%** after a dry hour (consistent across all three airports and all 12 months). During evening hours (18:00–21:59), the rates were **61.8%** vs **33.2%**. On the October–December test period (82,798 flights with known outcomes), adding earlier weather to a schedule-only logistic model reduced the Brier score by **5.23%** (from 0.1505 to 0.1427). Missing departure delays are more common after precipitation (8.9% vs 2.0%), and the dataset does not explicitly label cancellations.

## Project files

- [nyc_flights_weather.ipynb](nyc_flights_weather.ipynb) — full executed notebook (Stages 1–9)
- [output/pdf/report.pdf](output/pdf/report.pdf) — 12-page report for a non-technical reader
- [output/pdf/slides.pdf](output/pdf/slides.pdf) — 8 slides for the 5-minute presentation
- [output/pdf/contribution_statement.pdf](output/pdf/contribution_statement.pdf) — signed 1-page contribution statement
- [data/flights.csv.zip](data/flights.csv.zip), [data/weather.csv](data/weather.csv) — raw data files
- [data/README.md](data/README.md) — data dictionary, sources, retrieval date, licence, and SHA-256 checksums
- [requirements.txt](requirements.txt) — Python package versions

## How to run

From the repository root (Python 3.12):

```sh
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open `nyc_flights_weather.ipynb` in Jupyter using this environment and run **Restart & Run All**. All data is stored locally; figures and summary tables are saved to `output/analysis/`. (Changing `LATE_MIN` in Stage 1 from `15` to `30` runs a sensitivity check.)

## How this goes beyond Lab 6

Lab 6 focused on flight timing, destination geography, and basic delay patterns. This project adds hourly airport weather aligned without future leakage (`H - 2h` weather for forecasts issued at `H - 1h`), audits missingness and extreme values, applies PCA, uses a 7-day circular block bootstrap and paired monthly permutation test, runs a daily OLS regression with HAC standard errors and Cook's distance diagnostics, and evaluates a chronological train/validation/test forecast.

## Contributions and AI disclosure

Work was split 50/50: Artyom handled computational inference, regression diagnostics, and forecast evaluation; Dilshat handled the data audit, exploratory analysis, figures, report, and slides. Both members reviewed the full project and signed the contribution statement on 12 December 2026.

**AI tools:** AI coding assistants (OpenAI Codex) were used to help with code structure, checks, wording, and document formatting. All analyses, numbers, and code were reviewed by the team.
