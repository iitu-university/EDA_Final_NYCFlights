# Can earlier weather help flag late departures from New York?

SFT6526 Exploratory Data Analysis final project. Team NYCFlights includes Alexeyenko Artyom (37463) and Akparov Dilshat (37341).

A passenger service team has to decide when to review upcoming departures. This study links 336,776 scheduled flights from Newark, John F. Kennedy and LaGuardia in 2013 to 26,115 hourly airport weather records.

Among flights with measured delays, 42.2% left at least 15 minutes late after a wet hour and 20.9% after a dry one. The difference appeared in all three airports and all twelve months. Between 18:00 and 21:59 the corresponding rates were 61.8% and 33.2%. In the final quarter, including earlier weather in the model reduced the Brier score by 5.23% on 82,798 comparable departures. Outcomes are unavailable more often after precipitation. The archive does not confirm which flights were cancelled.

## Submission files

| Item | Location |
|---|---|
| Executed notebook, nine analysis stages | [nyc_flights_weather.ipynb](nyc_flights_weather.ipynb) |
| Report for a nontechnical reader, 12 pages including the appendix | [report.pdf](output/pdf/report.pdf) |
| Six slides for a five-minute presentation | [slides.pdf](output/pdf/slides.pdf) |
| One-page contribution statement | [contribution_statement.pdf](output/pdf/contribution_statement.pdf) |
| Original raw tables | [Flight archive](data/flights.csv.zip) and [airport weather](data/weather.csv) |
| Sources, retrieval date, units, licence and checksums | [Field dictionary](data/README.md) |
| Pinned Python dependencies | [requirements.txt](requirements.txt) |

## Reproduce the results

Run these commands from the root of this repository using Python 3.12.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open `nyc_flights_weather.ipynb` in a notebook editor, choose this environment and use **Restart & Run All**. All data files are local. The notebook checks their checksums. It writes figures, tables, a full delay outlier review and a numerical summary under `output/analysis/`. The saved notebook includes the executed results.

For a clean run from the terminal in the same environment, use the following commands.

```sh
python - <<'PY'
from pathlib import Path
from nbclient import NotebookClient
import nbformat

path = Path("nyc_flights_weather.ipynb")
notebook = nbformat.read(path, as_version=4)
NotebookClient(notebook, timeout=240, kernel_name="python3").execute()
nbformat.write(notebook, path)
PY
```

For a live sensitivity check, change `LATE_MIN` in Stage 1 from 15 to 30 and run all cells again. The pooled wet minus dry gap changes from 21.31 to 18.35 percentage points. Static Markdown and the PDFs describe the default run. Restore the default before saving the submission.

## What the analysis adds to Lab 6

Lab 6 described timing, airport geography, anomalous dates and delay persistence. This project studies how much earlier weather contributes to a decision before a scheduled departure. It joins a second source without using future observations, audits selection into the measured cohort, checks every flagged delay, compares weather profiles with PCA, resamples dependent dates and tests paired monthly differences. It also diagnoses a daily regression and evaluates probability forecasts on a later quarter.

For a departure at 17:35 local time we issue the forecast at 16:00 using the weather record for 15:00. This assumes reports are available at the close of their hour. The feature replay removes later observations. Both fitted models learn all preprocessing on earlier dates. The training period ends two days before each evaluation period to allow for delayed departures.

## Five-minute defence

| Time | Presenter | Focus |
|---|---|---|
| 0:00 to 0:35 | Dilshat | Question, unit, source and forecast timing |
| 0:35 to 1:25 | Dilshat | Airport comparisons and the observed denominator |
| 1:25 to 2:20 | Dilshat | Wet evenings, risk and flight volume |
| 2:20 to 3:25 | Artyom | Monthly gaps, weekly resampling and missing outcomes |
| 3:25 to 4:50 | Artyom | Forecast benchmark, chronological test, Brier score and replay |
| 4:50 to 5:00 | Dilshat | Main limitation and recommendation |

The next five minutes are for individual questions. Both members should be ready to explain every section.

## Team allocation and disclosure

Artyom has 50% of the work, covering computational inference, regression diagnostics and forecast verification. Dilshat has 50%, covering the audit, exploratory analysis, figures and communication. Both members review the complete project. Confirm the registered team details, check the allocation against actual contributions and sign the statement before submission. The last report page contains the same statement.

OpenAI Codex assisted with the code, execution checks, interpretation, wording, report and presentation layout. The SFT6526 course materials and the team's earlier laboratory work informed the methods. The [data dictionary](data/README.md) links the original BTS and ASOS sources and the CC0 distribution.
